# Wave a flag — picoCTF

**Category:** General Skills
**Difficulty:** Very Easy

## Overview

An introductory challenge that provides a compiled binary and nothing else.
The point isn't a vulnerability at all — it's building the reflex of
checking a binary's own documentation before reaching for a disassembler.

## Approach

```
$ file ./warm
warm: ELF 64-bit LSB executable, x86-64 ...

$ chmod +x ./warm
$ ./warm --help
```

Most CLI tools — including intentionally-planted CTF binaries — implement
standard flag handling (`-h`/`--help`) as a matter of convention. Running
the binary with common help flags surfaces usage output that, in this
challenge, includes the flag directly.

## Why this one's worth documenting

It's the simplest possible reminder that **enumeration comes before
exploitation** — a lesson that scales up directly to real engagements:
checking `--help`, `--version`, banner output, and default configuration
before touching an exploit framework saves time on every single box in this
repo, not just this one.

## Flag

`[REDACTED]` — per picoCTF's guidelines against posting flags verbatim.
