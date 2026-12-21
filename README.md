# ForeverBnetServer

The login server of [ForeverCoreProject/ForeverCore](https://github.com/ForeverCoreProject/ForeverCore): `bnetserver`,
which signs players in (the REST login and the Battle.net RPC services) and hands them the realm list.

## How it fits together

This repository is the `src/server/bnetserver` folder of a ForeverCore checkout. It builds with the rest of the servers
and links the core's shared libraries:

```sh
git clone https://github.com/ForeverCoreProject/ForeverCore.git
git clone https://github.com/ForeverCoreProject/ForeverBnetServer.git ForeverCore/src/server/bnetserver
cmake -S ForeverCore -B build -DSERVERS=1
cmake --build build --target bnetserver
```

The auth database it reads is set up by the core (`sql/base/auth_database.sql` and its updates). Configure it with
`bnetserver.conf.dist`, copied next to the binary as `bnetserver.conf`. The bundled `bnetserver.cert.pem` and
`bnetserver.key.pem` are TrinityCore's public development pair; a public realm uses its own.

## License and credits

GPL-2.0 ([COPYING](COPYING)). The login server is TrinityCore's, with the WoW Forever changes by Karrz (Karrz1) and
contributors. This repository was split out of [Karrz1/ForeverCore](https://github.com/Karrz1/ForeverCore) at 0.1.44 with
its history.
