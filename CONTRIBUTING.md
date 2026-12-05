# Contributing

Bug reports and pull requests are welcome.

```bash
python3 -m venv .venv && .venv/bin/pip install -e ".[dev]"
.venv/bin/ruff check src tests scripts
.venv/bin/pytest            # unit tests + simulated-camera end to end (needs ffmpeg with WHIP and mediamtx; skipped otherwise)
```

- Keep changes small and covered by a test. The tests use fake servers on `127.0.0.1` only: no account, no keys, no real cameras.
- Never put keys, tokens, camera passwords or real addresses in code, tests, fixtures or issues.
- Commit messages and pull request descriptions are public: describe the change only. No chat or session links, no internal notes, ticket numbers or file paths from your machine, and no personal e-mail addresses (the project contact is support@percia.ai). Consider using your GitHub `noreply` address as the commit author.
- Changes reach `main` through a pull request with green CI. Maintainers release as described in [RELEASING.md](RELEASING.md), through GitHub Actions.
- By contributing you agree your work is released under the MIT license ([LICENSE](LICENSE)).
- Security problems: see [SECURITY.md](SECURITY.md); do not open a public issue.
