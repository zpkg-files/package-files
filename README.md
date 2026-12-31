# Package files

Copies of the package files published on [zpkg.net](https://zpkg.net). `zed` downloads from here only when the registry is down, and only accepts a file whose SHA-256 matches the project's lockfile.

A file is in the release `files-<first 3 hex characters of its SHA-256>`, or in `file-<SHA-256>` when that release is full.

A workflow here copies new files every hour. Please don't edit the releases by hand. To report a package, open an issue in [zed-pkg/zed-infra](https://github.com/zed-pkg/zed-infra/issues).
