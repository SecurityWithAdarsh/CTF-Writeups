# Insp3ct0r — picoCTF

**Category:** Web Exploitation
**Difficulty:** Easy

## Overview

A web challenge built specifically to teach browser developer tools: the
flag (or pieces of it) is hidden across the page's HTML comments, an
external CSS file, and an external JS file — nowhere the rendered page
actually displays it.

## Approach

**View source** (`Ctrl+U` / right-click → View Page Source) first, since
it's the fastest way to catch anything left in HTML comments:

```html
<!-- todo: remove this before deploy -->
```

Comments left in shipped HTML are a genuinely common real-world finding —
developer notes, disabled debug flags, even commented-out credentials show
up in production markup more often than teams expect.

**Browser DevTools → Network/Sources tab** next, to pull the linked CSS and
JS files directly rather than guessing at filenames:

```
$ curl http://<target>/style.css
$ curl http://<target>/main.js
```

Grepping those for anything flag-shaped (or just reading them, since these
challenge files are intentionally short) surfaces the remaining pieces.

## Why this one's worth documenting

This maps directly onto real client-side recon: **anything shipped to the
browser is fully attacker-visible**, full stop — comments, unminified JS
logic, API keys pasted into frontend code, disabled feature flags. "The
user can't see it in the rendered page" is not the same as "the user can't
see it."

## Flag

`[REDACTED]` — per picoCTF's guidelines against posting flags verbatim.
