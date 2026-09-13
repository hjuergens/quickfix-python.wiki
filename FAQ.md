# FAQ

## Is `quickfix-tls` on PyPI yet?

**Not at the time of writing** — `pip install quickfix-tls` fails with "No matching
distribution found". The packaging and release workflow are in place and have been
rehearsed against TestPyPI, but no real release has been cut. Until then, build from
source following
[BUILD.md](https://github.com/hjuergens/quickfix-python/blob/master/BUILD.md), or grab
a prebuilt wheel from a disposable test build — see the next question.

## Can I get a prebuilt wheel before there's a real release?

Yes, without touching PyPI. `wheels.yml`'s `github_release` job can be triggered
manually (`workflow_dispatch`) and publishes the wheels + sdist from that run as
assets on a **prerelease** tagged `test-wheels-<run id>` on the repo's
[Releases page](https://github.com/hjuergens/quickfix-python/releases). It's disposable
by design — a new throwaway tag every run, never a real `vX.Y.Z` — so don't depend on
any specific one sticking around.

## Can I install `quickfix` and `quickfix-tls` together?

**No.** Both install a module named `quickfix`, so they overwrite each other and whichever
was installed last wins — silently. Once `quickfix-tls` is published, pick one:

```bash
pip uninstall quickfix
pip install quickfix-tls
```

## Why is the import name still `quickfix`?

So the package is a drop-in replacement. Existing code keeps working unchanged:

```python
import quickfix as fix     # unchanged, whichever distribution provides it
```

Only the *distribution* name on PyPI differs, which is what `pip` uses.

## Which Python versions and platforms have wheels?

CPython 3.9 through 3.14, on x86_64 and arm64 for Windows, Linux and macOS. Each is built
on a native runner — no emulation or cross-compilation — so a wheel is tested on the
architecture it targets.

Not covered, and falling back to building from the sdist:

- 32-bit and musllinux.
- Windows arm64 below CPython 3.11, which is the first version with official arm64 builds.

On Windows the floor is set by CPython, not by this project: **3.13 and later require
Windows 10 or newer**, while 3.12 still supports Windows 8.1.

Note that `requires-python` is `>=3.8` while wheels start at 3.9, so a 3.8 user installs
from the sdist and compiles locally.

## Are there free-threaded (no-GIL) wheels?

Yes — a separate CI lane builds `cp313t` and `cp314t`. These need CMake to find the
free-threaded ABI, which is why the build requires the `Interpreter` component: without
it, `FindPython3` cannot run the interpreter to determine its ABI and looks for
`python3XX.lib` instead of `python3XXt.lib`.

## Do I need OpenSSL installed to use the wheels?

No. The wheels bundle the OpenSSL runtime. You need an OpenSSL *development* install only
when building from source with `-DHAVE_SSL=ON`.

## Which TLS transports are available?

Four:

- `SSLSocketInitiator` / `SSLSocketAcceptor`
- `ThreadedSSLSocketInitiator` / `ThreadedSSLSocketAcceptor`

The threaded pair is this fork's addition — the C++ library has always implemented them,
but the official Python bindings never exposed them, despite QuickFIX's own C++ examples
using them for TLS by default.

Be aware that *exposure* is not *support*: a build without SSL still exposes all four
classes and fails only on construction. See
[Troubleshooting](Troubleshooting#telling-a-real-ssl-build-from-a-stubbed-one) for how to
tell the difference.

## How do I verify a wheel is really TLS-enabled?

Run [`tools/verify_wheel.py`](https://github.com/hjuergens/quickfix-python/blob/master/tools/verify_wheel.py)
against the *installed* wheel. It constructs each SSL transport rather than merely
checking the classes exist, for exactly the reason above.

Run it from outside the source tree — a source checkout shadows the installed wheel and
makes the check meaningless. The script refuses to run if it was not imported from
`site-packages`.

## Will this fork be maintained indefinitely?

It exists to fill two gaps: missing prebuilt wheels and unavailable TLS transports. Both
changes are being offered upstream. If they are accepted and the project starts publishing
wheels, this package becomes unnecessary.

## I changed a `.i` file and nothing happened

SWIG output is **checked in** and no build system regenerates it — not CMake, not
Autotools, not CI. Regeneration is a manual step you run and commit:

```bash
cd src/python && sh swig.sh
```

Use the **same SWIG version as the checked-in wrapper** (recorded as `SWIG_VERSION` at the
top of the generated file), or the diff becomes an unreviewable 6MB rewrite. Regeneration
also silently discards an MSVC `ssize_t` shim and the `src/python3/quickfix.py` copy, both
of which must be restored afterwards. See
[AGENTS.md](https://github.com/hjuergens/quickfix-python/blob/master/AGENTS.md) for the
full procedure.
