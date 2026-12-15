# ZAF for the NemesIIS / ARTEX Attacks

December 2026 · ZTUnion

**Possession is not permission.**

In December 2026, Microsoft reported that attackers used ARTEX and similar AI agent frameworks to exploit NemesIIS (CVE-2026-142748). [1][2][3] The flaw lets anyone who can reach a classic ASP.NET application on .NET Framework, including Exchange and SharePoint, run code as the application with a single request. [3][4] Attackers used it to plant webshells on US government servers. [2]

Once in, ARTEX agents hunted for machine keys, HashiCorp Vault references, tokens, and connection strings, and probed a local Azure Arc identity endpoint. [3][4] In a separate campaign, attackers reached highly privileged cloud access in under three hours. [1] The speed is new. The exposure is not: a vulnerable server and the authority it holds.

## Where ZAF fits

ZTUnion's [Zero Trust Access Fabric (ZAF)](https://github.com/ztunion/ZAF-Willamette) holds the credentials for protected resources and checks each call before it reaches the resource. An attacker who takes over an ASP.NET server gets the server's identity, not the backend credentials ZAF holds, and can do only what policy allows. ZAF limits what follows the exploit.

| # | Attack stage | How ZAF helps |
|---|---|---|
| 1 | **ARTEX exploits an exposed, unpatched ASP.NET server.** | Stopped by patching; reduced by less public exposure and web and endpoint protection. |
| 2 | **The attacker tries to reach backend services.** | Server holds handles, not credentials. Real credential added only by ZAF, only for a validated caller, so a webshell gets no ZAF-protected credential. Handle used from another machine fails validation and exposes the leak, where validation can tell the attacker from the server. |
| 3 | **Attacker uses the server's authority.** | Calls from the server itself pass validation, so operation policy decides. Reads limited to what policy allows; secrets in ZAF custody returned as handles. Entra directory read doesn't allow adding an application credential (ARTEX persistence) or assigning a privileged role (privilege escalation). [5] With enforcement on, undecided requests denied. |
| 4 | **Responders contain and recover.** | Revoke the server's authorization in ZAF. Rotate in one place, at ZAF, no code changes. ZAF logs (if on) record each decision; resource logs confirm effects. Credentials outside ZAF still need rotation. |

## Deployment conditions

ZAF constrains an attacker only when every path to protected resources goes through it. A server that can reach a backend directly, use a local credential, or act through an unmediated OS or network path can bypass ZAF. Three conditions close those paths:

- ZAF runs on a separate host the server cannot administer.
- Egress rules block the server's direct path to protected resources.
- The server's own cloud identity has no rights to the protected APIs.

Machine keys stay on the server; ZAF does not protect them. Database connection strings are covered only where the database protocol runs through ZAF.

ZAF runs as a network proxy and, for supported protocols, needs no application code changes, so routing every path through it is practical. In passive mode, ZAF lets unregistered callers through and records them, so you can map every path before enforcing, one credential at a time.

## Patching is not enough

Patching closes NemesIIS. Attackers who already took keys or credentials can keep access after the update. [1][3] After patching:

- Remove persistence.
- Replace machine keys and rotate exposed credentials and application secrets. [3][4]
- Block new application password credentials. [1]
- Move application sign-ins away from stored secrets. [1]

ZAF serves the same goals: it moves stored secrets out of workloads, and operation policy can deny new application credentials. That shrinks both the damage and the cleanup.

## Learn more

ZAF has not yet been tested against ARTEX. For the full design, requirements, and validation plan, see [*Possession Is Not Permission: Complete Mediation at the API Boundary*](https://github.com/ztunion/papers/blob/main/Complete%20Mediation%20at%20the%20API%20Boundary.md). ZAF Willamette, the open-source reference implementation of ZAF's caller-side gateway, is at [github.com/ztunion/ZAF-Willamette](https://github.com/ztunion/ZAF-Willamette).

## Sources

[1] Microsoft Security Blog, ["Beyond patching: Protecting your business against AI-enabled attacks like ARTEX"](https://www.microsoft.com/en-us/security/blog/2026/12/11/beyond-patching-protecting-your-business-against-ai-enabled-attacks-like-artex/), Dec. 11, 2026.

[2] The Register, ["Chinese-speaking cyberattackers targeted NASA, DOE, other agencies using ARTEX kit and NemesIIS flaw"](https://www.theregister.com/cyber-crime/2026/12/14/chinese-speaking-cyberattackers-targeted-nasa-doe-other-agencies-using-artex-kit-and-nemesiis-flaw/5316528), Dec. 14, 2026.

[3] The Hacker News, ["NemesIIS Hackers Use ARTEX AI to Hunt for ASP.NET Keys That Could Preserve Post-Patch Access"](https://thehackernews.com/2026/12/nemesiis-hackers-use-artex-ai-to-hunt.html), Dec. 12, 2026.

[4] Microsoft Security Blog, ["Critical ASP.NET and IIS vulnerabilities: Exploitation, mitigation, and Microsoft guidance"](https://www.microsoft.com/en-us/security/blog/2026/12/11/critical-asp-net-iis-vulnerabilities-exploitation-mitigation-microsoft-defender-guidance/), Dec. 11, 2026.

[5] Microsoft Threat Intelligence, ["What defenders need to know about ARTEX, the agentic AI framework threat actors abuse"](https://www.microsoft.com/en-us/security/blog/2026/11/25/what-defenders-need-to-know-artex-agentic-ai-framework-threat-actors-abuse/), Nov. 25, 2026.

---
##
© 2026 ZTUnion LLC. All rights reserved.

Contact: [info@ztunion.com](mailto:info@ztunion.com)
