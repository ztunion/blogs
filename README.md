# ZTUnion Blogs

Short posts on current attacks, advisories, and security news, and where ZAF fits.

Each post is a Markdown file with its version history kept in the repository. Posts are sourced and dated.

<br>


- [ZAF for the NemesIIS / ARTEX Attacks](ZAF%20for%20the%20NemesIIS-ARTEX%20Attacks.md) - Attackers used ARTEX and similar AI agent frameworks to exploit NemesIIS (CVE-2026-142748), a critical flaw in classic ASP.NET on .NET Framework, then hunted the compromised servers for keys, tokens, and connection strings. This post walks through the attack stage by stage and shows where ZAF helps: the server holds handles instead of credentials, each operation is checked against the owner's policy before it takes effect, and credentials can be rotated in one place without code changes. It also states the conditions ZAF needs and why patching alone is not enough.

<br>

#@
Contact: info@ztunion.com · [ztunion.com](https://www.ztunion.com/)
