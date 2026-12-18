# libbitcoin apt repository

Debian packages of Bitcoin Server (`bs`), Bitcoin Explorer (`bx`) and the
release selector (`selector`) for amd64 and arm64, built from the signed release
builds of [libbitcoin-server](https://github.com/libbitcoin/libbitcoin-server),
[libbitcoin-explorer](https://github.com/libbitcoin/libbitcoin-explorer) and
[libbitcoin-system](https://github.com/libbitcoin/libbitcoin-system).
The repository is signed with the libbitcoin release key.

## Add the repository

```sh
sudo install -d -m 0755 /etc/apt/keyrings
sudo curl -fsSL https://libbitcoin.org/apt/libbitcoin.asc -o /etc/apt/keyrings/libbitcoin.asc
echo "deb [signed-by=/etc/apt/keyrings/libbitcoin.asc] https://libbitcoin.org/apt stable main" | sudo tee /etc/apt/sources.list.d/libbitcoin.list
sudo apt update
```

## Install

| Package | Installs | Command |
| ------- | -------- | ------- |
| `libbitcoin-server` | Bitcoin Server (`bs`) | `sudo apt install libbitcoin-server` |
| `libbitcoin-explorer` | Bitcoin Explorer (`bx`) | `sudo apt install libbitcoin-explorer` |
| `libbitcoin-system` | Release selector (`selector`) | `sudo apt install libbitcoin-system` |

The `libbitcoin-server` package installs the variants of `bs` and links the best
one the processor supports into `/usr/bin`. `apt upgrade` installs new releases.

The repository holds the current release of each package. Earlier packages
are attached to their releases. The Publish workflow of this repository
generates its contents on the `gh-pages` branch from the latest packaged release
of each project, and the Distribute Release workflow of each project dispatches
it.
