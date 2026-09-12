# Troubleshooting

Failures that look like build or library bugs but are environment problems. Each entry
starts with the symptom you actually see.

## "Eine Anwendungssteuerungsrichtlinie hat diese Datei blockiert"

*(English: "An application control policy has blocked this file")*

Every freshly built binary refuses to launch — `ut.exe`, `at.exe`, `pt.exe`, and the
`_quickfix` extension — from any shell.

**Cause.** Windows 11 **Smart App Control**. It permits a binary only if Microsoft's
cloud reputation service vouches for it, or it is signed by a CA in the Microsoft Trusted
Root Program. A locally compiled binary is neither.

Confirm it, including what it blocked and when:

```powershell
(Get-ItemProperty 'HKLM:\SYSTEM\CurrentControlSet\Control\CI\Policy').VerifiedAndReputablePolicyState
# 0 = Off, 1 = Enforcement, 2 = Evaluation

Get-WinEvent -LogName 'Microsoft-Windows-CodeIntegrity/Operational' -MaxEvents 100 |
  Where-Object Id -in 3076,3077        # 3077 = enforcement block
```

**Fix.** Smart App Control has **no exclusion list** — no per-file, per-folder or
per-publisher exception exists, so it cannot be configured around. Turning it off is the
only option that permits local native development. See
[BUILD.md](https://github.com/hjuergens/quickfix-python/blob/master/BUILD.md) for the
procedure and the important caveat that **switching it off is one-way** — re-enabling
requires a clean install or PC reset.

It blocks any locally compiled artifact, not just this project — Rust `rustc` output and
other toolchains hit it identically.

## Exit code 0xC0000135 / -1073741515, no message

The binary builds but dies instantly at launch with no output. Easily misread as a broken
build.

**Cause.** `STATUS_DLL_NOT_FOUND`. The vcpkg `x64-windows` triplet is a **shared** OpenSSL
build, so the binaries link against `libssl-3-x64.dll` and `libcrypto-3-x64.dll`, which
are not next to the executable.

**Fix.** Put the vcpkg `bin` directory on `PATH` before running:

```powershell
$env:PATH = "C:\path\to\vcpkg\installed\x64-windows\bin;$env:PATH"
```

Use the `x64-windows-static-md` triplet to avoid this entirely, at the cost of a larger
binary. For wheels, vendor the DLLs with `delvewheel` instead.

## Shell script exits 127: "required file not found"

`runat.sh` (or any script) fails instantly on Linux, having been exported from a Windows
checkout. The build succeeded, so it looks like a packaging fault.

**Cause.** `core.autocrlf=true` — the Windows default — makes **`git archive` write CRLF**
into the tarball even though the repository blobs are LF. `#!/bin/sh\r` is not a valid
interpreter path. The `.def` and `.cfg` files that the Ruby acceptance runner compares
literally are corrupted the same way. Compiled C++ is unaffected, which is why the build
passes while every script-driven test fails.

**Fix.**

```bash
git -c core.autocrlf=false archive --format=tar HEAD -o src.tar
```

CI never sees this, since Linux runners check out LF directly.

## `import quickfix` is missing ThreadedSSLSocketInitiator / Acceptor

`hasattr(fix, "ThreadedSSLSocketInitiator")` is `False` even on a current checkout.

**Cause.** You are importing a stale **install** tree. `lib/python3/` is populated only by
`cmake --install`, never by `cmake --build`, so it keeps whatever was installed last —
potentially months-old code — while `src/python3/` is current.

**Fix.** Import against the built artifacts, or re-run `cmake --install`:

```powershell
$env:PYTHONPATH = "<repo>\src\python3;<repo>\lib"
```

## Telling a real SSL build from a stubbed one

`hasattr` is not a reliable check. A build with `HAVE_SSL=OFF` still **exposes** every SSL
class, because [`src/swig/SSLStubs.h`](https://github.com/hjuergens/quickfix-python/blob/master/src/swig/SSLStubs.h)
provides throw-on-construct stand-ins. Only construction distinguishes them:

```python
import quickfix as fix
try:
    fix.SSLSocketInitiator(fix.NullApplication(), fix.MemoryStoreFactory(), fix.SessionSettings())
except fix.ConfigError as e:
    print(e)
```

- `HAVE_SSL not enabled` → stubbed build, SSL is **not** compiled in.
- `No sessions defined` (or another real config error) → SSL is genuinely compiled in; you
  reached actual configuration validation.

## `c++: fatal error: Killed signal terminated program cc1plus`

**Cause.** The OOM killer, not a compiler bug. Parallel compilation of this codebase is
memory-hungry; `-j8` in a memory-capped container or VM is enough to trigger it.

**Fix.** Lower parallelism (`-j2`), raise the memory limit, or build only what you need:

```bash
cmake --build build -j2 --target ut pt at
```

Note `atrun` is not a valid target in every generator, and the acceptance runner does not
use it.

## One unit test fails on non-English Windows

```
CHECK( expected == FIX::error_wsaerror(10048L) )
  "(wsaerror[10048]:Only one usage of each socket address ...)"
  == "(wsaerror[10048]:Normalerweise darf jede Socketadresse ...)"
```

**Cause.** A test bug, not a library problem.
[`UtilityTestCase.cpp`](https://github.com/hjuergens/quickfix-python/blob/master/src/C%2B%2B/test/UtilityTestCase.cpp)
hardcodes the English Winsock string, while `FormatMessage` returns text in the system
language. Expect **53/54** rather than 54/54 on a localized install.

## A tracked file is invisible to git on Windows or macOS

A file is committed and present on Linux, but `git status` ignores it locally.

**Cause.** `.gitignore` patterns are matched **case-insensitively** when
`core.ignorecase=true`, which is the default on Windows and macOS. A pattern like `build*`
therefore also matches `BUILD.md` — silently, and only on those platforms.

**Fix.** Negate the specific file rather than loosening the pattern:

```gitignore
build*
!BUILD.md
```

Check any suspicious file with `git check-ignore -v <file>`, which names the exact rule
and line responsible.
