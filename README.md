# nginx-alpine

Nginx docker container based off alpine. Designed to be run fully read-only.

## Host Requirements

1. Docker for container management
2. acme.sh for certificate management

## Features

1. Switch among two backend servers based on state file
2. Proxy https/websocket to app server if state files are present
3. Static file server if state files are not present
4. Support TLS1.3, OCSP Stapling, HSTS (CSP responsibility of proxied app)
5. Combined RSA/ECC certs, Stateless acme.sh certificate renewals
6. HTTP2 push and preload
7. 4096 bit DH params
8. Custom error pages
9. Highly constrained busybox image with small subset of commands

```
[, [[, adjtimex, basename, bunzip2, bzcat, bzip2,
cat, clear, cp, cpio, cryptpw, cut, date, dirname,
dnsdomainname, dos2unix, du, echo, env, false, find,
grep, gunzip, gzip, head, hostname, install, kill,
ln, ls, md5sum, mkdir, more, mv, nice, nohup, nologin,
nslookup, od, ping, pipe_progress, ps, pwd, reset,
run-parts, sed, sh, sha1sum, sha256sum, sha3sum,
sha512sum, sleep, start-stop-daemon, tail, tar, tee,
test, true, udhcpc, uname, unit, unix2dos, unzip, wc,
which, whoami, xargs, yes, zcat
```

## Versions

The Dockerfile pins the Alpine release and the exact nginx package revision
(`ARG ALPINE_VERSION`, `ARG NGINX_VERSION`). Currently nginx 1.30.9-r0 on
Alpine 3.24, the revision that branch ships as of 2026-12-28; Alpine's list of
the fixes in each revision is at <https://secdb.alpinelinux.org/v3.24/main.json>
(nginx's own advisories: <https://nginx.org/en/security_advisories.html>).

Alpine drops superseded package revisions, so when a newer nginx lands on the
branch the pinned build stops resolving and the weekly CircleCI check fails.
That is the signal to bump `NGINX_VERSION` (and `ALPINE_VERSION` with the
`alpine:` image in `.circleci/config.yml`) in a reviewed change, then publish.

The master process runs as root and drops workers to `nginx` (`user nginx;`).
Site configuration and certificates are supplied as runtime mounts.

## Publishing

CircleCI runs checks only. A caller supplies an authenticated `DOCKER_CONFIG`
and selects the local Docker daemon before invoking `scripts/docker-publish.sh`.
The script inherits that configuration unchanged; it does not retrieve
credentials, log in, log out, or remove the caller's Docker configuration.
The caller is responsible for authentication and its cleanup.

The script publishes `linux/amd64` with SBOM and minimal provenance using
`<nginx version>-alpine<alpine version>-<UTC YYYYMMDD>` tags. `IMAGE_TAG`
can override the computed tag. It never pushes `latest` and aborts when its
preflight check finds an existing tag. That check is not an atomic immutability
guarantee; registry errors and concurrent publishers require care. Publishing
does not change running containers.

## usage:

### Run using certificates stored in ~/.acme.sh
```
$ SITE_ADDR=www.example.com ./run.sh

```

Uses ~/.acme.sh/${SITE_ADDR}_ecc for ecc certificates and ~/.acme.sh/${SITE_ADDR} for RSA certificates

### Override certificate location

```
$ CERTS=/etc/ssl/certs SITE_ADDR=www.example.com ./run.sh

```
