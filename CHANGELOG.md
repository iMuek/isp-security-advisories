# Changelog

Each release is tagged `YYYY-Www` (ISO week). Every release lists what changed and the SHA-256 of the files that change from release to release. Subscribe to releases only (Watch > Custom > Releases) to avoid other notifications.

## 2026-W49
- **Abuse list:** added daily files `abuse/2026-11-28.csv` to `abuse/2026-12-05.csv` (8 files).
- **IPv4 block list:** `mikrotik/ipv4-list.txt` now has 2,513 addresses (seven-day union, updated daily); SHA-256 `dce713ef10972cca127c1176be634b2c2808d8f3657bb96c43b58e102b94e671`.
- **Community files:** added CHANGELOG, CONTRIBUTING, CODE_OF_CONDUCT, a false-positive issue form, a correction issue form, and the MIT license for scripts (data and advisories stay under CC BY 4.0).

## How to verify a download
Compute the SHA-256 of the file you downloaded and compare it with the value published in the matching release and in the `.sha256` file next to the list. If they differ, do not use the file.
