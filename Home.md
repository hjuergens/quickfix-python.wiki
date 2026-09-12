# quickfix-python

A fork of [QuickFIX](https://github.com/quickfix/quickfix) that builds **prebuilt Python
wheels with TLS enabled**, intended for publication to PyPI as `quickfix-tls`.

> **Not yet released.** `quickfix-tls` is not on PyPI at the time of writing —
> `pip install quickfix-tls` will fail. Release tooling is in place and has been
> rehearsed against TestPyPI; until the first real release, build from source using
> [BUILD.md](https://github.com/hjuergens/quickfix-python/blob/master/BUILD.md).

Once published, the import name stays `quickfix`, so it is a drop-in replacement for the
official distribution — which also means the two install the same module and **must not
both be installed**.

## Why this fork exists

1. **Prebuilt wheels.** The official `quickfix` distribution ships as a source archive
   only, so installing it compiles the full C++ engine locally — on Windows that needs
   MSVC and, for TLS, an OpenSSL development install.
2. **TLS transports that work out of the box.** These wheels are built with `HAVE_SSL`
   and ship the OpenSSL runtime, so `SSLSocketInitiator` / `SSLSocketAcceptor` and the
   threaded variants work without further setup.

It also exposes `ThreadedSSLSocketInitiator` and `ThreadedSSLSocketAcceptor`, which the
C++ library has always implemented but never surfaced through its Python bindings —
these are the transports QuickFIX's own C++ examples use for TLS by default.

Both changes are being offered upstream. If they land and the project starts publishing
wheels, this fork becomes unnecessary.

## Documentation lives in the repository

The canonical docs are version-controlled alongside the code, so they never drift from
the branch you have checked out. This wiki deliberately does **not** duplicate them:

| Document | Covers |
|---|---|
| [README.md](https://github.com/hjuergens/quickfix-python/blob/master/README.md) | Overview, feature list, standard build commands |
| [BUILD.md](https://github.com/hjuergens/quickfix-python/blob/master/BUILD.md) | Environment prerequisites and platform gotchas |
| [AGENTS.md](https://github.com/hjuergens/quickfix-python/blob/master/AGENTS.md) | Wheel packaging, SWIG regeneration, code style |
| [RELEASING.md](https://github.com/hjuergens/quickfix-python/blob/master/RELEASING.md) | Cutting and publishing a release |
| [README-PyPI.md](https://github.com/hjuergens/quickfix-python/blob/master/README-PyPI.md) | The PyPI package page |

## Wiki pages

- **[Troubleshooting](Troubleshooting)** — symptom-first index of build and test failures
  that look like bugs but are environment problems.
- **[FAQ](FAQ)** — packaging and compatibility questions.
