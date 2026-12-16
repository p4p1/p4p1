# Security Policy

## Scope

One policy for everything I run and maintain:

- **leosmith.wtf** (and any other domain I point at it) — the blog and everything behind it
- **github.com/p4p1**, **github.com/p3ng0s**, **github.com/dr0pz0n3** and **github.com/sk4r4b** — all repositories: p3ng0s, b0mb, sk4r4b, piss-loader, NTDLL-Reconstruction and anything else.
- Any infrastructure I operate for the above

If in doubt, report it.

## Reporting a vulnerability

**Preferred channel: GitHub private vulnerability reporting on this repository.**
Go to the **Security** tab → **Report a vulnerability**. It's private, keeps things off the public issue tracker, and I'm notified immediately.

Please include:

- What's affected and where (URL, repo, commit/tag if relevant)
- Steps to reproduce or a PoC
- Impact — what an attacker actually gets out of it
- Whether you've seen it exploited in the wild

English or French, whichever is easier. If the form doesn't fit what you found, reach me through any of the socials on my profile — but please don't post vulnerability details in public issues, PRs, or comments.

### What to expect

- **Acknowledgement within 72 hours** (usually faster)
- **Fix or mitigation plan within 30 days** for anything serious; I'll tell you if something lower-severity will take longer
- **Coordinated disclosure.** We agree a publication timeline before anything goes public. Default is **90 days** from the report if we haven't agreed otherwise.
- **Credit** in the advisory if you want it. Anonymous is fine too.

## What's in scope

- Vulnerabilities in the website: XSS, injection, SSRF, auth issues, anything that lets you do something the site shouldn't allow
- Leaked credentials, tokens, or keys in any of my repos, gists, or infrastructure
- Bugs in my tools that break their **own** security assumptions, for example:
  - a way to take over b0mb operator infrastructure or hit its API without valid credentials
  - a logic bug in piss-loader that sends traffic somewhere it was never supposed to go
  - anything in sk4r4b that produces unintended behavior an operator would silently rely on
- Account-takeover paths against my GitHub, blog, or infrastructure
- Impersonation: fake repos, typosquats, or sites pretending to be me or my tools

## What's not in scope

- **The tools doing what they're designed to do.** p3ng0s attacks Secure Boot. b0mb is a backend infra. piss-loader proxies C2 traffic through Chrome. That's the product, not a vulnerability — "your tool is malicious" or "Defender flags it" is not a report.
- AV/EDR detection signatures and vendor verdicts. The cat-and-mouse is the point.
- Vulnerabilities in third-party projects I contribute to (Havoc, Flipper Zero, Hak5 gear, etc.) — report those upstream.
- Hardening suggestions or style opinions without a concrete, demonstrable security impact
- Denial of service against the blog — low stakes, not a vuln
- Social engineering, phishing, or physical attempts against me personally
- Automated scanner output without manual verification

## Safe harbor

I want good-faith security research. If you act in good faith, stay within the scope above, and don't destroy data or disrupt services, I consider your research authorized and I won't pursue — or support — legal action against you. This policy is intended to provide a safe harbor under applicable law.

Use your judgment: if it would let a real attacker hurt me or my users, report it. If you're unsure whether it counts, report it anyway. I'd rather get ten duplicates than miss one real issue.
