# AGENTS.md — ForeverBnetServer

The login server (`bnetserver`) of TrinityForeverCore, as its own repository: it is checked out at `src/server/bnetserver`
in a `TrinityForeverCore/ForeverCore` tree and built there with `SERVERS=1`. The cross-tree agreements in
`~/Developer/github.com/blairham/AGENTS.md` apply; this file adds what is specific to this repository.

## Layout rules

- **The repository root is the `src/server/bnetserver` folder.** Paths, the `CMakeLists.txt` and the includes assume it
  sits there. It links the core's `shared` library (which brings `common`, `database` and `proto`) and
  `trinity-core-interface`; it does not build on its own.
- **Only the login server lives here.** The auth database's schema and updates (`sql/base/auth_database.sql`,
  `sql/updates/auth/`, `sql/custom/auth/`), the libraries it links and worldserver's side of the Battle.net protocol stay
  in the core. A change that needs both sides is two pull requests, core first.
- `bnetserver.cert.pem` and `bnetserver.key.pem` are TrinityCore's public development certificate, copied next to the
  binary by the build. A realm uses its own (`CertificatesFile` / `PrivateKeyFile` in `bnetserver.conf`); never commit a
  real one.
- The history up to ForeverCore 0.1.44 was split out of `Karrz1/ForeverCore` (`forever` at
  `a7675fb9b7c9a8e81bc8bae207fa5f3594aa244b`), TrinityCore's history included, with `git filter-repo
  --subdirectory-filter src/server/bnetserver`.

## CI

`.github/workflows/ci.yml` checks out `ForeverCore` at `main` (or `core_ref` on a manual run), puts this repository at
`src/server/bnetserver`, builds the `bnetserver` target with warnings as errors and runs `bnetserver --version`.
`no-blizzard-ip.yml` is the organization's required check. Push and read CI rather than building locally.
