# PRODUCT.md — Dynamic SQLSRV artifacts

## Summary

The SQL Server PHP buildpack must install `sqlsrv` / `pdo_sqlsrv` and Microsoft ODBC Driver 18 on Heroku CNB builders without hardcoding package version numbers. Artifact versions are resolved for the detected Ubuntu release so builds succeed on both `heroku/builder:24` and `heroku/builder:26`, and remain resilient when Microsoft or Ubuntu publish newer package revisions.

## Problem

Today the buildpack pins exact `.deb` / tarball versions (notably `msodbcsql18_18.6.2.1-1`). That pin exists for Ubuntu 24.04 but not for Ubuntu 26.04, so builds on `heroku/builder:26` fail with a curl 404. The same class of failure applies to unixODBC and `msphpsql` pins when stacks or PHP runtimes move.

## Goals / Non-goals

**Goals**

- Successful build and usable SQLSRV extensions on Ubuntu 24.04 and 26.04 amd64 Heroku builders.
- Automatic selection of the newest compatible artifact version for the current Ubuntu `VERSION_ID`.
- Clear, actionable failure messages when no compatible artifact exists.
- Unchanged runtime contract for applications (extensions loaded; ODBC env vars set as today).

**Non-goals**

- Support for non-Ubuntu bases or non-amd64 architectures.
- Root/`apt` installation of packages.
- Changing buildpack detect order or requiring apps to change their buildpack group beyond using this buildpack after `heroku/php`.

## Behavior

1. When an application declares a SQLSRV-related requirement in `composer.json` (same detect/trigger conditions as today) and this buildpack runs after `heroku/php` on `heroku/builder:24` or `heroku/builder:26`, the build completes successfully and both `sqlsrv` and `pdo_sqlsrv` appear in `php -m`.

2. The buildpack always targets Ubuntu amd64 as provided by the Heroku builder. It does not attempt to support other distros or architectures; if the environment is not Ubuntu amd64, it fails with an explicit unsupported-platform message rather than a generic download error.

3. For Microsoft ODBC Driver 18, the buildpack does not embed a fixed package revision. It selects the newest `msodbcsql18_*_amd64.deb` published for the builder’s Ubuntu `VERSION_ID` and installs that driver into the CNB layer.

4. For unixODBC runtime libraries (`libodbc2`, `libodbcinst2`), the buildpack does not embed Ubuntu 24.04-specific package filenames. It resolves amd64 `.deb` packages appropriate to the builder’s Ubuntu release and installs their shared libraries into the PHP extension directory as today.

5. For Microsoft PHP drivers, the buildpack resolves a Linux RTW release of `msphpsql` that provides non-thread-safe `.so` files matching the PHP major.minor version from the Heroku PHP runtime. If no such release provides binaries for that PHP version, the build fails with a message naming the PHP version and stating that no compatible `msphpsql` artifacts were found.

6. After a successful build, the runtime environment exposed to the app is unchanged in contract:
   - `LD_LIBRARY_PATH` includes the directories holding unixODBC and `libmsodbcsql`.
   - `ODBCSYSINI` points at the layer directory containing `odbcinst.ini`.
   - `ODBCINSTINI` is the filename `odbcinst.ini` (not an absolute path).
   - ODBC Driver 18 remains registered and the `msodbcsqlr18.rll` resource remains in the relative layout required by the driver.

7. When a required artifact index is unreachable, empty, or has no amd64 candidate for the current Ubuntu release, the build fails immediately with a message that names the artifact family (msodbcsql18, unixODBC, or msphpsql), the Ubuntu release (and PHP version when relevant), and that no suitable version was resolved — not a bare curl HTTP 404 on a hard-coded URL.

8. When downloads succeed but extracted contents are missing expected libraries or PHP extension files, the build fails with an explicit post-extraction error (same class of checks as today), without leaving a half-configured ODBC registration as the only signal.

9. Building the same application on `heroku/builder:24` and `heroku/builder:26` may install different package revisions (e.g. different `msodbcsql18` versions per Ubuntu pool). That difference is expected; both builds must still satisfy behavior (1) and (6).

10. Consumers (platform engineers and app teams) are not required to set version pins or environment overrides for normal operation. Version selection is automatic from the builder’s Ubuntu release and the PHP runtime version.

11. Documentation states that Heroku-24 and Heroku-26 (Ubuntu 24.04 / 26.04 amd64) are supported, that artifact versions are resolved dynamically, and how to verify extensions after deploy (`php -m | grep -E '^(pdo_sqlsrv|sqlsrv)$'`).
