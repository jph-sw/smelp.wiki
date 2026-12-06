`smelp` lists, creates and opens work items from a terminal, and `smelp start ABC-12` creates or switches to the item's git branch and moves it to In Progress. Each release has a single-file binary for Linux, macOS and Windows on [its GitHub release](https://github.com/jph-sw/smelp/releases/latest), named `smelp-<os>-<arch>`, with checksums in `SHA256SUMS`. On Linux (use `smelp-linux-arm64` on ARM):

```sh
curl -fLO https://github.com/jph-sw/smelp/releases/latest/download/smelp-linux-x64
curl -fLO https://github.com/jph-sw/smelp/releases/latest/download/SHA256SUMS
sha256sum --check --ignore-missing SHA256SUMS
install -m 755 smelp-linux-x64 ~/.local/bin/smelp
smelp --version
```

On macOS, take `smelp-darwin-arm64` (Apple silicon) or `smelp-darwin-x64`, and check it with `shasum -a 256 --check --ignore-missing SHA256SUMS`. macOS blocks downloaded binaries that aren't notarized, so run `xattr -d com.apple.quarantine smelp-darwin-arm64` once. On Windows, download `smelp-windows-x64.exe`.

Then sign in with `smelp login --url https://smelp.example.com` and an API token from your account page, and run `smelp help` for the rest.
