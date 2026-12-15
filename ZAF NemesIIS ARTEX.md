# ZAF for the NemesIIS / ARTEX Attacks

December 2026 · ZTUnion

**An attacker who takes the server should not get its keys.**

In December 2026, Microsoft reported that attackers used ARTEX and similar agentic offensive frameworks to exploit NemesIIS (CVE-2026-142748), a critical ASP.NET vulnerability. [1][2] Attackers used it to plant webshells on US government servers. [2] In one ARTEX campaign, attackers went from first targeting to highly privileged cloud access in under three hours. [1] The speed is new. The exposure is not: a vulnerable server, and whatever authority it holds once compromised.

## Where ZAF fits

ZAF holds the credentials for protected resources and checks each call before it reaches the resource. An attacker who takes over an ASP.NET server gets the server's identity, not its keys, and can do only what policy allows. Patching and endpoint protection stop the exploit. ZAF limits what follows.

| # | Attack stage | How ZAF helps |
|---|---|---|
| 1 | **ARTEX exploits an exposed, unpatched ASP.NET server.** | Patching, less public exposure, and web and endpoint protection stop this step. ZAF's records show which ZAF-protected credentials and backends the server uses, so responders know what is at risk on those paths. |
| 2 | **The attacker tries to reach backend services.** | The server holds handles, not credentials. A handle stands in for a credential and is useless outside ZAF. ZAF adds the real credential only for a validated caller, so a webshell finds no ZAF-protected credential to take and use elsewhere. A handle used from another machine fails caller validation, and that call exposes the leak. |
| 3 | **The attacker uses the server's authority to read data, pull secrets, or make changes.** | A ZAF guard at the resource checks each request against the owner-approved action and current policy. Permission to read a record does not allow exporting mailboxes or changing access controls. With enforcement on, if ZAF cannot decide, it denies. |
| 4 | **Responders contain and recover.** | Revoke the server's authorization in ZAF. Rotate ZAF-held credentials at the service with no code changes; workloads keep sending the same handles. ZAF logs, if enabled, record each request and decision; resource logs confirm what happened. Credentials exposed outside ZAF still need rotation. |

## Deployment condition

ZAF constrains an attacker only when every path to protected resources goes through it. A server that can reach a backend directly, use a local credential, or act through an unmediated OS or network path can bypass ZAF. ZAF runs as a network proxy and needs no application code changes, so routing every path through it is practical. In passive mode, ZAF lets unregistered callers through and records them, so you can map every path before enforcing, one credential at a time.

## Patching is not enough

Patching closes NemesIIS. Attackers who already took keys or credentials can keep access after the update. [1] Removing persistence and rotating credentials, machine keys, and application secrets address that. ZAF keeps credentials out of workloads and limits what a compromised server can do, which shrinks both the damage and the cleanup.

ZAF Willamette, the open-source ZAF reference implementation, is at [github.com/ztunion/ZAF-Willamette](https://github.com/ztunion/ZAF-Willamette).

## Sources

[1] Microsoft Security Blog, ["Beyond patching: Protecting your business against AI-enabled attacks like ARTEX"](https://www.microsoft.com/en-us/security/blog/2026/12/11/beyond-patching-protecting-your-business-against-ai-enabled-attacks-like-artex/), Dec. 11, 2026.

[2] The Register, ["Chinese-speaking cyberattackers targeted NASA, DOE, other agencies using ARTEX kit and NemesIIS flaw"](https://www.theregister.com/cyber-crime/2026/12/14/chinese-speaking-cyberattackers-targeted-nasa-doe-other-agencies-using-artex-kit-and-nemesiis-flaw/5316528), Dec. 14, 2026.

---
##@
© 2026 ZTUnion LLC. All rights reserved.  Contact: [info@ztunion.com](mailto:info@ztunion.com)
