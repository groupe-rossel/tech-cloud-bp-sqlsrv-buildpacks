# TECH.md — Dynamic SQLSRV artifacts

## Context

Product behavior: [`PRODUCT.md`](PRODUCT.md).

Current build pins artifact revisions in [`bin/build`](https://github.com/groupe-rossel/tech-cloud-bp-sqlsrv-buildpacks/blob/06713096dd14bbd5efd12c2b18eacd04afcd0799/bin/build):

- [`bin/build` L39](https://github.com/groupe-rossel/tech-cloud-bp-sqlsrv-buildpacks/blob/06713096dd14bbd5efd12c2b18eacd04afcd0799/bin/build#L39) — `msphpsql` `v5.13.2`
- [`bin/build` L49–L50](https://github.com/groupe-rossel/tech-cloud-bp-sqlsrv-buildpacks/blob/06713096dd14bbd5efd12c2b18eacd04afcd0799/bin/build#L49-L50) — unixODBC `2.3.9-5*` from a generic Ubuntu pool
- [`bin/build` L51–L52](https://github.com/groupe-rossel/tech-cloud-bp-sqlsrv-buildpacks/blob/06713096dd14bbd5efd12c2b18eacd04afcd0799/bin/build#L51-L52) — `msodbcsql18_18.6.2.1-1` for `${UBUNTU_RELEASE}` → 404 on Ubuntu 26.04 (only `18.7.1.1-1` published)

Platform invariants (agreed): Ubuntu + amd64 only; versions vary by builder stack / PHP runtime.

Extraction without root (`ar` + `tar`) and CNB env wiring (`LD_LIBRARY_PATH`, `ODBCSYSINI`, `ODBCINSTINI`) stay as today.

## Proposed changes

### 1. Platform gate

At the start of the SQLSRV install path in `bin/build`:

- Require `ID=ubuntu` from `/etc/os-release`.
- Require `amd64` / `x86_64` from `uname -m` (normalize to `amd64` for package filenames).
- On failure: exit with an explicit unsupported-platform message (PRODUCT §2).

Read `VERSION_ID` and `VERSION_CODENAME` once; reuse for all resolvers.

### 2. Resolution helpers (bash functions in `bin/build`)

Keep helpers in `bin/build` (single-file buildpack; no new packaging language). Shared curl flags: `-fsSL --retry 3 --retry-connrefused --connect-timeout 10`.

**`resolve_msodbcsql18_deb_url`** (PRODUCT §3, §7)

- `GET https://packages.microsoft.com/ubuntu/${VERSION_ID}/prod/pool/main/m/msodbcsql18/`
- Extract `msodbcsql18_*_amd64.deb` names; `sort -V`; take the last.
- Build full URL under that pool. Fail if index missing or no amd64 candidate.

**`resolve_ubuntu_deb_url <package>`** for `libodbc2` / `libodbcinst2` (PRODUCT §4, §7)

- Do **not** use `packages.ubuntu.com` (HTTPS often times out or is blocked in CNB/Northflank build networks).
- Download `Packages.gz` over HTTP from `archive.ubuntu.com` for `${codename}-updates`, `${codename}-security`, then `${codename}`; parse `Filename:` for the package; pick the highest version path.
- Probe mirrors with a short HEAD (`archive` → `security` → `mirrors.edge.kernel.org`) and return the first available URL.
- Fail with package name + codename if unresolved.
- Curl defaults: `--connect-timeout 30 --max-time 120 --retry 5`; log each fetch URL to stderr.

**`resolve_msphpsql_linux_tarball`** (PRODUCT §5, §7)

- `GET https://api.github.com/repos/microsoft/msphpsql/releases` (newest first).
- Collect `browser_download_url` values matching `Linux_*RTW.tar.gz` via `grep -oE` (no `jq` dependency on the builder).
- For each URL (newest → older): download to a temp dir, extract, test for `Linux/PDO_SQLSRV_${PHP_EXT_SUFFIX}.so` and `Linux/SQLSRV_${PHP_EXT_SUFFIX}.so`.
- Use the first release that provides both; clean up failed attempts.
- Fail naming PHP version if none match.

Log resolved URLs/versions at info level so build logs show which revisions were chosen (PRODUCT §9).

### 3. Wire into existing install flow

Replace hard-coded URLs in sections 3–4 of `bin/build` with resolver outputs. Keep:

- Copy of `.so` into `php-config --extension-dir`
- Deb extract + copy of `libodbc*.so*`, `libmsodbcsql`, `msodbcsqlr18.rll`
- `odbcinst.ini` generation and layer `env.build` / `env.launch`
- `php.ini` extension lines and `php -m | grep sqlsrv` smoke check

Post-extraction missing-file errors remain (PRODUCT §8).

`extract_deb_data` accepts `data.tar.zst|xz|gz` and falls back to `zstd -dc | tar` when `tar --zstd` is unavailable.

### 4. Version bump and docs

- Bump [`buildpack.toml`](../../buildpack.toml) `version` (e.g. `1.0.2` → `1.1.0`) because runtime contents / resolution behavior change.
- Update [`README.md`](../../README.md): Heroku-24 and Heroku-26 support; dynamic version resolution; drop claims of a single fixed `msphpsql` / ODBC revision.

## Testing and validation

| PRODUCT invariant | Verification |
|---|---|
| §1 build + `php -m` on builder 24 and 26 | Smoke CNB build (or equivalent `pack build` / platform build) with `heroku/php` then this buildpack on `heroku/builder:24` and `heroku/builder:26`; assert both extensions listed |
| §2 unsupported platform | Unit-style: run platform gate logic mentally / via a dry call with fake `os-release` if scripted; at minimum code review of the gate |
| §3 / §4 / §5 resolution | Build logs show non-hardcoded URLs; on 26.04 expect `msodbcsql18_18.7.*` (or newer); on 24.04 expect a pool-listed amd64 deb |
| §6 runtime env contract | Inspect layer env files after build; unchanged keys/semantics |
| §7 clear errors | Force bad `VERSION_ID` or empty index in a controlled run if practical; otherwise assert error strings exist in `bin/build` |
| §11 docs | README review |

Local verification without full app: exercise resolvers with curl against live indexes (24.04 + 26.04 Microsoft pools; Ubuntu `noble`/`resolute` package pages; GitHub releases API). Confirmed via harness inside `heroku/heroku:24-build` and `heroku/heroku:26-build`: resolve + extract msodbcsql18/unixODBC for both releases, and download `msphpsql` Linux RTW with PHP 8.5 NTS `.so` files.

## Parallelization

Not proposed: single-file bash change, tightly coupled download/extract sequence; parallel agents would collide on `bin/build` with little wall-clock gain.

## Risks and mitigations

| Risk | Mitigation |
|---|---|
| HTML/API listing format changes | Narrow regexes; fail loudly; prefer version-sorted filenames over brittle HTML structure |
| GitHub API rate limits on anonymous CI | Small release page; retries already on curl; accept rare flake |
| unixODBC ABI drift across Ubuntu releases | Resolve per-release packages from Ubuntu (not cross-stack pins) |
| Newest `msphpsql` lacks binaries for an older PHP | Walk older releases until PHP NTS `.so` found |
| Latest ODBC too new for PHP drivers | Prefer newest ODBC 18 for the distro (Microsoft support matrix); revisit only if runtime load fails |

## Follow-ups

- Optional env overrides for pinned URLs (out of scope for this change).
- arm64 if Heroku PHP + Microsoft publish matching amd64-parity artifacts later.
