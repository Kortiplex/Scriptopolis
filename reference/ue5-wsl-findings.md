# Findings — evidence behind the UE 5.7 WSL build host

Kept from an abandoned experiment to use Arch WSL2 as a UE 5.7 Linux build host. The setup
guide and helper scripts it mentions (`ue-env.sh`, `build-workshop.sh`, `test-workshop.sh`) were
not kept; this file records **what was learned and why**, with the evidence, so nobody has to
re-derive it. Everything here was measured on 2026-08-08 against UE 5.7.4, MSVC 14.44.35207,
and Arch Linux on WSL2.

---

## 1. Windows/MSVC cannot build a project hosted on the WSL filesystem

The single most expensive finding. A Windows `Build.bat` (or Rider) pointed at a project via
`\\wsl.localhost\...` fails immediately. **There is no flag, config, or setting that fixes it.**

### Wall 1 — a leading `/` in the normalized path

```text
cl : Command line warning D9002 : ignoring unknown option '//wsl.localhost/.../SharedPCH...cpp'
cl : Command line error D8003 : missing source filename
```

UBT normalizes paths with a blunt separator swap — `Reference.FullName.Replace('\\','/')`
(`UEToolChain.cs:43-56`, overridden in `VCToolChain.cs:242-247`). That turns
`\\wsl.localhost\...` into `//wsl.localhost/...`. In a response file `cl` strips the quotes,
sees a token starting with `/`, and treats it as an **option** rather than a path.

Probe matrix — `cl.exe @probe.rsp`, UBT's exact quoting, varying only path shape:

| # | Path form | Result |
|---|-----------|--------|
| 0 | control, flag omitted | compiles (harness valid) |
| 1 | `C:/…/a.sarif` — local, forward slashes | **pass** |
| 2 | `C:/…/ue test/a.sarif` — local, **contains a space** | **pass** |
| 3 | `//wsl.localhost/archlinux/tmp/a.sarif` — UNC, forward slashes | **fail** |
| 4 | `\\wsl.localhost\archlinux\tmp\a.sarif` — UNC, backslashes | **pass**, writes across UNC |
| 5 | `/Users/…/a.sarif` — local, **leading `/`**, no UNC | **fail** |

Cases 2 and 4 kill the two intuitive theories: **spaces are irrelevant**, and **UNC is
irrelevant**. Case 5 isolates it — a leading `/` alone is sufficient, with no UNC involved.

> **Disproven remedy.** Disabling SARIF output (`bWriteSarif=false`) removes the
> `/experimental:log` flag, but the **source filename itself** goes through the same normalizer
> (`VCToolChain.cs:261-265 AddSourceFile`). The build still dies with `D9002` + `D8003`.
> `/analyze:log` and `/sourceDependencies` (`VCToolChain.cs:368`, `:388`) share the pattern.

### Wall 2 — UBA cannot resolve a mapped drive

Mapping the share to a letter removes the leading `/`, and MSVC then accepts the paths:

```cmd
net use U: \\wsl.localhost\archlinux /persistent:no
```

But Unreal Build Accelerator's detoured processes can't resolve `U:`, so every real source file
comes back `C1083 ... No such file or directory`. `-NoUBA -NoUBALocal` gets past this — into
wall 3.

### Wall 3 — `cl` will not consume a PCH across the redirector

With UBA off, all sources resolve and the build dies on one thing:

```text
fatal error C1083: Cannot open compiler intermediate file: '...SharedPCH.UnrealEd...pch'
```

**The file is fine; the share is the problem.** Probes over the mapped drive confirm the `.pch`
exists, opens (`len=2416639792`), memory-maps, and yields a read view successfully. Size is
also ruled out — the Windows-local build consumes *the same 2.4 GB PCH* without complaint.

Disabling PCH (`-NoPCH -NoSharedPCH`) proves `cl` genuinely compiles over the share: it then
fails only on UE's normal without-PCH IWYU errors, which are unrelated to paths.

### Full probe results

| Config | Result |
|--------|--------|
| UNC `\\wsl.localhost\...` | `D9002` / `D8003` (wall 1) |
| `U:` mapped drive, stock | `C1083` on real sources (wall 2) |
| `U:` + `-NoUBA -NoUBALocal` | `C1083` on the PCH (wall 3) |
| `U:` + `-NoUBA -NoPCH -NoSharedPCH` | compiles; fails on IWYU only |
| **Windows-local `C:\` path, stock settings** | **Succeeded, 66/66 actions, 44 s** |

---

## 2. Adopted layout: ONE copy, on the Windows filesystem

The constraint is **asymmetric**, and that is what decides the layout:

- **Linux/clang** builds fine from either filesystem. `/mnt/c` costs only ~12–17%.
- **Windows/MSVC** cannot cross the WSL share at all. Not slow — impossible.

So the files live where the inflexible tool needs them, and the flexible tool reaches across.
**No second copy, no git-sync round trips.**

```bash
# ue-env.sh already honours PROJECT_DIR — no script edits needed
export PROJECT_DIR="/mnt/c/Users/<user>/Projects/Unreal Projects/YourProject"
./build-workshop.sh
```

Verified on one copy at `C:\Users\<user>\Projects\...\Plugin_Workshop`:

| Build | Result |
|-------|--------|
| Win64 via `Build.bat` | Succeeded |
| Linux via `build-workshop.sh` over `/mnt/c` | **Succeeded, 43/43 actions, 61 s** |

`Binaries/{Win64,Linux}` and `Intermediate/Build/{Win64,Linux}` coexist without colliding.

**Why the drvfs penalty is so small:** a C++ build never reads `Content` (~1 GB here), and the
heavy IO is against the engine tree — which **stays on the Linux filesystem**. Controlled A/B on
identical trimmed copies: 54.5 s native vs 63.5 s on `/mnt/c`.

> **The engine is the opposite case.** Engine `Intermediate/` and DDC on drvfs is punishingly
> slow. Always install the engine to the Linux filesystem. The project is a separate decision.

**Not yet measured:** headless automation tests read `Content` and the DDC across `/mnt/c`,
unlike a compile. Expect a larger penalty; not benchmarked.

---

## 3. Editor runtime libraries — and how to re-diagnose them

The Linux drop needs 13 shared libraries a minimal Arch install lacks. They are **Chromium
Embedded Framework** dependencies, linked in regardless of whether a window opens — so even
`UnrealEditor-Cmd -nullrhi` needs them. **Compiling does not; only running does.**

```text
UnrealEditor-Cmd: error while loading shared libraries: libnss3.so: cannot open shared object file
```

```bash
sudo pacman -S --needed alsa-lib at-spi2-core libxcomposite libxdamage \
  libxkbcommon libxrandr nspr nss pango
```

Covers `libasound.so.2`, `libatk-1.0.so.0`, `libatk-bridge-2.0.so.0`, `libatspi.so.0`,
`libnspr4.so`, `libnss3.so`, `libnssutil3.so`, `libpango-1.0.so.0`, `libsmime3.so`,
`libXcomposite.so.1`, `libXdamage.so.1`, `libxkbcommon.so.0`, `libXrandr.so.2`.

**After any engine upgrade, re-derive the list rather than trusting the one above:**

```bash
ldd $ENGINE_ROOT/Engine/Binaries/Linux/UnrealEditor-Cmd | grep "not found"
pacman -F usr/lib/<libname>          # requires: sudo pacman -Fy
```

---

## 4. The standalone clang toolchain is redundant

Epic's Linux engine drop **ships the required v26 clang 20.1.8 inside the tree**
(`Engine/Extras/ThirdPartyNotUE/SDKs/`), and UBT resolves it from there. Verified by a clean
from-scratch build with `UE_SDKS_ROOT` unset.

A standalone install to `/opt/unreal-toolchain` (~1.5 GB download, 3.4 GB on disk) was tried,
proven redundant, and deleted. **Do not re-install it.**

> **Trap:** a `UE_SDKS_ROOT` pointing at a missing or unwritable path makes UBT abort from
> `SetupManualSDK()` with a misleading `UnauthorizedAccessException: Access to the path ... is
> denied`. `ue-env.sh` clears a dangling value automatically.

---

## 5. Two exit-code traps

- **`| tee` masks the real exit code** — you get `tee`'s. A failed run once reported exit 0 while
  the editor had not started at all. Redirect to a file and check `$?`, or use `${PIPESTATUS[0]}`.
- **`UnrealEditor-Cmd` returns non-zero from `-testexit` even when every test passes.** Real
  pass/fail must come from `TestReports/index.json`, which is written with a UTF-8 BOM — parse
  with `utf-8-sig` or it throws. `test-workshop.sh` already does this.
