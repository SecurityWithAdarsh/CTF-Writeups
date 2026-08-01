# Mod 26 — picoCTF

**Category:** Cryptography
**Difficulty:** Easy

## Overview

A Caesar-cipher (ROT-N / mod-26 substitution) challenge: the flag is given
encrypted, shifted by some fixed number of letters through the alphabet.
The task is to recover the shift and decode it.

## Approach

Caesar ciphers have only 26 possible shifts (mod 26, hence the name), which
makes brute force trivial — no need to reason about the shift value at all,
just generate every possibility and read off the one that produces
readable English:

```python
ciphertext = "PVJRC{...}"  # example shape only

def caesar_decrypt(text, shift):
    result = ""
    for char in text:
        if char.isalpha():
            base = ord('A') if char.isupper() else ord('a')
            result += chr((ord(char) - base - shift) % 26 + base)
        else:
            result += char
    return result

for shift in range(26):
    candidate = caesar_decrypt(ciphertext, shift)
    if candidate.lower().startswith("picoctf"):
        print(shift, candidate)
        break
```

Filtering for the known `picoCTF{` flag prefix as the "is this the right
shift" check turns a manual eyeball-scan of 26 outputs into an instant,
automated answer — a small technique that generalizes to any challenge with
a predictable output format.

## Why this one's worth documenting

The interesting part isn't the cipher (Caesar ciphers have no real security
margin) — it's the general pattern: **when the keyspace is small enough,
brute force beats cryptanalysis**, and having a known-plaintext anchor (the
flag format) turns brute force into a one-shot script instead of manual
inspection.

## Flag

`[REDACTED]` — per picoCTF's guidelines against posting flags verbatim.
