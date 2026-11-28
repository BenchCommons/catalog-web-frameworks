# Tasks — 004 Pin the existing Dockerfile base images

- [x] 1. Resolve index digests and matching tags for the 18 distinct images (plan §1).
- [x] 2. Replace the 38 unpinned `FROM` references (plan §2).
- [x] 3. Make the linter ignore a leading BOM, with a test (plan §3).
- [x] 4. `lint-docker --all` exits 0; `check` and unit tests pass.
- [x] 5. Stage A on affected variants with `database: none`, host arm64 (Docker 29.9.3). Pass: `C++/oatpp` (4), `D/archttp`, `Dart/{dart3,relic,shelf}:aot`, `Julia/oxygen`, `Rust/chopin`. `Fortran/fortran.io` is `skipped-broken`. `D/serverino` failed on arm64 and on `--platform linux/amd64` with `ld: cannot find -lz` in `dub build`, with the unpinned and the pinned base alike. Issue #10 and PR #16 fixed it with `zlib-static` and the same pinned base line, so this PR no longer changes that file (37 `FROM` lines in 36 Dockerfiles). A first run failed on a full host disk; those variants passed on rerun.
- [ ] 6. Follow-up PR for variants that cannot be verified without a database (#6) and for any variant whose Stage A result differs from the unpinned base.
  - Not run, database needed (#6): `C++/userver`, `D/photon-http`, `Go/fiber` (4), `Haskell/{ihp,postgrest}`, `R/plumber`, `Rust/ohkami` (4), and the mongodb variants `Rust/{axum,ignitia,rama}` (no Stage A types).
  - Declared `broken`, not run: `Haskell/wizzardo-inline`, `JavaScript/just`, `Julia/Jewelia`, `Nim/nim-stdlib`.
  - No catalog variant references them: `C++/ffead-cpp/ffead-cpp-rust-thruster`, `Haskell/postgrest/postgresql`, `Kotlin/http4k` (3 graalvm).
