# Bullion256 container

[![Image build](https://github.com/arqop/docker-bullion256/actions/workflows/publish.yml/badge.svg)](https://github.com/arqop/docker-bullion256/actions/workflows/publish.yml)

Builds Bullion256 from upstream tag `v1.0.1-linux-wallet` at commit `c39f1fed7422192b6eed7f72a0310e0734477d6e` and publishes `ghcr.io/arqop/bullion256:v25.0.0-arqop1`. The Linux amd64 image runs as UID/GID 10001 with `/home/bullion256` as its home directory. It contains `bullion256d`, `bitcoin-cli`, and `bitcoin-tx`; a small entrypoint applies per-node RPC credentials from Compose secrets before launching the daemon. The codeload source archive and Berkeley DB 6.2.32.NC are SHA-256 verified. The builder uses pinned Debian Trixie packages from a dated snapshot and a digest-pinned base image.

## Configure and run

Create the datadir and config before starting:

```sh
install -d -m 0700 bullion256-data
cp bullion256.conf.example bullion256-data/bitcoin.conf
# Choose a long random rpcpassword and use the same value in the project .env.
chmod 0600 bullion256-data/bitcoin.conf
sudo chown -R 10001:10001 bullion256-data
cp .env.example .env
```

Set unique `BULLION256_RPC_USER` and `BULLION256_RPC_PASSWORD` values in the parent `/mnt/disk6/arqop/.env`. Compose grants those values only to the daemon as read-only secret files; the entrypoint replaces old RPC credential lines in `bitcoin.conf` at startup and keeps that file at mode 0600. The daemon and Explorer share a dedicated RPC backend network (`10.240.14.0/24`); the daemon also remains on its P2P network. The Explorer is a direct RPC client for this canary, so the planned exclusive gateway boundary is not yet enforced. Compose publishes only mainnet P2P TCP 8368; RPC TCP 8332 is not published and is allowed only from loopback and the RPC backend subnet. Keep the entire `bullion256-data` directory, including `miner/wallet.dat`, when replacing the container. Back it up before changing daemon versions or moving data. The image does not create or load a wallet automatically.

The Elias wallet is a SQLite wallet stored in the persistent datadir. Back it up before changing daemon versions or moving data. A current pre-canary wallet backup is stored at `/mnt/disk6/arqop/bullion256-miner-wallet-pre-rpc-canary-20261202.dat`.

## License

Container materials are MIT licensed. The upstream `COPYING` notice is included in the image at `/usr/share/doc/bullion256/upstream-COPYING`.
