# Troubleshooting log

A record of every problem hit while building this project: symptom, cause and fix.

| # | Symptom | Cause | Fix |
|---|---------|-------|-----|
| 1 | `setup_adc.ps1` ends with `API call failed (404) Not Found` after login succeeded | The script hardcoded a retired model, `gemini-2.5-flash`. Calls to a retired model ID typically return 404 | Download the script, replace the model with `gemini-3-flash-preview` and use the `global` endpoint (`https://aiplatform.googleapis.com/.../locations/global/...`). See [01](01-gcp-adc-setup.md) |
| 2 | A manual REST test returned a Google HTML page saying "your computer or network may be sending automated queries" | A transient block on the network/IP at that moment | Not the root cause. Re-tested later with no change to the network and it did not recur |
| 3 | Running the saved script: `Missing closing '}' in statement block` | The script contains emoji. Windows PowerShell 5.1 reads a UTF-8 file without a BOM as ANSI | Re-save as UTF-8 with BOM: `Set-Content ... -Encoding UTF8` |
| 4 | Verification call returns `(417) Expectation Failed` | Windows PowerShell 5.1 can send an `Expect: 100-continue` header that Google rejects | Set `[System.Net.ServicePointManager]::Expect100Continue = $false` and pass `-ContentType "application/json"`. Or use PowerShell 7 |
| 5 | `agy` not recognised; "not present in your active Environment PATH" | Installer placed `agy.exe` in `%LOCALAPPDATA%\agy\bin` without updating the current session's PATH | Add the folder to the user PATH and open a new terminal. See [02](02-antigravity-cli-windows.md) |
| 6 | Header shows "Antigravity Starter Quota", no GCP project | Signed in with the personal Google account option | `/logout`, restart `agy`, choose "Use a Google Cloud project" then Pay As You Go. Or use ADC environment variables |
| 7 | `uvx google-agents-cli setup` warns that `npx` is missing | Node.js not installed | Optional: install Node.js and git, reopen PowerShell, re-run setup. See [03](03-agents-cli-skills.md) |
| 8 | Skills don't appear in the `agy` skills list | `agy` was started before the skills were installed | Restart `agy`. Check the skill folders and links if still missing |
| 9 | Every agent step fails with "Access requires an eligible paid billing account in a supported region" | The selected model (Gemini 4 Carbon) was not available for this account or region. Billing itself was enabled | Switch model with `/model` to Gemini 4 Hydrogen. Alternatives: change region at sign-in, check the billing account type |
| 10 | "Resource exhausted ... error-code-429", "Model unavailable (attempt 2/9)" | Rate limit or quota on the model | Wait for the built-in retries, ask for smaller steps, switch model or region, or request a quota increase |

## Lessons

- A 404 on a model endpoint usually means a wrong or retired model ID or location, not a broken project.
- Read errors step by step: here authentication and credentials had already succeeded and only the last check failed.
- Model access differs per account, region and plan. When one model fails, test another before assuming the setup is wrong.
- Scripts run with `iex (irm ...)` leave no file. Download first if you need to inspect or edit them.
