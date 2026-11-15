# Security

This page says what protects a release and where the open issues are listed.

## Checking what you download

- Every archive has a `.sha256` file.
- `manifest.json` lists every archive with its SHA-256 digest and size.
- The manifest is not signed. Release v1.0.47 ships no signature.

How to check an archive is on [Installation](Installation).

## Scanning

Every platform Docker image is scanned with Trivy. The results go to GitHub code scanning on the repository.

## Pinned versions

Dependencies are pinned to exact versions. Test models and test clips are downloaded by SHA-256 digest, and a download that does not match fails the test. The update process is described in [UPDATE.md](https://github.com/NoMercy-Entertainment/nomercy-ffmpeg/blob/master/UPDATE.md).

## macOS

macOS binaries are ad-hoc code-signed with `rcodesign`. Apple Silicon needs a valid signature to run.

## Known vulnerabilities without a fix

Some CVEs affect a version we build, and the project that owns the code has no fixed release yet. They are listed in [known-unfixed.md](https://github.com/NoMercy-Entertainment/nomercy-ffmpeg/blob/master/docs/security/known-unfixed.md). The list says which of them are not compiled into the binaries. It is rechecked before every release.

## Reporting a problem

Open an issue on the [repository](https://github.com/NoMercy-Entertainment/nomercy-ffmpeg/issues), or write to support@nomercy.tv.
