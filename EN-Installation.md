# Installation

[العربية](AR-Installation) · Next: [Quick Start](EN-Quick-Start)

**You need:** Windows 10 or 11 (64-bit) and RPCS3 already on your PC. You don't need to install anything else; .NET is already included.

## 1. Download

Go to the [latest release](https://github.com/HAKAMIQ/R3Config/releases/latest) and download the ZIP, for example `R3Config-1.0.0-win-x64-portable.zip`.

## 2. Check the file (recommended)

The release page also shows a SHA-256 code for the ZIP. Open PowerShell in your Downloads folder and run:

```powershell
Get-FileHash .\R3Config-1.0.0-win-x64-portable.zip -Algorithm SHA256
```

If the result matches the code on the release page, you're good. If it doesn't, delete the file and download it again.

## 3. Unzip and run

Unzip the folder anywhere and double-click `R3Config.exe`. This window opens:

![R3Config on first start](https://raw.githubusercontent.com/wiki/HAKAMIQ/R3Config/img-en-01-first-run.png)

If Windows shows a blue "Windows protected your PC" box: the app isn't code-signed, so this is expected. If the file check in step 2 matched, click **More info**, then **Run anyway**.

That's it: no installer and no setup.

<details>
<summary>Where does R3Config keep its stuff? How do I remove it?</summary>

- Its own preferences: `%LOCALAPPDATA%\R3Config`
- Backups of your RPCS3 files: `<RPCS3 folder>\config\R3Bkp`

To remove it, delete the R3Config folder. You can also delete `%LOCALAPPDATA%\R3Config`. Backups stay in place until you delete them.

</details>

---

Next: **[Quick Start →](EN-Quick-Start)**
