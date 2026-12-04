# SQL Server Driver for PHP Buildpack

This Cloud Native Buildpack installs the Microsoft SQLSRV and PDO_SQLSRV PHP extensions together with Microsoft ODBC Driver 18 for SQL Server on Linux amd64.

## Supported builders

- `heroku/builder:24` (Ubuntu 24.04 amd64)
- `heroku/builder:26` (Ubuntu 26.04 amd64)

Artifact versions (`msphpsql` Linux RTW tarballs, `msodbcsql18`, unixODBC `libodbc2` / `libodbcinst2`) are resolved dynamically for the builder’s Ubuntu release and the PHP major.minor version provided by the Heroku PHP buildpack. No package revision is hard-coded in the build script.

## Detection

`bin/detect` participates only when `${COMPOSER:-composer.json}` exists and mentions `ext-sqlsrv`, `ext-pdo_sqlsrv`, or `sqlsrv`. Otherwise it exits `100` (CNB “not detected”). The build plan is left empty on purpose: `heroku/php` does not provide plan entries, so requiring `php` would fail the group.

## Buildpack order

Run this buildpack after `heroku/php`, because it uses the PHP runtime and `php-config` provided by the PHP buildpack. Run `heroku/procfile` after it when the application uses a `Procfile`.

The buildpack selects a `msphpsql` release that ships non-thread-safe extension binaries for the detected PHP version (currently expected for PHP 8.3, 8.4, and 8.5).

## Runtime configuration

The buildpack stores the ODBC driver, its `msodbcsqlr18.rll` resource file, and its registration file in the CNB launch layer. The driver and resource keep the relative `lib64/../share/resources/en_US/` layout required by Microsoft ODBC Driver 18.

It exposes:

- `LD_LIBRARY_PATH`, pointing to the PHP extension directory containing unixODBC and `libmsodbcsql`;
- `ODBCSYSINI`, pointing to the directory containing the generated `odbcinst.ini`;
- `ODBCINSTINI=odbcinst.ini`, the configuration filename resolved relative to `ODBCSYSINI`.

`ODBCINSTINI` must remain a filename, not an absolute path. unixODBC ignores an absolute value in this configuration.

## Deployment

Use this repository as a standalone custom buildpack together with the official Heroku PHP CNB. The buildpack version is incremented in `buildpack.toml` when its runtime contents or environment configuration changes so that a builder does not reuse an older buildpack artifact.

After deployment, verify that both PHP extensions are loaded:

```sh
php -m | grep -E '^(pdo_sqlsrv|sqlsrv)$'
```
