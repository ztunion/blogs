# ZTUnion Blogs

Short posts and thoughts on current attacks, advisories, and security news, across security architecture, applied cryptography, identity and authorization, complete mediation for APIs, and AI security.

Each post is a Markdown file with its version history kept in the repository. Posts are sourced and dated.

<br>

- [Three Papers in Three Weeks](Three-Papers-in-Three-Weeks.md) - Anthropic published a quantum attack on the mathematics under ML-KEM and ML-DSA, and a Stanford PhD student extended it twice in three weeks. The same month, five US agencies named the conventional algorithms to replace first without publishing why. What the lattice papers do and do not show, which post-quantum schemes the new theorems actually reach, and why checking cryptanalysis is now harder than producing it.

<br>


- [ZAF for the NemesIIS / ARTEX Attacks](ZAF-NemesIIS-ARTEX-Attacks.md) - Attackers used ARTEX and similar AI agent frameworks to exploit NemesIIS (CVE-2026-142748), a critical flaw in classic ASP.NET on .NET Framework; ARTEX agents then hunted the compromised servers for keys, tokens, and connection strings. This post walks through the attack stage by stage and shows where ZAF (Zero Trust Access Fabric) helps: the server holds handles instead of credentials, each mediated operation is checked against the owner's policy before it takes effect, and credentials can be rotated in one place without code changes. It also states the conditions ZAF needs, that ZAF has not yet been tested against ARTEX, and why patching alone is not enough.

<br>

##
Contact: info@ztunion.com · [ztunion.com](https://www.ztunion.com/)
