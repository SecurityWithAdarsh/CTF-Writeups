# Pickle Rick — TryHackMe

**Category:** Web Exploitation / Linux Privilege Escalation
**Difficulty:** Easy
**Link:** https://tryhackme.com/room/picklerick

## Overview

Rick and Morty-themed CTF-style room: a Linux web server hosting a login
portal, with three hidden "ingredients" (flags) scattered across the
filesystem. The path is web recon → credential discovery → authenticated
command injection → filesystem enumeration.

## Recon

```
$ nmap -sC -sV -oN nmap.txt <target>
```

- `22/tcp` SSH, `80/tcp` HTTP
- `robots.txt` on the web root discloses a string that turns out to be part
  of the login credentials
- Page source / directory browsing reveals a login form and a hint pointing
  at a username

Piecing together the `robots.txt` disclosure with the visible username hint
gives a working credential pair for the web app's login page.

## Exploitation

The authenticated portion of the app exposes a "Command Panel" — a text
input that runs the entered string as a shell command server-side with no
sanitization. Classic OS command injection:

```
ls
cat "Sup3rS3cretPickl3Ingred.txt"
```

This yields the first ingredient directly. A restriction blocks the literal
string `cat` in some app builds of this room — if so, `less`, `more`, or
base64-encoding the read (`cat file | base64`) routes around the naive
string filter, which is itself worth noting as a finding: **blocklist-based
input filtering is trivially bypassed** — this app needed a strict allowlist
or, better, no free-text shell access at all.

## Privilege Escalation

```
sudo -l
```

shows the web-app user can run **all commands as root with no password**
(`(ALL) NOPASSWD: ALL`) — a Sudoers misconfiguration, not a technical
exploit. From the injected command shell:

```
sudo cat /root/3rd-ingредients.txt
```

completes the set. This is a good example of a box where the "real"
vulnerability isn't the command injection at all — it's that command
injection plus an overly permissive sudoers entry turns a web bug into
full root, instantly.

## Remediation

- Never build free-text "run this as a shell command" functionality into a
  web app; if command execution is genuinely required, use a strict
  allowlist of specific, parameterized operations
- Sudoers entries should never grant blanket `ALL` access without a
  password — scope to the specific binaries a service account actually needs
- Least privilege: the web server process should run as a dedicated,
  unprivileged user with no sudo rights at all

## MITRE ATT&CK Mapping

| Tactic | Technique | ID |
|---|---|---|
| Initial Access | Exploit Public-Facing Application | T1190 |
| Execution | Command and Scripting Interpreter | T1059 |
| Privilege Escalation | Abuse Elevation Control Mechanism (sudo) | T1548.003 |
| Discovery | Permission Groups Discovery | T1069 |

## Flags

`[REDACTED]` x3 — per TryHackMe's writeup guidelines.
