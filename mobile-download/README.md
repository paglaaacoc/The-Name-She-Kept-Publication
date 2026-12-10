# Literary Editor Mobile 2.0 beta 7
Compiled PWA only. Pre-audit qualification beta, not a production release or physical iPhone certification.
Source checkpoint: ec565623a77bc1e54218a3744614d9e2c5a43081.
Packaging checks: 15 core, 26 Chromium and 16 Linux WebKit tests passed; locked npm ci install; zero reported runtime dependency vulnerabilities; ZIP integrity passed.
Includes the corrected installed-PWA idle viewport and bottom safe area, preserved keyboard shell, backup and publication concurrency hardening, and 500,000-word synthetic real IndexedDB stress tests.
Before updating, save a verified backup externally from the installed PWA and separately from Safari if they contain distinct data. Extract the whole ZIP and deploy all files including _headers to the existing HTTPS origin/path. Close related app/Safari instances, then reopen online. Do not clear website data or uninstall the PWA. Confirm Beta 7 and test the entire bottom bar on the Home Screen PWA with and without keyboard. Native iPhone verification and independent audit remain necessary. No manuscript data in package.
