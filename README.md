# IssueTriage-AI — Good-First-Issue & Contributor Onboarding Bot

[![CI](https://github.com/Reda-Yh/issuetriage-ai/actions/workflows/ci.yml/badge.svg)](https://github.com/Reda-Yh/issuetriage-ai/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Python 3.12+](https://img.shields.io/badge/python-3.12+-blue.svg)](https://www.python.org/downloads/)

> GitHub Action that reproduces/labels issues and links relevant files for first-time contributors.

## Live Terminal Demo

```bash
$ issuetriage-ai scan .
{
  "target": ".",
  "risk_score": 0,
  "security_grade": "A",
  "findings": []
}
```

## Problem Solved

Maintainers drown in vague bug reports while new contributors struggle to find entry points.

## Key Features

- **Zero-config CLI entrypoint with rich terminal output**
- **Auto-generates a 'Contributor Map' inside every new issue.**
- **JSON & Markdown report export for CI/CD integration**
- **WOW Feature:** Auto-generates a 'Contributor Map' inside every new issue.
- **Zero Dependencies:** Pure Python 3.12+ standard library, fast CI execution.

## Quick Install

```bash
git clone https://github.com/Reda-Yh/issuetriage-ai.git
cd issuetriage-ai
pip install -e .
issuetriage-ai scan .
```

## Usage Example

```python
from issuetriage_ai.core import analyze_target

report = analyze_target(".")
print(report.to_dict())
```

## Architecture

```mermaid
flowchart LR
  CLI[CLI / Python API] --> Core[Analyzer Engine]
  Core --> Scorer[Metrics & Scoring]
  Scorer --> Report[Markdown / JSON Output]
```

## Comparison with Alternatives

| Capability | issuetriage-ai | Typical Legacy Scripts |
|---|---|---|
| Zero-config CLI (`issuetriage-ai scan`) | Yes | Manual config required |
| Automated CI & Pytest suite | Included | DIY |
| JSON output for CI/CD gates | Built-in | Ad-hoc |

## Roadmap

- v0.1: Core CLI + JSON/Markdown output + unit tests
- v0.2: GitHub Action integration & PR comment bot
- v0.3: Interactive web dashboard & plugin ecosystem

## Contributing

Contributions are welcome! Please open an issue or submit a pull request with passing `pytest` and `ruff` checks.

## License

MIT
