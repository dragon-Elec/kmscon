# kmscon v10.1.3 — Ubuntu 24.04 (Noble) CI & DEB Bundle

## Included Files
- `.github/workflows/meson.yml` — PR/push CI (format checks + Ubuntu 24.04 build/test matrix).
- `.github/workflows/release-deb.yml` — Builds source (`.dsc` + `.orig.tar.xz` + `.debian.tar.xz`) and binary `.deb` for Ubuntu 24.04 (`noble`), smoke-tests install, generates `SHA256SUMS`, attests provenance, and creates a draft release.
- `debian/source/format` — `3.0 (quilt)`.
- `debian/control` — Verified Ubuntu 24.04 build dependencies (`systemd-dev`, `libseat-dev`, `libpango1.0-dev`, `libdrm-dev`, etc.).
- `debian/rules` — Offline Meson build (`--wrap-mode=nodownload`, `-Dlibseat=enabled`, `-Dfont_pango=enabled`, `-Dfont_freetype=disabled`).
- `debian/changelog` — Initial entry for `10.1.3-1~noble1`.

## Before Merging
1. Update `Maintainer:` in `debian/control` and the signature line in `debian/changelog`.
2. Pin all `@v4` / `@v2` GitHub Actions tags to full commit SHAs.
3. For Launchpad PPA later: build the signed source package with `dpkg-buildpackage -S -sa -k<GPG_KEY_ID>` (with `subprojects/libtsm/` bundled inside `kmscon_10.1.3.orig.tar.xz`) and upload via `dput ppa:<you>/<ppa> kmscon_10.1.3-1~noble1_source.changes`.

## Note on Noble Blockers
- `font_freetype` is disabled because Noble ships `fontconfig 2.15.0` (`kmscon` requires `>= 2.16.0`); `font_pango` provides scalable fonts instead.
- `libtsm v4.8.0` is bundled in `subprojects/libtsm` because Noble ships `4.0.2-0.4`.
