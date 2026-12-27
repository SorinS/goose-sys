# goose-sys

The operating system's own calls for [Goose](https://github.com/aardappel/goose),
as a package of its own: the host, this process and others, users and
groups, files by path and by descriptor, memory maps, the Windows registry
and the machine's accounts, sessions, services and shares, Unix's signals
and limits, terminals, and child processes, on Windows, Linux and macOS.
It is [gslib](https://github.com/SorinS/gslib)'s `sys`, so a program that
needs the system's calls needs neither gslib nor goose-crypto, and it needs
no other package.

| Module | Namespace | What | Go |
|---|---|---|---|
| `sys` | `sys` | the host, processes, users and groups, files by path and by descriptor, memory maps, errors | x/sys/unix and x/sys/windows' common ground, os/user |
| `sys.process` | `process` | child processes on pipes or a pseudo-terminal (a POSIX pty, Windows' ConPTY) | os/exec |
| `sys.unix` | `unix` | signals, limits, usage, sessions, sysctl, every user and group | x/sys/unix |
| `sys.term` | `term` | terminals and consoles: size, raw mode, passwords | x/term |
| `sys.registry` | `registry` | the Windows registry | x/sys/windows/registry |
| `sys.windows` | `windows` | local accounts and groups, sessions, services, shares, installed software, a process's owner and memory | [go-win64api](https://github.com/iamacarpet/go-win64api) |

Every function, constant and type is in [docs/reference.md](docs/reference.md).

## Using it

A program declares the package once, in its root file, and imports the
modules it uses:

```goose
import sys from "SorinS/goose-sys@v1.0.0";   // or a path: import sys from "../goose-sys.git";
import sys.process;

fn main() {
    print(sys::hostname(), ": ", sys::uname().sysname, " ", sys::uname().release);
    var c = process::Cmd { .. };
    process::args(c, ["git", "--version"]);
    var out: u8[>..] = [];
    var e: i64 = 0;
    let code = process::output(c, out, e);   // stdout piped and read; the exit code
    if code < 0 { print(sys::error_text(e)); } else { print(out); }
}
```

The tag pins a release; use v1.0.0 or a later one (`git tag` lists them),
or a commit by its full hash. The program's other files import the
modules by name alone (`import sys.process;`). Each module keeps its own
namespace (`sys::`, `process::`, `unix::`, `term::`, `registry::`,
`windows::`), and only the modules a program imports are compiled.

Every function is there on every platform. One the system does not have
returns `sys::ENOTSUP`, so a program can call anything anywhere and find
out. A call that can fail returns 0 or more on success and a negative error
otherwise: `-errno` on POSIX, the negated Win32 error on Windows;
`sys::error_text(e)` gives the system's words for it. Calls that return a
value take an `e: i64&` for the error instead.

The C, named in `sys.build`, is one set of files per platform under `src/`:
`posix.c`, `unix.c` and `spawn.c` for POSIX, `win.c`, `winreg.c`,
`winmgmt.c` and `winspawn.c` for Windows. The compiler builds it once per
C compiler under `~/.goose/build` and links it statically; on Windows it
links advapi32, netapi32 and wtsapi32.

gslib 1.x keeps its own copy of these modules, under the same namespaces,
so a program uses goose-sys or gslib's `sys`, not both.

## The 1.0 API

1.0 is the API the 1.x releases keep, and it is gslib 1.0's `sys` API
unchanged. [docs/reference.md](docs/reference.md) lists every public name
by module.

1.x may add functions, constants and defaulted fields, and may rename a
function, keeping the old name as a `deprecated` function that warns at
each call. It does not change constants, field names, result shapes or the
order of arguments: a different shape gets a new name.

## Layout

```
sys.goose, sys.build          the package's entry and its sidecar
process.goose, unix.goose,    its other modules
term.goose, registry.goose,
windows.goose
ffi.goose                     the C functions' Goose declarations, generated from src/api.def
src/                          the C, with gssys_api.h and gssys_stubs.c generated from api.def
test/, examples/              programs of their own (excluded from the package in sys.build)
scripts/run_tests.py          the tests and examples, under the JIT or built natively
scripts/gen_ffi.py            ffi.goose, gssys_api.h and gssys_stubs.c from src/api.def
docs/reference.md             every module's functions
```

## Examples

```bash
goose run examples/sysinfo.goose                 # the host, memory, the user, processes
goose run examples/paths.goose                   # the separators, temp and home, PATH split
goose run examples/ls.goose -- /etc              # ls -l by read_dir and lstat
goose run examples/regquery.goose -- "HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion"
goose run examples/winadmin.goose -- services    # users, groups, sessions, services, shares, software
goose run examples/password.goose                # a password without echo, a key in raw mode
goose run examples/signals.goose                 # SIGHUP, SIGUSR1, SIGTERM as values
goose run examples/run.goose                     # a command on a pipe, then on a terminal
```

## Requirements

goose v2026.6 or later, and the C compiler goose uses (clang, GCC or MSVC)
for the package's C. Fetching the package needs git.

## Tests

```bash
python3 scripts/run_tests.py [--goose PATH] [--native] [--cc NAME] [-k NAME]
python3 scripts/gen_ffi.py --check     # after changing src/api.def, without --check
```

The compiler is `--goose`, else `$GOOSE`, else `goose` on the PATH, else
`../goose.git/build/goose`. The tests run under the JIT at -O0, -O2 and
`--debug`, and with `--native` built with the C compiler too. They check
the same things on every platform and print the same, so one expected
output serves all three:
- the host and process calls, and users and groups looked up three ways;
- files and descriptors (locks, pipes, links, maps), in a directory of their own;
- the registry, under a key of its own in HKEY_CURRENT_USER;
- signals sent to the test itself;
- as an administrator on Windows, an account, a group and a share, made, changed and deleted;
- child processes on pipes and on a pseudo-terminal (the environment, the directory, a timeout, kill, exec's failure);
- private and temporary files, with what the system is.

| 1.0.0 | JIT | Built natively |
|---|---|---|
| macOS arm64 | 29/29 | 36/36 with clang |
| Linux x86-64 | 29/29 | 36/36 with clang 17, with GCC 14.1 |
| Windows x64 | 29/29 | 36/36 with MSVC, clang, MinGW gcc |

## Where it comes from

goose-sys is gslib 1.0.0's `sys` family (gslib commit `eda4ddb`),
unchanged but for its paths: in gslib it is `gslib.sys`, `gslib.sys.process`
and so on, and here `sys`, `sys.process`. Its history before 1.0.0 is in
gslib (`git log -- sys sys.goose` there).

## License

Apache 2.0, as gslib.
