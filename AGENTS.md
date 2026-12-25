# AGENTS.md — ForeverBnetServer

The login server (`bnetserver`) of ForeverCoreProject, as its own repository: it is checked out at `src/server/bnetserver`
in a `ForeverCoreProject/ForeverCore` tree and built there with `SERVERS=1`. The cross-tree agreements in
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

## Release

- **Releasing is release-please's.** Every push to `main` updates one standing pull request, `chore(main): release
  X.Y.Z`, with the bump and the CHANGELOG.md section worked out from the Conventional Commit subjects since the last
  release. **Merging it is the release, and only the maintainer merges it**: release-please tags `vX.Y.Z` and creates
  the GitHub release with those notes, and `image.yml` builds and pushes `ghcr.io/forevercoreproject/forever-bnetserver:vX.Y.Z`
  (arm64, public). **The login server has its own versions**: a site pins `forever-bnetserver` by this repository's
  release, apart from the world servers' ForeverCore releases. Its login server is shared by every realm group (live
  and PTR alike), so a release here reaches live directly: there is no release candidate.
- **The image is built in a ForeverCore tree**: `core.env`'s `FOREVERCORE_REF` names the core commit, this repository
  goes at its `src/server/bnetserver`, and the core's `docker/Dockerfile` builds `--target bnetserver`. The image carries
  that core's shared libraries and auth database updates: to ship a core change to the login server, move the pin
  (a `fix`/`feat` PR) and release. Pin a ForeverCore release's tagged commit. To build a release's image again, run
  `image.yml` by hand with its tag. The first release is `v0.0.0` (`initial-version`), and the history
  before release-please was set up (`bootstrap-sha`) is not in any changelog.
- **PR titles are Conventional Commits** (`pr-title.yml` checks them): `feat(scope): …` is a minor bump while below
  1.0, `fix: …` a patch, `feat!: …` breaking; `docs`/`ci`/`build`/`refactor`/`test`/`chore`/`style` are left out of the
  changelog. The squash commit takes the PR title. A commit that reached `main` with another subject can be named for
  release-please by a `BEGIN_COMMIT_OVERRIDE` … `END_COMMIT_OVERRIDE` block in its merged PR's body (messages
  separated by a blank line; never write the opening marker anywhere else in a body).
- Release-please runs as the organization's release GitHub App: `RELEASE_APP_CLIENT_ID` (variable) and
  `RELEASE_APP_PRIVATE_KEY` (secret), both organization-wide, so its pull request triggers the checks.
