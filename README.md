# Thin CAD Releases

Official compiled releases and verification checksums for **Thin CAD** (Windows 10 & 11, 64-bit).

- **Website:** https://thincad.acesoftcloud.in
- **Download Page:** https://thincad.acesoftcloud.in/release/
- **Releases:** See the [Releases](../../releases) tab for installers, portable builds, and release notes.

## Included Release Assets

Each release provides:

- `ThinCad-windows-x64.msi` — Windows 64-bit installer
- `ThinCad-windows-x64-portable.zip` — Portable Windows 64-bit build (no installation required)
- `SHA256SUMS.txt` — SHA-256 checksums for verifying downloads
- `SHA256SUMS.txt.minisig` — Minisign signature for `SHA256SUMS.txt`

## Verifying Downloads (Windows PowerShell)

```powershell
Get-FileHash .\ThinCad-windows-x64.msi -Algorithm SHA256
```

Compare the output hash with the corresponding entry in `SHA256SUMS.txt`.

## License

Thin CAD is proprietary, closed-source software. See [NOTICE.txt](NOTICE.txt) for details.
