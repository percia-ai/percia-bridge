# Releasing (maintainers)

Releases are made by pushing a version tag. Nothing is published by merging to `main`.

**Releases of the public repository go through GitHub Actions** (`release.yml`). Do not build and push release images or create the release from a personal machine; no personal token is needed.

**Order matters.** Home Assistant reads the add-on version from `homeassistant/config.yaml` on `main` and then pulls the image with that tag. The images must therefore exist **before** the new version reaches `main`: tag the release pull request's head commit first, and merge afterwards.

1. On a branch, bump the version in `pyproject.toml`, `src/percia_bridge/__init__.py`, `homeassistant/config.yaml` and the `BRIDGE_VERSION` default in `homeassistant/Dockerfile`. Add a `## X.Y.Z` section to `CHANGELOG.md` (its text becomes the GitHub release notes) and update `homeassistant/CHANGELOG.md`.
2. Run the suite: `pytest` (unit tests + the simulated-camera end to end, which needs ffmpeg with the `whip` muxer and `mediamtx`).
3. Open a pull request and wait for CI to be green. **Do not merge yet.** The branch must be up to date with `main`.
4. Tag the pull request's head commit: `git tag vX.Y.Z <commit> && git push origin vX.Y.Z`.
5. `.github/workflows/release.yml` then checks that the tag, `pyproject.toml`, `homeassistant/config.yaml` and `CHANGELOG.md` agree, builds and pushes
   - `ghcr.io/velvee-ai/percia-bridge:X.Y.Z`, `:X.Y`, `:latest` (linux/amd64 + linux/arm64),
   - `ghcr.io/velvee-ai/percia-bridge-addon:X.Y.Z`, `:latest` (the Home Assistant add-on),
   and creates the GitHub release.
6. Verify from a machine that is not logged in to GitHub: `docker pull ghcr.io/velvee-ai/percia-bridge:X.Y.Z && docker run --rm ghcr.io/velvee-ai/percia-bridge:X.Y.Z version`, and pull `percia-bridge-addon:X.Y.Z`. Both packages must be **public** in GitHub (Packages -> package settings).
7. Only now merge, keeping the tagged commit in `main`: with CI green and the branch up to date, fast-forward `main` to it (`git push origin <commit>:main`), which closes the pull request as merged. Do not squash or rebase. A merge commit also works, but check that its author address is not a personal one.
8. If the Home Assistant add-on lives in a separate repository (`percia-ha-addon`), copy `homeassistant/*` there and commit with the same version.
9. Optional PyPI: `python -m build && twine upload dist/*` (no workflow; needs a PyPI token).

If the release workflow fails, fix it on the branch, wait for CI, delete the tag (`git push origin :vX.Y.Z`) and tag the new head commit. Never move a tag whose release has been published; release a new version instead.

## Bumping ffmpeg
The Dockerfile pins a static BtbN build by release tag and SHA-256 per architecture (instructions at the top of the Dockerfile). Use a month-end autobuild; daily ones are pruned after about two weeks. Update `THIRD_PARTY_NOTICES.md` if the license changes.

## Local builds
```bash
docker buildx build --platform linux/amd64 --load -t percia-bridge:dev .
docker buildx build --platform linux/arm64 --load -t percia-bridge:dev-arm64 .
```
