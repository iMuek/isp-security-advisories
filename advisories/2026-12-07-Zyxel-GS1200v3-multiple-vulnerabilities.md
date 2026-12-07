# Zyxel GS1200v3 Series Switches — Multiple Vulnerabilities (CVE-2026-109099 to CVE-2026-109104)

> Vulnerabilities published on 2026-12-01 (CVE records). Added to this catalog on 2026-12-07.

| Field | Details |
|---|---|
| **ID** | MITS-2026-0047 |
| **CVE** | CVE-2026-109099, CVE-2026-109100, CVE-2026-109101, CVE-2026-109102, CVE-2026-109103, CVE-2026-109104 |
| **Description** | Six flaws in the web management CGI programs and the ZON function of Zyxel GS1200v3 switch firmware (Zyxel advisory, CVE records). CVE-2026-109102: buffer overflow in the logon CGI; an unauthenticated attacker on the local network could overwrite a return address and enable a debug function. CVE-2026-109101 and CVE-2026-109103: buffer overflows in the configuration-restore and password-modification CGIs (authenticated LAN administrator). CVE-2026-109100: buffer overflow in the system-name CGI causing denial of service (authenticated LAN administrator). CVE-2026-109104: out-of-bounds write in the ZON function (authenticated LAN administrator). CVE-2026-109099: cross-site request forgery in the password-change CGI. |
| **Affected products** | GS1200-5v3 1.00(ACPS.4)C0 and earlier; GS1200-8v3 1.00(ACPT.4)C0 and earlier; GS1200-5HPv3 1.00(ACPU.4)C0 and earlier; GS1200-8HPv3 1.00(ACPV.4)C0 and earlier; GS1200-10v3 1.00(ACPW.4)C0 and earlier (Zyxel advisory). |
| **Fixed versions** | 1.00(ACPS.5)C0, 1.00(ACPT.5)C0, 1.00(ACPU.5)C0, 1.00(ACPV.5)C0 and 1.00(ACPW.5)C0 respectively (Zyxel advisory). Check Zyxel's advisories page for newer firmware. |
| **Severity** | Highest: CVSS 3.1 **8.8** (High) for CVE-2026-109102, vector `AV:A/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` (adjacent network, no authentication). The other five are 3.1: 6.8 (CVE-2026-109099, -109101, -109103; `PR:H`) and 4.5 (CVE-2026-109100, -109104; availability only). Scores are from the CNA (Zyxel); NVD lists them as Secondary and the records were "Deferred" when read. No CVSS 4.0 score is published. Weaknesses: CWE-352, CWE-120, CWE-787. |
| **CVE published** | 2026-12-01 (CVE records). |
| **Known exploited** | No exploitation is reported in the sources read; CISA's SSVC data in the CVE records lists "Exploitation: none" for all six. Presence in CISA KEV was not verified. |
| **Sources** | [Zyxel security advisory](https://www.zyxel.com/global/en/support/security-advisories/zyxel-security-advisory-for-multiple-vulnerabilities-in-gs1200v3-series-switches-12-01-2026) · CVE records (via API: `cveawg.mitre.org/api/cve/CVE-2026-109099` to `CVE-2026-109104`) · NVD (via API: `services.nvd.nist.gov/rest/json/cves/2.0?cveId=CVE-2026-109099` to `CVE-2026-109104`). |
| **Recommended action** | Install the fixed firmware for your model. Restrict access to the switch web management to a trusted management network and do not expose it to customer or untrusted segments. |
| **Published (UTC)** | 2026-12-07 |

ISPs that need personalized or more advanced support: contact Master IT Support — info@masteritsupport.com · +1 833-648-7877
