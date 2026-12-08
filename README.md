# helixcmm

CMM conformance check for single-lobe helical stators. Supplied by Rotoliptic.

helixcmm reads a CMM point-cloud export, fits the helical bore geometry,
compares the part against an approved master part, and reports **PASS** or
**FLAG FOR REVIEW** with the reasons, plots, and a PDF report.

## Download

**[Download helixcmm 0.1.0 (Windows, 84 MB)](https://github.com/RPearsonRTI/helixcmm/releases/download/v0.1.0/helixcmm-0.1.0.zip)**

All files for this version, including the checksum and the IT information
sheet, are on the [release page](https://github.com/RPearsonRTI/helixcmm/releases/tag/v0.1.0).

## Verify the download

Before running or allow-listing it, check the file's SHA-256 hash matches:

```
315955ef8ddb572790119d8338328b409ee64f0cf8ec93e4bc73338af95eeef2  helixcmm-0.1.0.zip
```

In PowerShell:

```powershell
Get-FileHash .\helixcmm-0.1.0.zip -Algorithm SHA256
```

## Running it

There is no installer. Unzip the folder anywhere you can write to and
double-click `helixcmm.exe`. No administrator rights are needed, nothing is
written to the registry, and deleting the folder removes it.

The program is not code-signed, so Windows will show an "unknown publisher"
prompt the first time. Choose **More info → Run anyway**, after verifying the
hash above.

`README.txt` inside the zip explains how to use it.

## For IT and security review

See [ABOUT_THIS_SOFTWARE.txt](https://github.com/RPearsonRTI/helixcmm/releases/download/v0.1.0/ABOUT_THIS_SOFTWARE.txt)
(also inside the zip). In short:

- **No network access.** The program contains no networking code: no
  telemetry, no update check, no licence server. It runs fully offline.
- **All data stays local.** It writes only report folders where the operator
  chooses, its settings file, and a local log.
- **No certifications.** It is an internal Rotoliptic engineering tool, not a
  certified instrument. The source is available for review on request, and
  `helixcmm-cli.exe selftest` re-measures a part of known geometry and reports
  the error it found.

## Support

Contact your Rotoliptic representative.
