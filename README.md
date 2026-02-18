# QZ Tray Certificate for OneShell POS

Self-signed certificate for QZ Tray printing integration.

## Files

| File | Purpose |
|------|---------|
| `qz-certificate.pem` | Public certificate (loaded by PosClientBackend) |
| `qz-private-key.pem` | Private key (loaded by PosClientBackend for signing) |
| `override.crt` | Same as qz-certificate.pem, place in QZ Tray install directory to auto-trust |

## Certificate Details

- **Subject:** CN=OneShell QZ Tray, O=OneShell Solutions
- **Valid From:** 2026-02-18
- **Valid Until:** 2056-02-11 (30 years)
- **Algorithm:** RSA 2048-bit, SHA-256

## Setup on Client Machines (to avoid QZ Tray popup)

1. Copy `override.crt` to QZ Tray install directory:
   - **Windows:** `C:\Program Files\QZ Tray\override.crt`
   - **macOS:** `/Applications/QZ Tray.app/Contents/override.crt`
   - **Linux:** `/opt/qz-tray/override.crt`

2. Add to `qz-tray.properties` in the same directory:
   ```
   authcert.override=override.crt
   ```

3. Restart QZ Tray
