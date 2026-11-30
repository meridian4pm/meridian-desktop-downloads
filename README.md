# Meridian desktop downloads

Installers for the Meridian Windows timer, published as versioned GitHub releases.
This repository holds release files only. The application source is not here.

Download from https://www.meridian4pm.com/download, which lists each release's version,
size and SHA-256 checksum, and explains how to install it.

## Check a download

In PowerShell, in the folder you saved the installer to:

```powershell
Get-FileHash -Algorithm SHA256 .\Meridian-Setup-<version>-x64.exe
```

The result must match the SHA-256 on the download page and in the release notes. If it does not,
delete the file and do not run it.

Releases are never replaced: a fix ships as a new version.
