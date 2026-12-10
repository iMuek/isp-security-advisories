# Vulnerability Advisories for ISPs — Master IT Support

Security information for Internet Service Providers (ISPs), in three parts:
- **Advisories:** concise notes on vulnerabilities affecting equipment and software used by ISPs: what the issue is, who is affected, how severe it is according to the official source, and what to do now.
- **Abuse list** ([abuse/](abuse/)): one CSV per UTC day with the external IP addresses that attacked our network and that we reported to AbuseIPDB.
- **MikroTik block list** ([mikrotik/](mikrotik/)): the same addresses as plain text, one IPv4 per line, with its SHA-256 checksum.

**Maintained by:** Master IT Support · **Updated:** whenever a new advisory is published, with a weekly summary.

## Latest
| CVE published | ID | CVE | Product | Severity | Advisory |
|---|---|---|---|---|---|
| 2026-12-09 | MITS-2026-0071 | CVE-2026-147577 | Fortinet FortiAnalyzer and FortiManager | Critical (CVSS 3.1: 9.6) | [view](advisories/2026-12-10-CVE-2026-147577.md) |
| 2026-12-01 | MITS-2026-0047 | Several (see advisory) | Zyxel GS1200v3 switches | High (CVSS 3.1: 8.8) | [view](advisories/2026-12-07-Zyxel-GS1200v3-multiple-vulnerabilities.md) |
| 2026-11-23 | MITS-2026-0006 | CVE-2026-132779 | nginx | Medium (CVSS 4.0: 6.9) | [view](advisories/2026-11-26-CVE-2026-132779.md) |
| 2026-11-19 | MITS-2026-0009 | CVE-2026-115560 | PHP | Critical (CVSS 4.0: 9.2) | [view](advisories/2026-11-27-CVE-2026-115560.md) |
| 2026-11-18 | MITS-2026-0001 | CVE-2026-123007 | nginx | Critical (CVSS 4.0: 9.2) | [view](advisories/2026-11-26-CVE-2026-123007.md) |
| 2026-11-18 | MITS-2026-0002 | CVE-2026-123633 | nginx | Critical (CVSS 4.0: 9.2) | [view](advisories/2026-11-26-CVE-2026-123633.md) |
| 2026-11-18 | MITS-2026-0003 | CVE-2026-123634 | nginx | Critical (CVSS 4.0: 9.2) | [view](advisories/2026-11-26-CVE-2026-123634.md) |
| 2026-11-18 | MITS-2026-0004 | CVE-2026-121810 | nginx | Critical (CVSS 4.0: 9.2) | [view](advisories/2026-11-26-CVE-2026-121810.md) |
| 2026-11-18 | MITS-2026-0005 | CVE-2026-113425 | nginx | Critical (CVSS 4.0: 9.2) | [view](advisories/2026-11-26-CVE-2026-113425.md) |
| 2026-11-18 | MITS-2026-0011 | CVE-2026-118899 | nginx | High (CVSS 4.0: 8.7) | [view](advisories/2026-11-27-CVE-2026-118899.md) |
| 2026-11-18 | MITS-2026-0012 | CVE-2026-125283 | nginx | Medium (CVSS 4.0: 6.9) | [view](advisories/2026-11-27-CVE-2026-125283.md) |
| 2026-11-18 | MITS-2026-0013 | CVE-2026-120967 | nginx | Medium (CVSS 4.0: 6.3) | [view](advisories/2026-11-27-CVE-2026-120967.md) |
| 2026-11-18 | MITS-2026-0014 | CVE-2026-123640 | nginx | Medium (CVSS 4.0: 6.9) | [view](advisories/2026-11-27-CVE-2026-123640.md) |
| 2026-11-18 | MITS-2026-0015 | CVE-2026-120993 | nginx | Medium (CVSS 4.0: 6.9) | [view](advisories/2026-11-27-CVE-2026-120993.md) |
| 2026-11-06 | MITS-2026-0094 | CVE-2026-19868 | SonicWall SonicOS SSLVPN | High (CVSS 3.1: 7.1) | [view](advisories/2026-12-10-CVE-2026-19868.md) |
| 2026-11-05 | MITS-2026-0024 | CVE-2026-123158 | OpenSSH | High (CVSS 3.1: 8.1) | [view](advisories/2026-11-28-CVE-2026-123158.md) |
| 2026-11-03 | MITS-2026-0057 | CVE-2026-118527 | Ivanti Connect Secure | Medium (CVSS 3.1: 4.3) | [view](advisories/2026-12-07-CVE-2026-118527.md) |
| 2026-10-28 | MITS-2026-0033 | CVE-2026-103406 | Juniper Session Smart Conductor / Router | Critical (CVSS 3.1: 9.8) | [view](advisories/2026-11-28-CVE-2026-103406.md) |
| 2026-10-28 | MITS-2026-0050 | CVE-2026-76418 | Cisco Secure Firewall ASA and FTD | High (CVSS 3.1: 8.6) | [view](advisories/2026-12-07-CVE-2026-76418.md) |
| 2026-10-22 | MITS-2026-0017 | CVE-2026-111497 | Brotli / Node.js | Critical (CVSS 4.0: 9.2) | [view](advisories/2026-11-28-CVE-2026-111497.md) |
| 2026-10-21 | MITS-2026-0007 | CVE-2026-109618 | PHP | Critical (CVSS 4.0: 9.2) | [view](advisories/2026-11-27-CVE-2026-109618.md) |
| 2026-10-21 | MITS-2026-0008 | CVE-2026-109619 | PHP | Critical (CVSS 4.0: 9.2) | [view](advisories/2026-11-27-CVE-2026-109619.md) |
| 2026-10-21 | MITS-2026-0048 | CVE-2026-76466 | Cisco Expressway Series | Critical (CVSS 3.1: 9.8) | [view](advisories/2026-12-07-CVE-2026-76466.md) |
| 2026-10-14 | MITS-2026-0041 | CVE-2026-0322 | Palo Alto Networks PAN-OS | High (CVSS 4.0: 8.6) | [view](advisories/2026-12-06-CVE-2026-0322.md) |
| 2026-10-14 | MITS-2026-0051 | CVE-2026-76519 | Cisco Secure Email Gateway | Critical (CVSS 3.1: 9.8) | [view](advisories/2026-12-07-CVE-2026-76519.md) |
| 2026-10-13 | MITS-2026-0056 | CVE-2026-104935 | Ivanti Connect Secure | High (CVSS 3.1: 8.6) | [view](advisories/2026-12-07-CVE-2026-104935.md) |
| 2026-10-01 | MITS-2026-0059 | CVE-2026-104286 | Fortinet FortiMail | Critical (CVSS 3.1: 9.8) | [view](advisories/2026-12-07-CVE-2026-104286.md) |
| 2026-09-30 | MITS-2026-0053 | CVE-2026-76504 | Cisco Catalyst SD-WAN Manager | Critical (CVSS 3.1: 9.8) | [view](advisories/2026-12-07-CVE-2026-76504.md) |
| 2026-09-22 | MITS-2026-0060 | CVE-2026-94127 | F5 BIG-IP APM | Critical (CVSS 3.1: 9.8) | [view](advisories/2026-12-07-CVE-2026-94127.md) |
| 2026-09-16 | MITS-2026-0054 | CVE-2026-76460 | Cisco Identity Services Engine | Critical (CVSS 3.1: 10.0) | [view](advisories/2026-12-07-CVE-2026-76460.md) |
| 2026-09-14 | MITS-2026-0052 | CVE-2026-76461 | Cisco Secure Email Gateway | Critical (CVSS 3.1: 9.8) | [view](advisories/2026-12-07-CVE-2026-76461.md) |
| 2026-09-05 | MITS-2026-0034 | CVE-2026-67276 | MikroTik RouterOS | Critical (CVSS 4.0: 9.2) | [view](advisories/2026-11-28-CVE-2026-67276.md) |
| 2026-09-05 | MITS-2026-0035 | CVE-2026-67278 | MikroTik RouterOS | Medium (CVSS 4.0: 6.3) | [view](advisories/2026-11-28-CVE-2026-67278.md) |
| 2026-09-05 | MITS-2026-0036 | CVE-2026-67281 | MikroTik RouterOS | High (CVSS 4.0: 8.7) | [view](advisories/2026-11-28-CVE-2026-67281.md) |
| 2026-09-05 | MITS-2026-0022 | CVE-2026-86060 | MikroTik RouterOS | Critical (CVSS 4.0: 9.2) | [view](advisories/2026-11-28-CVE-2026-86060.md) |
| 2026-09-05 | MITS-2026-0021 | CVE-2026-67277 | MikroTik RouterOS | High (CVSS 4.0: 8.8) | [view](advisories/2026-11-28-CVE-2026-67277.md) |
| 2026-09-05 | MITS-2026-0023 | CVE-2026-67279 | MikroTik RouterOS | Medium (CVSS 4.0: 6.9) | [view](advisories/2026-11-28-CVE-2026-67279.md) |
| 2026-09-01 | MITS-2026-0095 | CVE-2026-83548 | SonicWall SMA1000 Appliances | Critical (CVSS 3.0: 10.0) | [view](advisories/2026-12-10-CVE-2026-83548.md) |
| 2026-09-01 | MITS-2026-0096 | CVE-2026-83549 | SonicWall SMA1000 Appliances | High (CVSS 3.0: 7.8) | [view](advisories/2026-12-10-CVE-2026-83549.md) |
| 2026-08-19 | MITS-2026-0049 | CVE-2026-20320 | Cisco BroadWorks | High (CVSS 3.1: 7.5) | [view](advisories/2026-12-07-CVE-2026-20320.md) |
| 2026-08-11 | MITS-2026-0061 | CVE-2026-20349 | Cisco Secure Firewall ASA and FTD | High (CVSS 3.1: 8.6) | [view](advisories/2026-12-08-CVE-2026-20349.md) |
| 2026-07-29 | MITS-2026-0062 | CVE-2026-20316 | Cisco Secure Firewall Management Center | Medium (CVSS 3.1: 5.3) | [view](advisories/2026-12-08-CVE-2026-20316.md) |
| 2026-07-14 | MITS-2026-0097 | CVE-2026-15409 | SonicWall SMA1000 Appliances | Critical (CVSS 3.0: 10.0) | [view](advisories/2026-12-10-CVE-2026-15409.md) |
| 2026-07-14 | MITS-2026-0098 | CVE-2026-15410 | SonicWall SMA1000 Appliances | High (CVSS 3.0: 7.2) | [view](advisories/2026-12-10-CVE-2026-15410.md) |
| 2026-07-04 | MITS-2026-0029 | CVE-2026-53362 | Linux kernel | High (CVSS 3.1: 7.8) | [view](advisories/2026-11-28-CVE-2026-53362.md) |
| 2026-06-25 | MITS-2026-0027 | CVE-2026-53266 | Linux kernel | High (CVSS 3.1: 8.8) | [view](advisories/2026-11-28-CVE-2026-53266.md) |
| 2026-06-16 | MITS-2026-0040 | CVE-2026-7273 | Zyxel GS1900 switches | High (CVSS 3.1: 8.8) | [view](advisories/2026-12-06-CVE-2026-7273.md) |
| 2026-06-15 | MITS-2026-0064 | CVE-2026-20262 | Cisco Catalyst SD-WAN Manager | Medium (CVSS 3.1: 6.5) | [view](advisories/2026-12-08-CVE-2026-20262.md) |
| 2026-06-09 | MITS-2026-0069 | CVE-2026-25089 | Fortinet FortiSandbox | Critical (CVSS 3.1: 9.8) | [view](advisories/2026-12-08-CVE-2026-25089.md) |
| 2026-06-09 | MITS-2026-0070 | CVE-2026-10520 | Ivanti Sentry | Critical (CVSS 3.1: 10.0) | [view](advisories/2026-12-08-CVE-2026-10520.md) |
| 2026-06-04 | MITS-2026-0065 | CVE-2026-20245 | Cisco Catalyst SD-WAN Controller, Manager and Validator | High (CVSS 3.1: 7.8) | [view](advisories/2026-12-08-CVE-2026-20245.md) |
| 2026-06-03 | MITS-2026-0063 | CVE-2026-20230 | Cisco Unified Communications Manager | High (CVSS 3.1: 8.6) | [view](advisories/2026-12-08-CVE-2026-20230.md) |
| 2026-05-30 | MITS-2026-0020 | CVE-2026-46242 | Linux kernel (incl. Proxmox VE) | High (CVSS 3.1: 7.8) | [view](advisories/2026-11-28-CVE-2026-46242.md) |
| 2026-05-23 | MITS-2026-0025 | CVE-2026-46300 | Linux kernel | High (CVSS 3.1: 7.8) | [view](advisories/2026-11-28-CVE-2026-46300.md) |
| 2026-05-13 | MITS-2026-0043 | CVE-2026-0257 | Palo Alto Networks PAN-OS | High (CVSS 4.0: 7.8) | [view](advisories/2026-12-06-CVE-2026-0257.md) |
| 2026-05-06 | MITS-2026-0042 | CVE-2026-0300 | Palo Alto Networks PAN-OS | Critical (CVSS 4.0: 9.3) | [view](advisories/2026-12-06-CVE-2026-0300.md) |
| 2026-04-22 | MITS-2026-0019 | CVE-2026-31431 | Linux kernel (incl. Proxmox VE) | High (CVSS 3.1: 7.8) | [view](advisories/2026-11-28-CVE-2026-31431.md) |
| 2026-04-14 | MITS-2026-0058 | CVE-2025-61624 | Fortinet FortiOS and related products | Medium (CVSS 3.1: 6.0) | [view](advisories/2026-12-07-CVE-2025-61624.md) |
| 2026-04-14 | MITS-2026-0068 | CVE-2026-39808 | Fortinet FortiSandbox | Critical (CVSS 3.1: 9.8) | [view](advisories/2026-12-08-CVE-2026-39808.md) |
| 2026-04-04 | MITS-2026-0073 | CVE-2026-35616 | Fortinet FortiClient EMS | Critical (CVSS 3.1: 9.8) | [view](advisories/2026-12-10-CVE-2026-35616.md) |
| 2026-03-04 | MITS-2026-0055 | CVE-2026-20079 | Cisco Secure Firewall Management Center | Critical (CVSS 3.1: 10.0) | [view](advisories/2026-12-07-CVE-2026-20079.md) |
| 2026-02-10 | MITS-2026-0067 | CVE-2025-68686 | Fortinet FortiOS | Medium (CVSS 3.1: 5.9) | [view](advisories/2026-12-08-CVE-2025-68686.md) |
| 2026-02-06 | MITS-2026-0074 | CVE-2026-21643 | Fortinet FortiClient EMS | Critical (CVSS 3.1: 9.8) | [view](advisories/2026-12-10-CVE-2026-21643.md) |
| 2026-01-27 | MITS-2026-0072 | CVE-2026-24858 | Fortinet Multiple Products | Critical (CVSS 3.1: 9.8) | [view](advisories/2026-12-10-CVE-2026-24858.md) |
| 2026-01-21 | MITS-2026-0018 | CVE-2026-24061 | GNU InetUtils telnetd | Critical (CVSS 3.1: 9.8) | [view](advisories/2026-11-28-CVE-2026-24061.md) |
| 2026-01-21 | MITS-2026-0044 | CVE-2026-20045 | Cisco Unified CM / Unity Connection | High (CVSS 3.1: 8.2) | [view](advisories/2026-12-06-CVE-2026-20045.md) |
| 2026-01-13 | MITS-2026-0066 | CVE-2025-25249 | Fortinet FortiOS and FortiSwitchManager | High (CVSS 3.1: 8.1) | [view](advisories/2026-12-08-CVE-2025-25249.md) |
| 2025-12-17 | MITS-2026-0099 | CVE-2025-40602 | SonicWall SMA1000 appliance | Medium (CVSS 3.0: 6.6) | [view](advisories/2026-12-10-CVE-2025-40602.md) |
| 2025-12-09 | MITS-2026-0075 | CVE-2025-59718 | Fortinet Multiple Products | Critical (CVSS 3.1: 9.8) | [view](advisories/2026-12-10-CVE-2025-59718.md) |
| 2025-11-18 | MITS-2026-0077 | CVE-2025-58034 | Fortinet FortiWeb | High (CVSS 3.1: 7.2) | [view](advisories/2026-12-10-CVE-2025-58034.md) |
| 2025-11-14 | MITS-2026-0076 | CVE-2025-64446 | Fortinet FortiWeb | Critical (CVSS 3.1: 9.8) | [view](advisories/2026-12-10-CVE-2025-64446.md) |
| 2025-10-13 | MITS-2026-0028 | CVE-2025-39964 | Linux kernel | High (CVSS 3.1: 7.8) | [view](advisories/2026-11-28-CVE-2025-39964.md) |
| 2025-09-05 | MITS-2026-0026 | CVE-2025-39682 | Linux kernel | Critical (CVSS 3.1: 9.8) | [view](advisories/2026-11-28-CVE-2025-39682.md) |
| 2025-07-17 | MITS-2026-0078 | CVE-2025-25257 | Fortinet FortiWeb | Critical (CVSS 3.1: 9.8) | [view](advisories/2026-12-10-CVE-2025-25257.md) |
| 2025-05-13 | MITS-2026-0079 | CVE-2025-32756 | Fortinet Multiple Products | Critical (CVSS 3.1: 9.8) | [view](advisories/2026-12-10-CVE-2025-32756.md) |
| 2025-02-11 | MITS-2026-0116 | CVE-2025-24472 | Fortinet FortiOS and FortiProxy | Critical (CVSS 3.1: 9.8) | [view](advisories/2026-12-10-CVE-2025-24472.md) |
| 2025-01-22 | MITS-2026-0113 | CVE-2025-23006 | SonicWall SMA1000 Appliances | Critical (CVSS 3.0: 9.8) | [view](advisories/2026-12-10-CVE-2025-23006.md) |
| 2025-01-14 | MITS-2026-0080 | CVE-2024-55591 | Fortinet FortiOS and FortiProxy | Critical (CVSS 3.1: 9.8) | [view](advisories/2026-12-10-CVE-2024-55591.md) |
| 2025-01-07 | MITS-2026-0112 | CVE-2024-53704 | SonicWall SonicOS | High (CVSS 3.0: 8.2) | [view](advisories/2026-12-10-CVE-2024-53704.md) |
| 2024-10-23 | MITS-2026-0081 | CVE-2024-47575 | Fortinet FortiManager | Critical (CVSS 3.1: 9.8) | [view](advisories/2026-12-10-CVE-2024-47575.md) |
| 2024-08-22 | MITS-2026-0111 | CVE-2024-40766 | SonicWall SonicOS | Critical (CVSS 3.0: 9.3) | [view](advisories/2026-12-10-CVE-2024-40766.md) |
| 2024-03-12 | MITS-2026-0083 | CVE-2023-48788 | Fortinet FortiClient EMS | Critical (CVSS 3.1: 9.8) | [view](advisories/2026-12-10-CVE-2023-48788.md) |
| 2024-02-15 | MITS-2026-0082 | CVE-2024-23113 | Fortinet Multiple Products | Critical (CVSS 3.1: 9.8) | [view](advisories/2026-12-10-CVE-2024-23113.md) |
| 2024-02-09 | MITS-2026-0084 | CVE-2024-21762 | Fortinet FortiOS | Critical (CVSS 3.1: 9.8) | [view](advisories/2026-12-10-CVE-2024-21762.md) |
| 2023-12-04 | MITS-2026-0110 | CVE-2023-44221 | SonicWall SMA100 Appliances | High (CVSS 3.0: 7.2) | [view](advisories/2026-12-10-CVE-2023-44221.md) |
| 2023-06-13 | MITS-2026-0085 | CVE-2023-27997 | Fortinet FortiOS and FortiProxy SSL-VPN | Critical (CVSS 3.1: 9.8) | [view](advisories/2026-12-10-CVE-2023-27997.md) |
| 2023-03-07 | MITS-2026-0086 | CVE-2022-41328 | Fortinet FortiOS | Medium (CVSS 3.1: 6.7) | [view](advisories/2026-12-10-CVE-2022-41328.md) |
| 2023-01-02 | MITS-2026-0087 | CVE-2022-42475 | Fortinet FortiOS | Critical (CVSS 3.1: 9.8) | [view](advisories/2026-12-10-CVE-2022-42475.md) |
| 2022-10-18 | MITS-2026-0092 | CVE-2022-40684 | Fortinet Multiple Products | Critical (CVSS 3.1: 9.8) | [view](advisories/2026-12-10-CVE-2022-40684.md) |
| 2022-03-25 | MITS-2026-0030 | CVE-2022-0995 | Linux kernel | High (CVSS 3.1: 7.8) | [view](advisories/2026-11-28-CVE-2022-0995.md) |
| 2022-03-03 | MITS-2026-0031 | CVE-2022-0492 | Linux kernel | High (CVSS 3.1: 7.8) | [view](advisories/2026-11-28-CVE-2022-0492.md) |
| 2022-01-04 | MITS-2026-0115 | CVE-2021-44168 | Fortinet FortiOS | Low (CVSS 3.1: 3.3) | [view](advisories/2026-12-10-CVE-2021-44168.md) |
| 2021-12-07 | MITS-2026-0109 | CVE-2021-20038 | SonicWall SMA 100 Appliances | Critical (CVSS 3.1: 9.8) | [view](advisories/2026-12-10-CVE-2021-20038.md) |
| 2021-09-23 | MITS-2026-0108 | CVE-2021-20035 | SonicWall SMA100 Appliances | High (CVSS 3.0: 7.2) | [view](advisories/2026-12-10-CVE-2021-20035.md) |
| 2021-07-13 | MITS-2026-0107 | CVE-2021-20028 | SonicWall Secure Remote Access (SRA) | Critical (CVSS 3.0: 9.8) | [view](advisories/2026-12-10-CVE-2021-20028.md) |
| 2021-04-20 | MITS-2026-0106 | CVE-2021-20023 | SonicWall SonicWall Email Security | Medium (CVSS 3.0: 6.7) | [view](advisories/2026-12-10-CVE-2021-20023.md) |
| 2021-04-09 | MITS-2026-0104 | CVE-2021-20021 | SonicWall SonicWall Email Security | Critical (CVSS 3.0: 9.4) | [view](advisories/2026-12-10-CVE-2021-20021.md) |
| 2021-04-09 | MITS-2026-0105 | CVE-2021-20022 | SonicWall SonicWall Email Security | Medium (CVSS 3.0: 6.7) | [view](advisories/2026-12-10-CVE-2021-20022.md) |
| 2021-01-23 | MITS-2026-0103 | CVE-2021-20016 | SonicWall SSLVPN SMA100 | Critical (CVSS 3.0: 9.8) | [view](advisories/2026-12-10-CVE-2021-20016.md) |
| 2020-10-12 | MITS-2026-0102 | CVE-2020-5135 | SonicWall SonicOS | Critical (CVSS 3.0: 9.4) | [view](advisories/2026-12-10-CVE-2020-5135.md) |
| 2020-08-14 | MITS-2026-0093 | CVE-2019-5591 | Fortinet FortiOS | Medium (CVSS 3.1: 5.1) | [view](advisories/2026-12-10-CVE-2019-5591.md) |
| 2020-07-24 | MITS-2026-0090 | CVE-2020-12812 | Fortinet FortiOS | Medium (CVSS 3.1: 5.3) | [view](advisories/2026-12-10-CVE-2020-12812.md) |
| 2019-12-17 | MITS-2026-0100 | CVE-2019-7481 | SonicWall SMA100 | High (CVSS 3.0: 7.5) | [view](advisories/2026-12-10-CVE-2019-7481.md) |
| 2019-12-17 | MITS-2026-0101 | CVE-2019-7483 | SonicWall SMA100 | High (CVSS 3.0: 7.5) | [view](advisories/2026-12-10-CVE-2019-7483.md) |
| 2019-11-21 | MITS-2026-0117 | CVE-2019-6693 | Fortinet FortiOS | Medium (CVSS 3.1: 4.3) | [view](advisories/2026-12-10-CVE-2019-6693.md) |
| 2019-06-04 | MITS-2026-0088 | CVE-2018-13382 | Fortinet FortiOS and FortiProxy | Critical (CVSS 3.1: 9.1) | [view](advisories/2026-12-10-CVE-2018-13382.md) |
| 2019-06-04 | MITS-2026-0089 | CVE-2018-13379 | Fortinet FortiOS | Critical (CVSS 3.1: 9.1) | [view](advisories/2026-12-10-CVE-2018-13379.md) |
| 2019-05-29 | MITS-2026-0114 | CVE-2018-13383 | Fortinet FortiOS and FortiProxy | Medium (CVSS 3.1: 4.3) | [view](advisories/2026-12-10-CVE-2018-13383.md) |
| 2019-01-22 | MITS-2026-0091 | CVE-2018-13374 | Fortinet FortiOS and FortiADC | Medium (CVSS 3.1: 4.3) | [view](advisories/2026-12-10-CVE-2018-13374.md) |
| 2018-09-25 | MITS-2026-0032 | CVE-2018-14634 | Linux kernel | High (CVSS 3.0: 7.8) | [view](advisories/2026-11-28-CVE-2018-14634.md) |
| — | MITS-2026-0010 | Several (see advisory) | nginx / OpenResty (products that bundle them) | Not rated | [view](advisories/2026-11-27-UISP-bundled-OpenResty.md) |
| — | MITS-2026-0016 | Several (see advisory) | MikroWisp (end-of-life PHP and Node.js) | Not rated: not confirmed by Mikrosystem | [view](advisories/2026-11-27-MikroWisp-end-of-life-PHP.md) |

Dates shown are the official CVE publication dates (CVE record). index.csv also keeps our advisory date (date_utc).

[Full index by date and severity](INDEX.md) · [Weekly summaries](weekly/)

## How to use
- **Read:** open an advisory. Severity and "Recommended action" appear at the top.
- **Follow:** watch the repository, or check [INDEX.md](INDEX.md) and the [weekly summaries](weekly/).
- **Integrate:** use the data files below via their raw links.

## Formats
| File | Purpose | Raw link |
|---|---|---|
| `advisories/*.md` | Human-readable, one advisory per vulnerability | `https://raw.githubusercontent.com/iMuek/isp-security-advisories/main/advisories/<file>.md` |
| `index.csv` | Flat list: our advisory date (date_utc), ID, CVE, product, CVSS, link, CVE published date (cve_published) | `https://raw.githubusercontent.com/iMuek/isp-security-advisories/main/index.csv` |
| `abuse/YYYY-MM-DD.csv` | Daily abuse list (see [abuse/README.md](abuse/README.md)) | `https://raw.githubusercontent.com/iMuek/isp-security-advisories/main/abuse/<YYYY-MM-DD>.csv` |
| `mikrotik/ipv4-list.txt` | Plain-text IPv4 block list + `.sha256` (see [mikrotik/README.md](mikrotik/README.md)) | `https://raw.githubusercontent.com/iMuek/isp-security-advisories/main/mikrotik/ipv4-list.txt` |

## Reading an advisory
- **Severity:** the CVSS score published by the source (NVD or the vendor). We do not assign our own scores.
- **Recommended action:** the vendor's general guidance. Detailed step-by-step remediation is not included here (see Support).
- **Sources:** every advisory links to the official notice. In case of any discrepancy, the official source prevails.

## Support
- **Error in an advisory** (data, link, version): open an Issue. **Do not include your IP addresses, device names, configurations or logs.**
- **Personalized or advanced support:** ISPs that need personalized or more advanced support: contact Master IT Support — info@masteritsupport.com · +1 833-648-7877
- **Reporting a new vulnerability:** do not use Issues. See [SECURITY.md](SECURITY.md).
- **Removal from the abuse list:** email info@masteritsupport.com with the IP, the date(s) and the reason.

## What this repository does not contain
Customer data, our own or our customers' IP addresses or network details, credentials, raw logs, or full remediation guides. The only IP addresses published are the external addresses in the abuse list and the MikroTik block list.
This information is general in nature and does not replace the vendor's advisory.

## Releases and changes
Each weekly batch is published as a release tagged `YYYY-Www`, with the SHA-256 of the files that change. See [CHANGELOG.md](CHANGELOG.md). To receive only releases: Watch > Custom > Releases.

## Quick start
1. Download the IPv4 list and its checksum from the raw links above.
2. Compare the SHA-256 of the list with the `.sha256` file and with the release notes. If they differ, do not use it.
3. Test on a lab device and start with any blocking rule disabled, as described in [mikrotik/README.md](mikrotik/README.md).

## Reporting problems
- **False positive in the abuse list or the block list:** use the "False positive" issue form. A person reads every report.
- **Error in an advisory:** use the "Advisory error" issue form.
- Never post your own IP addresses, device names, configurations or logs. See [CONTRIBUTING.md](CONTRIBUTING.md) and [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).

## License
Data, advisories and documentation are licensed under [CC BY 4.0](LICENSE) (Creative Commons Attribution 4.0 International). Scripts (`.rsc`, `.sh`, `.py`, `.js` files) are licensed under the [MIT License](LICENSE-MIT).
