## Overview

Custom Valkey image built from sources.

### Supported Valkey versions

- Valkey 9.x

### Valkey features support

This image contains a custom Valkey build that differs from the official Docker Hub image. Therefore, some features may not be available:

🟢 **Supported**
  - ✅ **TLS** support (with OpenSSL 4.x)
  - ✅ **zstd** support for RDB and replication compression
  - ✅ **systemd `sd_notify`** support ([supported](https://docs.podman.io/en/latest/markdown/podman-systemd.unit.5.html#notify-defaults-to-false) with Podman Quadlets)

🔴 **Unsupported**
  - ❌ Valkey **modules** (such as `valkey-json`, `valkey-search` or `valkey-bloom`)
  - ❌ **fast_float** support (now [replaced natively with `ffc`](https://github.com/valkey-io/valkey/pull/3329))

## Valkey configuration

By default, this image is bundled with a default Valkey configuration located in `/etc/valkey`, however this configuration file is not used by default. You can bring your own configuration to the container following this example (e.g using Docker):

```shell
$ docker run [options] -v /path/to/valkey.conf:/etc/valkey/valkey.conf:ro ghcr.io/f-bn/valkey:9.2.0 /etc/valkey/valkey.conf
```
