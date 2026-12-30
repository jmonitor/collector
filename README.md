# Jmonitor Collector

[![Packagist Version](https://img.shields.io/packagist/v/jmonitor/collector?style=flat-square)](https://packagist.org/packages/jmonitor/collector)
[![Tests](https://img.shields.io/github/actions/workflow/status/jmonitor/collector/tests.yml?branch=2.x&label=tests&style=flat-square)](https://github.com/jmonitor/collector/actions)
[![License](https://img.shields.io/github/license/jmonitor/collector?style=flat-square)](LICENSE)

PHP library that reads the metrics of a server and its stack.

It is a dependency of [jmonitor/jmonitor-bundle](https://github.com/jmonitor/jmonitor-bundle), the Symfony monitoring bundle, and is not meant to be installed on its own.

| Component | Read from |
|---|---|
| System | CPU, memory and disk, on Linux |
| PHP | its configuration, its extensions, OPcache and FPM |
| Apache | `mod_status` |
| Nginx | `stub_status` and `nginx -T` |
| Caddy, FrankenPHP | the metrics endpoint of Caddy |
| MySQL, MariaDB | the variables, the status, `information_schema` and `performance_schema` |
| PostgreSQL | the statistics views and `pg_stat_statements` |
| Redis | `INFO` |
| Cloudflare | the REST and GraphQL APIs |

Found a bug? [Open an issue](https://github.com/jmonitor/collector/issues).
