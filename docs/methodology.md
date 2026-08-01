# Methodology

Every writeup in this repo follows the same five-section structure so they're
easy to compare and easy to skim:

1. **Recon** — port/service enumeration, what's exposed and why it matters
2. **Exploitation** — the vulnerability class, how it was identified, how it
   was exploited (commands shown, output redacted where it would contain a flag)
3. **Privilege Escalation** — the pivot from initial foothold to full access,
   when applicable
4. **Remediation** — what a defender would actually do to close this off,
   written the way I'd write it in a real finding
5. **MITRE ATT&CK Mapping** — the technique IDs that apply, so these
   writeups double as detection-engineering reference material

## Flag handling

Flags are never posted verbatim, in line with TryHackMe's and picoCTF's
writeup guidelines. Where a flag would appear, you'll see `[REDACTED]` — the
writeup shows exactly how to get there, not the destination.

## Tooling baseline

Unless a challenge calls for something specific, the toolkit is: `nmap` for
recon, `Burp Suite` for anything web, `Metasploit`/manual exploitation
depending on what's more instructive to document, and `linpeas`/manual
enumeration for privilege escalation.
