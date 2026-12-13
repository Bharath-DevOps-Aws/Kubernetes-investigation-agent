# Installing the Google Antigravity CLI (`agy`) on Windows

A step-by-step guide to installing the Antigravity CLI, the terminal coding agent from Google, on Windows 10/11 using PowerShell. The command you run afterwards is `agy`.

**Tested on:** Windows, PowerShell 5.1
**Last updated:** December 2026

> Install commands and versions change over time. Treat the official download page as the source of truth and use this guide for the surrounding steps (PATH, sign-in, first run, troubleshooting).

---

## Prerequisites

- Windows 10 or 11
- PowerShell (the built-in Windows PowerShell 5.1 works)
- A Google account for sign-in
- A web browser (used for the sign-in step)

---

## Step 1: Get the install command from the official page

Open the official download page and select the **Windows** tab (next to macOS and Linux):

**https://antigravity.google/download#antigravity-cli**

Copy the Windows install command shown there and run it in PowerShell.

### Alternative install methods

These are package-manager options. Check that the package exists before relying on it.

**winget** (a package named `Google.AntigravityCLI` has been reported; verify first):

```powershell
winget search antigravity
winget install Google.AntigravityCLI
```

**Chocolatey** (community-maintained package, not published by Google; it downloads the official binary from Google's storage bucket at install time):

```powershell
choco install antigravity-cli -y
```

---

## Step 2: Add `agy` to your PATH

After installing, you may see:

```
Warning: C:\Users\<USER>\AppData\Local\agy\bin is not present in your active Environment PATH.
Antigravity CLI binary placed successfully at C:\Users\<USER>\AppData\Local\agy\bin\agy.exe
```

The binary is installed, but Windows doesn't know where to find it yet.

### Option A: use it in the current window only

```powershell
$env:Path += ";$env:LOCALAPPDATA\agy\bin"
agy
```

### Option B: add it permanently

```powershell
$old = [Environment]::GetEnvironmentVariable("Path", "User")
if ($old -notlike "*AppData\Local\agy\bin*") {
    [Environment]::SetEnvironmentVariable("Path", "$old;$env:LOCALAPPDATA\agy\bin", "User")
}
```

Then **close PowerShell completely and open a new window** (PATH changes only apply to new sessions).

### Option C: run it by full path (no PATH change)

```powershell
& "$env:LOCALAPPDATA\agy\bin\agy.exe"
```

---

## Step 3: Verify the installation

In a new PowerShell window:

```powershell
agy --version
```

A version number means the install and PATH are correct.

---

## Step 4: Start the agent in your project folder

Run `agy` from inside the project you want it to work on:

```powershell
cd D:\path\to\your\project
agy
```

---

## Step 5: Sign in

On first launch:

1. `agy` opens a browser window asking you to sign in with your Google account.
2. After you approve access, the page shows a one-time authentication code.
3. Click **Copy to clipboard**.
4. Return to the PowerShell window, **right-click** to paste the code (Ctrl+V may not work in older consoles) and press **Enter**.

You should now see the `agy` prompt and can start giving it coding tasks.

> **Do not share the code.** It is tied to your Google account. It expires quickly and works only once, but blur it in any screenshots and never paste it into issues, chats or commits.

---

## Troubleshooting

| Problem | Fix |
|---------|-----|
| `agy` is not recognized | PATH is not set or the terminal wasn't restarted. Apply Step 2, then open a **new** PowerShell window. Check with `$env:Path -split ";" \| Select-String agy`. |
| "Not present in your active Environment PATH" warning after install | Expected on first install. See Step 2. |
| Sign-in code is rejected or "expired" | The code timed out or was already used. Close `agy`, start it again and get a fresh code. |
| Paste doesn't work in the terminal | Right-click inside the window to paste. |
| Package manager can't find the package | Use the install command from the official download page (Step 1) instead. |
| Script execution blocked | Run the command from a normal PowerShell window; for downloaded `.ps1` files use `powershell -ExecutionPolicy Bypass -File .\script.ps1`. |

---

## Uninstall

Remove the install folder and the PATH entry:

```powershell
Remove-Item -Recurse -Force "$env:LOCALAPPDATA\agy"
```

Then remove `...\AppData\Local\agy\bin` from your user `Path` in **Settings > System > About > Advanced system settings > Environment Variables**.

If you installed with a package manager, uninstall with it instead (for example `choco uninstall antigravity-cli`).

---

## Security notes

- Download only from the official page (or a package manager you trust). The Chocolatey package is community-maintained.
- Never commit authentication codes, access tokens or `application_default_credentials.json` files to a repository.
- Replace usernames, project IDs and email addresses with placeholders before publishing logs or screenshots.
- Review what an AI coding agent is about to run or change before approving it, especially shell commands.

---

## References

- Official download page: https://antigravity.google/download#antigravity-cli
- Terms of service: https://antigravity.google/terms
