Here’s a ready-to-paste **README.md** for your GitHub repo. I kept it accurate to your script and added safety notes, usage steps, and troubleshooting.

---

# Windows Debloat & App Reinstallation Prevention (PowerShell)

This script removes a curated set of preinstalled Microsoft apps (“bloatware”) from **current users** and **future users** on Windows, and applies policies to prevent Windows from automatically reinstalling them or showing consumer app suggestions.

> ⚠️ **Warning**
> This script makes system-wide changes and requires **Administrator** privileges. It will uninstall apps for all users and set policies that can **disable the Microsoft Store** if enabled. Test in a VM or Windows Sandbox before using on a production PC.

---

## What it does

1. **Removes provisioned packages** (affects *future* user profiles).
2. **Removes installed packages** (for *all existing* users, with a retry without `-AllUsers`).
3. **Applies policies via registry** to block consumer features and Store auto-downloads (optionally disables the Store UI).

The script prints a clear status per app: **SUCCESS**, **FAILED**, or **NOT FOUND**.

---

## Apps targeted

```
Microsoft.Microsoft3DViewer
Microsoft.WindowsFeedbackHub
Microsoft.XboxGamingOverlay
Microsoft.XboxApp
Microsoft.XboxGameOverlay
Microsoft.Xbox.TCUI
Microsoft.XboxIdentityProvider
Microsoft.GamingApp
Microsoft.SkypeApp
Microsoft.People
Microsoft.WindowsMaps
Microsoft.BingWeather
Clipchamp.Clipchamp
Microsoft.Bingnews
Microsoft.Todos                  # Microsoft To Do
microsoft.windowscommunicationsapps  # Mail & Calendar + New Outlook (bundle)
Microsoft.PowerAutomateDesktop   # Power Automate
MicrosoftCorporationII.QuickAssist
Microsoft.MicrosoftSolitaireCollection
Microsoft.XboxSpeechToTextOverlay
Microsoft.Edge.GameAssist
```

> ℹ️ Notes
> • Some packages may be **deprecated or renamed** on newer Windows builds, resulting in “NOT FOUND” (expected).
> • `microsoft.windowscommunicationsapps` is the legacy **Mail & Calendar**. New Outlook is `Microsoft.OutlookForWindows` (not included here).
> • `Microsoft.Edge.GameAssist` typically isn’t an Appx package; “NOT FOUND” is normal.

---

## Requirements

* Windows 10 or 11
* PowerShell (Windows PowerShell 5.1 or PowerShell 7+)
* Run as **Administrator**

---

## Usage

1. **Clone or download** this repository.
2. Open **PowerShell as Administrator**.
3. (Optional) Unblock the script:

   ```powershell
   Unblock-File -Path .\Debloat.ps1
   ```
4. **Run**:

   ```powershell
   Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope Process -Force
   .\Debloat.ps1
   ```

The console will display progress and results for each app and policy.

---

## What policies are set

The script configures these registry values:

* `HKLM\SOFTWARE\Policies\Microsoft\Windows\CloudContent\DisableConsumerFeatures = 1`
* `HKLM\SOFTWARE\Policies\Microsoft\WindowsStore\AutoDownload = 2` (turn off automatic downloads)
* `HKLM\SOFTWARE\Policies\Microsoft\WindowsStore\RemoveWindowsStore = 1` (**disables the Store UI**)

> 💡 If you want to keep the Microsoft Store available, remove or comment out the `RemoveWindowsStore` line before running.

---

## Testing safely (before production)

* **Windows Sandbox** (fast, disposable)
* **Virtual Machine** with a snapshot (VirtualBox, VMware, Hyper-V)
* **Spare test machine**

---

## Optional: Dry-run mode (preview only)

The script as provided **performs removals**. If you want a preview-only run, temporarily replace each removal call with a `Write-Host` line, e.g.:

```powershell
# Replace:
# Remove-AppxProvisionedPackage -Online -PackageName $pkg.PackageName
# Remove-AppxPackage -Package $pkg.PackageFullName -AllUsers

Write-Host "[DRY RUN] Would remove $($pkg.DisplayName or $pkg.Name)"
```

Or create a `-DryRun` switch and branch on it.

---

## Rollback & restore

* Many removed apps can be reinstalled from the **Microsoft Store** (if not disabled).
* For provisioned packages, you can re-add them with DISM or by reinstalling from the Store / official installers.
* To re-enable the Store UI, set:

  ```reg
  HKLM\SOFTWARE\Policies\Microsoft\WindowsStore\RemoveWindowsStore = 0
  ```

  or delete that value, then sign out/in or reboot.

> Tip: Keep a record of what was removed (copy console output). For enterprise environments, consider logging to a file or CSV.

---

## Known limitations

* Some built-in components are **protected** and cannot be fully removed.
* Package names and availability vary across Windows builds and regions; expect **“NOT FOUND”** for some entries.
* Removing/Disabling the Store can impact **app updates** and certain provisioning workflows.

---

## Contributing

Issues and PRs are welcome. If you add or update package IDs, please include:

* Windows build/version tested
* Exact package name(s)
* Before/after behavior

---

## Disclaimer

Use at your own risk. The author(s) are not responsible for any data loss or system issues resulting from the use of this script. Always back up and test in a non-production environment first.
