# PostgreSQL Internals Workshop Prerequisites

This is a hands-on workshop covering PostgreSQL internals, source-code
exploration, debugging with GDB, editing the code, and writing and running
tests. Please complete this setup before attending the workshop.

## Supported environment

Use Ubuntu 24.04 LTS:

- **Linux:** Native Ubuntu
- **Windows:** WSL2 with Ubuntu 24.04
- **macOS:** An Ubuntu 24.04 virtual machine to debug using gdb. Native macOS primarily uses LLDB. To get ubuntu VM, try installing it using lima - https://github.com/lima-vm/lima

Windows users should keep the PostgreSQL source in the WSL filesystem, under
the workshop directory configured below, rather than under `/mnt/c`, where
builds and tests may be slower.

Containers are not recommended as the primary environment because GDB requires
additional capabilities and `ptrace` configuration.

## Install required packages

On Ubuntu 24.04:

```bash
sudo apt update
sudo apt install -y \
  build-essential \
  git \
  gdb \
  pkg-config \
  flex \
  bison \
  perl \
  libipc-run-perl \
  libreadline-dev \
  zlib1g-dev \
  libssl-dev \
  libxml2-dev \
  libxslt1-dev \
  libicu-dev \
  locales
```

## Editor requirements

Install:

- [Visual Studio Code](https://code.visualstudio.com/)
- Microsoft's
  [C/C++ extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cpptools)
  (`ms-vscode.cpptools`)

Open the PostgreSQL source root folder in VS Code. This enables source
navigation, repository-wide search, breakpoints, and integrated terminal
access.

## Download the workshop source

Use the following pinned PostgreSQL commit:

```bash
# Change this location if you want to keep the workshop files elsewhere.
export PG_WORKSHOP_ROOT="$HOME/src"

mkdir -p "$PG_WORKSHOP_ROOT"
cd "$PG_WORKSHOP_ROOT"
git clone https://github.com/postgres/postgres.git
cd postgres
git checkout 590b8e89a53a4637b07cf5f4ccb290d4c29ec3b7 # So that we all are on the same page.
```

Set `PG_WORKSHOP_ROOT` to the same location in every new terminal used during
the workshop.

Everyone must use the specified revision so that source code, line numbers,
and tests match during the workshop.

## Build PostgreSQL for debugging

```bash
cd "$PG_WORKSHOP_ROOT/postgres"
mkdir -p build/debug install/debug
cd build/debug

# On macOS, use --without-icu by default to avoid installing any new libraries.
../../configure \
  --prefix="$PG_WORKSHOP_ROOT/postgres/install/debug" \
  --enable-debug \
  --enable-cassert \
  CFLAGS="-O0 -g3"

make -j"$(nproc)"
make install
make check
export PATH="$PG_WORKSHOP_ROOT/postgres/install/debug/bin:$PATH"
```

`build/debug` keeps compilation artifacts separate from the source tree, while
`install/debug` holds the runnable PostgreSQL installation produced by
`make install`.

The `PATH` update lets commands such as `postgres`, `psql`, `initdb`, and
`pg_ctl` run without their full paths. Repeat the export in each new terminal.

The options used here provide a debugger-friendly build:

- `--enable-debug` builds PostgreSQL programs and libraries with debugging
  symbols so GDB can map execution back to functions and source lines.
- `--enable-cassert` enables PostgreSQL's internal assertion checks, which
  detect invalid assumptions and "should never happen" conditions while
  developing or testing changes. Assertions add runtime overhead and can
  terminate a process when a check fails, so production builds normally leave
  them disabled.
- `CFLAGS="-O0 -g3"` tells the C compiler to disable optimization and include
  detailed debug symbols, so GDB can reliably show variables and source lines.
  For example, with optimized code, the compiler may replace
  `int total = left + right; return total;` with a direct addition and never
  store `total`; GDB would then report `total = <optimized out>`. With `-O0`,
  `total` remains available to inspect while stepping through that code.
- The private installation prefix avoids conflicts with a system PostgreSQL
  installation.

Confirm that `make check` reports that all tests passed.

## Verify that PostgreSQL runs

```bash
initdb -D "$PG_WORKSHOP_ROOT/pg-workshop-data"

pg_ctl \
  -D "$PG_WORKSHOP_ROOT/pg-workshop-data" \
  -l "$PG_WORKSHOP_ROOT/pg-workshop.log" \
  -o "-p 55432" \
  start

psql -p 55432 postgres -c \
  "SELECT version(), pg_backend_pid();"
```

Port `55432` is used to avoid conflicts with existing PostgreSQL
installations.

## Verify GDB

### Attach GDB on Ubuntu

Ubuntu's Yama security policy commonly blocks GDB from attaching to an
unrelated process owned by the same user, resulting in
`ptrace: Operation not permitted`. For this workshop on a personal laptop,
attach using `sudo gdb` instead of changing the system-wide `ptrace` policy.

GDB will have full root privileges. Use this only on a laptop you control, not
on a shared or production system. Avoid GDB commands such as `shell`, because
they would also run as root.

Connect to the workshop server:

```bash
psql -p 55432 postgres
```

Run the following command in `psql` and keep the session open:

```sql
SELECT pg_backend_pid();
```

In another terminal, attach GDB using the returned process ID:

```bash
sudo gdb -p <backend-pid>

# gui mode
sudo gdb -p <backend-pid> --tui

# toggle between command mode to run gdb command and UI mode to scroll through source in gdb using ctrl+x and then press o
# (small letter O).
```

At the GDB prompt:

```gdb
break exec_simple_query
continue
```

Run the following query in the same `psql` session:

```sql
SELECT 1;
```

GDB should stop inside `exec_simple_query` and display PostgreSQL source code.
Detach safely when finished:

```gdb
p query_string
up
down
bt
i b
detach
quit
```

Stop PostgreSQL:

```bash
pg_ctl -D "$PG_WORKSHOP_ROOT/pg-workshop-data" stop
```

## Preflight checklist

Before attending, confirm that:

- [ ] Ubuntu 24.04 is available natively, through WSL2, or in a VM.
- [ ] `git`, `gcc`, `make`, `gdb`, `flex`, `bison`, and Perl run successfully.
- [ ] Visual Studio Code and Microsoft's C/C++ extension are installed.
- [ ] PostgreSQL commit `590b8e89a53a4637b07cf5f4ccb290d4c29ec3b7`
      is checked out.
- [ ] The debug build completes successfully.
- [ ] `make check` passes.
- [ ] `initdb` succeeds.
- [ ] PostgreSQL starts on port `55432`.
- [ ] `psql` connects to the workshop build.
- [ ] GDB stops at the `exec_simple_query` source-level breakpoint.
- [ ] All required software and workshop materials are available offline.

If setup fails, save the complete terminal output rather than only a
screenshot of the final error.

**Please arrive with the pinned PostgreSQL source successfully built,
`make check` passing, and GDB verified against a running PostgreSQL backend.**
