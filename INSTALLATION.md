# Installation and updates

1. Install OBS Studio separately from its official website: https://obsproject.com/.
2. Visit [APX Studio Manager Releases](https://github.com/APXStudiosDev/APX-StudioManager/releases).
3. When a release is available, download `APX-Studio-Manager-Setup.exe` and its `SHA256SUMS.txt`.
4. Verify the installer checksum in PowerShell:

```powershell
Get-FileHash -LiteralPath "$env:USERPROFILE\Downloads\APX-Studio-Manager-Setup.exe" -Algorithm SHA256
```

Compare the result to the installer entry in the official checksum file. A matching checksum verifies file integrity, not independent publisher identity.

5. Run the installer if permitted by your Windows security settings. Installation is designed for the current Windows user without administrator privileges.
6. Launch Studio Manager and import your supplied `.apx` package. Close OBS before applying changes to scene collections.

## Updates

Download newer Studio Manager installers from the official release page. For overlay updates, import the newer signed package for the same product. Supported settings are retained; not every custom OBS change can be merged automatically. Back up important configurations first.

## Removal

Use Studio Manager's product removal or guided uninstall options to remove managed collections and product data as appropriate. Windows Settings > Apps can uninstall the application itself, but may retain overlay data and OBS collections.
