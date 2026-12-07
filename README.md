# dummy AUR package automation target

[![Update](https://github.com/its-me/aur-workflow/actions/workflows/update-release.yaml/badge.svg)](https://github.com/its-me/aur-workflow/actions/workflows/update-release.yaml)
[![Publish](https://github.com/its-me/aur-workflow/actions/workflows/publish-release.yaml/badge.svg)](https://github.com/its-me/aur-workflow/actions/workflows/publish-release.yaml)

Test target for the [AUR package automation workflow](https://github.com/its-me/aur-workflow): this repository stands in for an AUR package repository, so the full automation (update, CI and publish) runs end to end without touching the real AUR.

> Dummy package used to exercise the aur-workflow CI/publish pipeline (tracks tagged releases)

## Package details

| | |
|---|---|
| Package name | `package` |
| Source PKGBUILD | [`aur-workflow/release/`](https://github.com/its-me/aur-workflow/tree/main/release) |
| Upstream | https://github.com/its-me/dummy.releases |
| Package type | built from the upstream release tarball (`v${pkgver}`) |
| Version tracking | latest upstream GitHub release, checked daily |

This package is for testing only and is not published to the AUR.

## Automation

The files here are pushed by [`update-release.yaml`](https://github.com/its-me/aur-workflow/blob/main/.github/workflows/update-release.yaml) in `aur-workflow` (daily at 00:30 UTC, or run manually):

1. **Update**: [AUR package update](https://github.com/its-me/action.aur.update) checks `dummy.releases` for a new release and commits the bumped `release/PKGBUILD` to `aur-workflow`.
2. **CI**: [AUR package CI](https://github.com/its-me/action.aur.ci) lints and builds the bumped package.
3. **Publish**: [AUR package publish](https://github.com/its-me/action.aur.publish) regenerates `.SRCINFO` and pushes `release/` here instead of to the AUR, using the `destination` input, the `DUMMY_PACKAGE_SSH_KEY` deploy key, and `strict-host-checking: false` (the host is GitHub, not the AUR).

To publish without a new upstream release, run [`publish-release.yaml`](https://github.com/its-me/aur-workflow/actions/workflows/publish-release.yaml) manually.

## Maintenance

- Don't edit `PKGBUILD`, `.SRCINFO` or `.gitignore` here: the next publish overwrites them. Change [`aur-workflow/release/`](https://github.com/its-me/aur-workflow/tree/main/release) instead.
- `README.md`, `LICENSE` and `.github/` are never touched by the publish step, so they're maintained here.

## Build

```
makepkg -si
```

## License

The packaging files in this repository are licensed under [MIT](LICENSE).

dummy.releases itself is licensed under MIT — see [upstream](https://github.com/its-me/dummy.releases/blob/main/LICENSE).
