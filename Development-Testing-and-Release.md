# Development, Testing, and Release

**Build the workspace, run the checks, keep the branch clean, and package a release.**

[Home](Home) · [Workspace Layout](Workspace-Layout-and-Build) · [Getting Started](Getting-Started)

---

## Development setup

1. Install Rust stable and Cargo.
2. Clone the repository.
3. Build the workspace.
4. Run the CLI locally.

```sh
git clone https://github.com/CaptainPhantasy/chimera.git
cd chimera
cargo build --workspace
cargo run -p chimera-cli -- --help
```

The current build targets macOS and uses Rust 1.98.

---

## Checks

| Check | Command | Notes |
| --- | --- | --- |
| Unit and integration tests | `cargo test --workspace` | Primary test command |
| Format | `cargo fmt` | Rust `rustfmt` defaults |
| Lint | `cargo clippy --workspace` | Extra diagnostics |
| Build | `cargo build --workspace` | Whole workspace |
| Beta checks | `scripts/check-beta.py` | Project check script |
| Packaging | `scripts/package-release.py` | Local release packaging |

Coverage artifacts are produced under `target/llvm-cov` in CI.

> **A green build is not proof the product works end to end.** Tests cover components. For a real check, build the CLI, run `chimera doctor`, send a short request, and exercise the workflow you changed.

---

## Making a change

1. Create a feature branch from `main`.
2. Implement the change with tests.
3. Run `cargo test --workspace` and fix failures.
4. Run `cargo fmt` and `cargo clippy --workspace`.
5. Open a concise pull request describing the motivation and the test plan.

Maintain a single active `main` branch. Use pull requests for all changes.

<div align="center">

![Change flow: feature branch, implementation and tests, workspace tests, formatting and lint, pull request, review and merge](https://raw.githubusercontent.com/wiki/CaptainPhantasy/chimera/diagrams/figures/change-steps.svg)

*The contribution path from feature branch to merge.*

</div>

---

## Documentation map

| Document | Path | Purpose |
| --- | --- | --- |
| README | `README.md` | Product overview and entry points |
| Quick start | `docs/QUICKSTART.md` | First run |
| User manual | `docs/USER_MANUAL.md` | Settings, approvals, recovery, optional connections |
| Commands sheet | `docs/COMMANDS.md` | Terminal and chat commands |
| Architecture | `ARCHITECTURE.md` | Harness phases and data flows |
| Security policy | `SECURITY.md` | Reporting sensitive issues |
| Contributing | `CONTRIBUTING.md` | Development workflow |
| Release verification | `docs/RELEASE_VERIFICATION.md` | Release checks |

Screenshots in `docs/images/` come with a capture record (`docs/images/capture-record.json`) identifying the executable and checksums. They show real app surfaces, not generated interfaces.

---

## Packaging a release

A release package contains `release.json`, `SHA256SUMS`, and `install.py`.

```sh
# In the repository, produce the package with the project script
python3 scripts/package-release.py

# In the unpacked package, install or update
python3 install.py install --package . --prefix "$HOME/.local"
python3 install.py status --prefix "$HOME/.local"
python3 install.py update --package . --prefix "$HOME/.local"
```

| Installer action | Effect |
| --- | --- |
| `install` | Verifies the package and installs managed files |
| `update` | Replaces an existing managed installation in place |
| `status` | Reports the managed installation |
| `uninstall` | Moves managed program files to quarantine; preserves project data and settings |

Put `$HOME/.local/bin` on your shell's command search path if needed. See the package's `PACKAGE.md` for its machine type and details.

> **These checks have limits.** Project scripts do not certify every outside service. Browser, Android, MCP, and webhook behavior depends on software and credentials outside the repository.

---

## Reporting bugs

Open an issue with:

- reproduction steps,
- platform and Rust version,
- the exact command and visible error,
- a reviewed `chimera session export SESSION_ID` when useful.

Keep keys and raw private conversations out of bug reports. For sensitive issues, follow `SECURITY.md`.

---

**Next:** [Glossary](Glossary) for the terms used across these pages.
