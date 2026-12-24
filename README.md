# toboz

I wrote toboz after the third time claim audit in JSON Web Tokens broke a release; it is one Python file.

toboz - claim audit for JSON Web Tokens, in Python

## More docs

- [Usage](./USAGE.md)
- [Design](./DESIGN.md)

## Motivation

It is easy to assume this is solved. It is not: exp, nbf and iat are seconds since the epoch, not milliseconds, while the payload is only encoded, not encrypted, unless it is a JWE.

## Getting it

```sh
pip install git+https://github.com/tahuq/toboz
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m toboz sample.jwt
```

From code:

```python
from main import run

code = run(["--write", "sample.jwt"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--limit N` | inspect at most N tokens |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |

## What it catches

- HS256 and RS256 confusion lets a public key be used as an HMAC secret.
- Base64url drops padding, so standard base64 decoders may fail.
- Clock skew between issuer and verifier needs a small leeway.

## Questions

**Will it modify my JSON Web Tokens?**
No. `--write` creates a separate file and leaves the original alone.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on JSON Web Tokens

Exp, nbf and iat are seconds since the epoch, not milliseconds. The payload is only encoded, not encrypted, unless it is a JWE. HS256 and RS256 confusion lets a public key be used as an HMAC secret. Base64url drops padding, so standard base64 decoders may fail. Clock skew between issuer and verifier needs a small leeway. Alg none must be rejected, or anyone can forge a token.

## Sample output

```
toboz [repair] token #1: exp, nbf and iat are seconds since the epoch, not millisecon
toboz [note] token #2: the payload is only encoded, not encrypted, unless it is a J
toboz [note] token #3: HS256 and RS256 confusion lets a public key be used as an HM
toboz [repair] token #4: base64url drops padding, so standard base64 decoders may fai
toboz [pass] token #5: clock skew between issuer and verifier needs a small leeway
toboz [note] token #6: alg none must be rejected, or anyone can forge a token
toboz [repair] token #7: exp, nbf and iat are seconds since the epoch, not millisecon
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Strict by default, with flags to loosen. Ambiguity is reported, never guessed.

## History

- main: work in progress.
