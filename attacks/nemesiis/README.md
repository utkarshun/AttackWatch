# NemesIIS (CVE-2026-142748): the whole story in simple words

*Status as of 27 December 2026. Details may change.*

## In one line
A flaw in classic ASP.NET (.NET Framework) on Microsoft's IIS web server let an attacker run code on a server **without logging in**.

## What normally happens
You open a web address. IIS receives the request, a worker process (`w3wp.exe`) runs the website's code, and the page comes back to you. The address is only a request for something. It should never become an instruction.

## What went wrong
A specially built, very long web address could make the server mix part of the attacker's text into the code it was preparing. The server then compiled and ran it. This is called **remote code execution (RCE)**.

*Analogy:* a chef who reads a note on the order slip and treats it as part of the recipe.

## Timeline (2026)
| Date | What happened |
|---|---|
| 2 Dec | Adam Kues (Searchlight Cyber) reported the flaw to Microsoft |
| 8 Dec | Microsoft released the fix |
| 9 Dec | Real attacks were observed |
| 12 Dec | Huntress saw ransomware in a limited number of cases |

## What attackers did after getting in
- Ran checks such as `whoami` and `ipconfig`
- Planted webshells (hidden back doors)
- Ran cryptominers
- Stole credentials and ASP.NET machine keys
- In some cases, deployed ransomware

## How big was it?
Huntress counted at least 3,722 attacked servers in about 3,354 organisations by 15 December. This is only what Huntress could see, not a worldwide total.

## What defenders should do
1. Install the .NET Framework security update and restart.
2. Check whether anyone got in **before** the patch: unusual child processes of `w3wp.exe`, new files in website folders, new accounts.
3. Change the ASP.NET machine keys.

**Patching closes the door. It does not remove someone who is already inside.**

## Sources
- [Huntress: Exploitation of NemesIIS](https://huntress.com/blog/nemesiis-exploitation-iis-aspnet)
- [OffSec: NemesIIS](https://www.offsec.com/blog/nemesiis-a-crafted-request-can-execute-code-on-iis/)
- [TrustedSec: Detection and response](https://trustedsec.com/blog/nemesiis-detection-and-response)
- [Elastic Security Labs: Hunting after exploitation](https://www.elastic.co/security-labs/threat-command/nemesiis-post-exploitation-hunting-iis)
- [Microsoft Security Update Guide](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142748)

*This page is for learning and defence. It contains no exploit code.*
