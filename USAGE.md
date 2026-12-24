# toboz guide

I wrote toboz after the third time claim audit in JSON Web Tokens broke a release; it is one Python file.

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
