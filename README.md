# RDPowerPlus — Official Updates

This public repository contains **only release assets** for RDPowerPlus. The application source code is kept private.

## Install / update

- RDPowerPlus checks the latest release automatically at startup.
- When a newer version exists, it downloads the official release installer, verifies its SHA-256 checksum and launches the installer.
- Each release includes the RDPowerPlus.exe installer and RDPowerPlus.exe.sha256.
- The release notes include the same SHA-256 value.

## Verification

Download RDPowerPlus.exe and RDPowerPlus.exe.sha256 from the same release and compare the hash with PowerShell:

``powershell
Get-FileHash .\RDPowerPlus.exe -Algorithm SHA256
Get-Content .\RDPowerPlus.exe.sha256
``

Only download RDPowerPlus from the releases in this repository or from the official Samuel Celular channels.