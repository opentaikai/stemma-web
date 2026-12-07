---
title: Contact
toc: true
sidebar:
  exclude: true
---

Stemma Flow is an open-source project developed under the **opentaikai** organization on GitHub and licensed under the **Apache License 2.0**.

## Project Channels

{{< cards cols="2" >}}
  {{< card link="https://github.com/opentaikai/stemma-flow/issues" title="Issue Tracker" icon="exclamation-circle" subtitle="Report bugs, track known issues, or propose new features on GitHub." >}}
  {{< card link="https://github.com/opentaikai/stemma-flow" title="GitHub Repository" icon="github" subtitle="Browse the source code, release binaries, changelog, and reference manual." >}}
  {{< card link="https://github.com/opentaikai/stemma-flow/blob/main/docs/CONTRIBUTING.md" title="Contributing Guide" icon="book-open" subtitle="Development setup, quality gates, branch conventions, and pull request workflow." >}}
  {{< card link="https://github.com/opentaikai" title="opentaikai on GitHub" icon="users" subtitle="View the project organization and repositories." >}}
{{< /cards >}}

## Reporting Bugs & Requesting Features

Please use the GitHub issue templates so reports include the details needed to reproduce or evaluate them:

- [Report a Bug](https://github.com/opentaikai/stemma-flow/issues/new?template=bug-report.yml)
- [Request a Feature](https://github.com/opentaikai/stemma-flow/issues/new?template=feature_request.yml)

{{< callout type="warning" >}}
**Protect private family data:** Never attach real family SQLite databases, unredacted living-person details, or private GEDCOM files to public issues, pull requests, or screenshots.
{{< /callout >}}

## Contributing

Pull requests are welcome. Before opening a PR, please review [docs/CONTRIBUTING.md](https://github.com/opentaikai/stemma-flow/blob/main/docs/CONTRIBUTING.md) and run the project checks locally:

```bash
cargo fmt --check
cargo clippy --all-targets -- -D warnings
cargo test
python3 scripts/i18n_audit.py --strict
```

## License

Stemma Flow is distributed under the [Apache License 2.0](https://github.com/opentaikai/stemma-flow/blob/main/LICENSE).
