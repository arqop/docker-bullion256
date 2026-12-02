# Bullion256 container

Builds Bullion256 from upstream tag `v1.0.1-linux-wallet` at commit `c39f1fed7422192b6eed7f72a0310e0734477d6e` and publishes `ghcr.io/arqop/bullion256:v25.0.0`. The Linux amd64 image runs as UID/GID 10001 with `/home/bullion256` as its home directory. It contains `bullion256d`, `bitcoin-cli`, and `bitcoin-tx`; the daemon is the direct container entrypoint. The codeload source archive and Berkeley DB 6.2.32.NC are SHA-256 verified. The builder uses pinned Debian Trixie packages from a dated snapshot and a digest-pinned base image.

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

Set `BULLION256_RPC_USER` and `BULLION256_RPC_PASSWORD` in `.env` to match `bitcoin.conf`, then run `docker compose up -d`. The Compose file preserves the RPC explorer companion. It publishes only mainnet P2P TCP 8368; RPC TCP 8332 is not published and is restricted to the private coin network. Keep the entire `bullion256-data` directory, including `miner/wallet.dat`, when replacing the container. Back it up before changing daemon versions or moving data. The image does not create or load a wallet automatically.

The current Elias datadir's SQLite wallet was present and held 2,650.00063010 BULL across 53 transactions at migration planning time. Its wallet file is within the persistent datadir and must be retained during any cutover.

## License

Container materials are MIT licensed. The upstream `COPYING` notice is included in the image at `/usr/share/doc/bullion256/upstream-COPYING`.
