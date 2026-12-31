# dockerfile-risk-scan

This project is now part of [recordlint](https://github.com/mertefekurt/recordlint) as `recordlint check dockerfile-risk-scan`. This repository is archived.

Scan Dockerfile snippets for root users, latest tags, and unpinned installs.

It is a small command-line checker with no dependencies. Give it a file of short, plain-language records and it reports the ones that match a known problem.

## Checks

| Rule | Severity | Problem | Suggested fix |
| --- | --- | --- | --- |
| `latest-tag` | high | Base image uses latest tag | Pin base image version or digest |
| `root-user` | medium | Container runs as root | Use a non-root runtime user |
| `unpinned-pip` | low | Pip dependency may be unpinned | Pin runtime dependencies or use a lockfile |

## Install

Requires Python 3.11 or newer.

```bash
git clone https://github.com/mertefekurt/dockerfile-risk-scan.git
cd dockerfile-risk-scan
python -m pip install .
```

## Example

`examples/sample.txt` contains:

```text
FROM python:latest RUN pip install flask USER root
```

```bash
dockerfile-risk-scan examples/sample.txt
```

```text
# dockerfile-risk-scan report

- risk level: **high**
- score: `9`
- records scanned: `1`

## Findings

- **high** `latest-tag` in `line:1`: base image uses latest tag
  - next: Pin base image version or digest.
- **medium** `root-user` in `line:1`: container runs as root
  - next: Use a non-root runtime user.
- **low** `unpinned-pip` in `line:1`: pip dependency may be unpinned
  - next: Pin runtime dependencies or use a lockfile.
```

A record that passes every check looks like this:

```text
FROM python:3.11-slim RUN pip install flask==3.0.0 USER app
```

## Options

- Input can be plain text (one record per line), CSV, JSON, or JSONL. The format is taken from the file extension; override it with `--format`.
- `--json` prints JSON instead of Markdown, and `--out FILE` writes the report to a file.
- `--fail-on low|medium|high` sets the lowest severity that fails the run (default: `high`).

Exit codes: `0` nothing at or above the threshold, `1` unreadable input, `2` findings at or above the threshold.

## Limitations

The rules are regular expressions over text ([rules.py](src/dockerfile_risk_scan/rules.py)). They recognise specific wording and do not parse real configuration or source files, so a clean report only means that none of these phrases appeared.

## Development

```bash
python -m pip install -e ".[dev]"
pytest
ruff check .
```

## License

[MIT](LICENSE)
