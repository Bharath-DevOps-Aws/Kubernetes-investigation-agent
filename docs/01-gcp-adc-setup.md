# Troubleshooting: Google ADC setup script fails with `404 Not Found` (then `417 Expectation Failed`)

**Environment:** Windows, Windows PowerShell 5.1, Google Cloud SDK (gcloud) installed, Vertex AI (Gemini) API
**Script:** Google's one-shot ADC setup script, `setup_adc.ps1`
**Date:** December 2026

---

## Summary

Running Google's ADC setup script completed authentication successfully but failed at the final **Verifying Access** step with `(404) Not Found`. The cause was a **retired model name** hardcoded in the script (`gemini-2.5-flash`). After switching to a current model, a second, unrelated error appeared (`417 Expectation Failed`), which was a Windows PowerShell 5.1 quirk. Both were fixed with small edits to a local copy of the script.

The 404 error was cosmetic: login, credentials, quota project and API enablement had all succeeded before the verification step.

---

## How the script was run

```powershell
powershell -c "iex (irm https://storage.googleapis.com/cloud-samples-data/adc/setup_adc.ps1)"
```

This downloads and executes the script in memory, so there is no local file to edit. (This is why searching the disk for the script found nothing.)

## Symptoms

```
--- Verifying Access ---
API call failed.
The remote server returned an error: (404) Not Found.
```

Everything before this step worked:

- gcloud CLI detected
- `gcloud auth application-default login` completed
- Credentials saved to `%APPDATA%\gcloud\application_default_credentials.json`
- Quota project set
- Active account and project set

---

## Investigation

| Step | What was checked | Result |
|------|------------------|--------|
| 1 | `gcloud services enable aiplatform.googleapis.com` | Ran without error, API enabled |
| 2 | `gcloud billing projects describe <PROJECT_ID>` | `billingEnabled: true` |
| 3 | Manual REST test against `gemini-2.5-flash` in `us-central1` | A Google "unusual traffic" HTML page was returned at one point (network-related, see note below) |
| 4 | Checked proxy settings (`netsh winhttp show proxy`, `$env:HTTPS_PROXY`) | Direct access, no proxy |
| 5 | Re-ran manual test; inspected the generated URL | URL was well-formed, still `404` |
| 6 | Searched Google's Vertex AI model lifecycle docs | `gemini-2.5-flash` has a published retirement date; API requests for a retired model ID typically return `404` |
| 7 | Manual test with `gemini-3-flash-preview` on the **global** endpoint | **Success** (`finishReason=STOP`) |

This showed that the project, billing, API and credentials were all fine, and only the model name was the problem.

**Note on the "unusual traffic" page:** This was a transient block on the network/IP at that moment and was not the root cause. It did not recur once the request was sent properly.

---

## Root cause 1: retired model (404)

`setup_adc.ps1` line 100 hardcoded a model that is no longer served:

```powershell
$Uri = "https://aiplatform.googleapis.com/v1/projects/$ProjectId/locations/global/publishers/google/models/gemini-2.5-flash:generateContent"
```

Google's documentation lists a retirement date for `gemini-2.5-flash`, and notes that requests referencing a retired model ID typically return `404`. (The docs showed differing dates across versions, but the model was past its retirement window by the time of this issue.)

Notes on the replacement:

- Current model used: `gemini-3-flash-preview`
- It is served from the **`global`** location only, so the URL must use `https://aiplatform.googleapis.com/.../locations/global/...` (no region prefix such as `us-central1-`).

## Root cause 2: file encoding (parse error)

After downloading the script to a file with `irm ... -OutFile`, running it failed with:

```
Missing closing '}' in statement block or type definition.
```

The script contains emoji characters. Windows PowerShell 5.1 reads a UTF-8 file **without a BOM** as ANSI, which garbles the text and breaks parsing. Re-saving the file as **UTF-8 with BOM** fixes it.

## Root cause 3: `417 Expectation Failed`

With the model fixed, the verification call returned `(417) Expectation Failed`. This is a known Windows PowerShell 5.1 behavior: POST requests can send an `Expect: 100-continue` header that Google's front end rejects. Disabling it and sending `Content-Type` through `-ContentType` resolves it.

---

## Resolution

### 1. Download the script to a local file

```powershell
cd D:\new_python_learning
irm https://storage.googleapis.com/cloud-samples-data/adc/setup_adc.ps1 -OutFile setup_adc.ps1
```

### 2. Replace the retired model and re-save as UTF-8 with BOM

```powershell
(Get-Content .\setup_adc.ps1 -Raw -Encoding UTF8) -replace 'gemini-2.5-flash','gemini-3-flash-preview' | Set-Content .\setup_adc.ps1 -Encoding UTF8
```

### 3. Fix the 417 error

```powershell
$f = Get-Content .\setup_adc.ps1 -Raw -Encoding UTF8
$f = $f.Replace('$Response = Invoke-RestMethod', '[System.Net.ServicePointManager]::Expect100Continue = $false; $Response = Invoke-RestMethod')
$f = $f.Replace('-Headers $Headers -Body $Body', '-Headers @{Authorization="Bearer $AccessToken"} -ContentType "application/json" -Body $Body')
Set-Content .\setup_adc.ps1 $f -Encoding UTF8
```

### 4. Run the patched script

```powershell
powershell -ExecutionPolicy Bypass -File .\setup_adc.ps1
```

Enter your Google Cloud **Project ID** (not the project name) when prompted. A successful run ends with:

```
SUCCESS! Your Model API access is fully working.
```

---

## Standalone connectivity test (useful for debugging)

This bypasses the setup script and tests the project directly:

```powershell
$token = gcloud auth application-default print-access-token
$project = "YOUR_PROJECT_ID"
$model = "gemini-3-flash-preview"
$url = "https://aiplatform.googleapis.com/v1/projects/$project/locations/global/publishers/google/models/${model}:generateContent"
$body = '{"contents":[{"role":"user","parts":[{"text":"hi"}]}]}'
Invoke-RestMethod -Uri $url -Method Post -Headers @{Authorization="Bearer $token"} -ContentType "application/json" -Body $body
```

A response containing `candidates` and `modelVersion` confirms that the project, billing, API and credentials are all working.

---

## Lessons learned

- A `404` from a Vertex AI model endpoint usually means a **wrong or retired model ID, or an unsupported location**, not a bad project or missing permissions.
- Check Google's [Vertex AI model versions](https://cloud.google.com/vertex-ai/generative-ai/docs/learn/model-versions) page for current model IDs and retirement dates. Hardcoded model names in sample scripts go stale.
- Some newer models (for example Gemini 3 Flash preview) are available only through the `global` endpoint.
- Scripts run through `iex (irm ...)` leave no file on disk. Download to a file first if you need to inspect or edit them.
- Windows PowerShell 5.1 has two common gotchas: UTF-8 files without a BOM, and the `Expect: 100-continue` header on POST requests. Using PowerShell 7 (`pwsh`) avoids both.
- Read the output step by step: here, authentication and credential setup had already succeeded, and only the final verification call was failing.

## Security note

Never commit `application_default_credentials.json`, access tokens, or OAuth URLs from your terminal output to a public repository. Replace your real project ID and account email with placeholders before publishing.
