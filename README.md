# Bifrost releases

Downloads for **[Bifrost](https://impirios.com/bifrost/)**, which sends files between your own devices on the same network. Pair once with a 6-digit code, then drag and drop. Encrypted, no accounts, no cloud.

## Install (macOS)

```sh
curl -fsSL https://impirios.com/bifrost/install.sh | sh
```

The installer picks the right build for your Mac (Apple Silicon or Intel), checks it against `checksums.txt`, and installs to `~/.local/bin`. Run it again to update.

Manual install: download `bifrost_darwin_arm64.tar.gz` (Apple Silicon) or `bifrost_darwin_amd64.tar.gz` (Intel) from [Releases](https://github.com/impirios/bifrost-releases/releases/latest), check it with `shasum -a 256 -c checksums.txt --ignore-missing`, and unpack it.

This repository only holds release files. More at [impirios.com/bifrost](https://impirios.com/bifrost/).
