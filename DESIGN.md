# How toboz is built

Covers claim audit for JSON Web Tokens. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- Alg none must be rejected, or anyone can forge a token, so this case is handled explicitly.
