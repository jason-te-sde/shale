# The protocol for one session on Linux x86, 2026-12

This document is merged before any run of the session it describes, and the session follows it step by
step. Both measurements published so far were made on one Apple M2 under macOS. This session repeats the
comparison of the second, of 2026-11 ([its protocol](2026-11-m2-protocol.md), as revised in its section
9), on one Linux x86 machine, for three of its five builds. Where this document says nothing, the 2026-11
protocol holds as revised.

Its figures are a second machine's, not a second result for the first. They are reported in a section
of their own, and are never set beside the M2 figures as one result (section 5).

## 1. What is compared

| Name | Engine (everything but `tools/`) | `tools/` |
| --- | --- | --- |
| `v011` | `9fefedf` (tag `v0.1.1`) | that of tag `v0.1.2` |
| `final` | `fd45d45` (tag `v0.1.2`) | that of tag `v0.1.2` |
| `leveldb` | LevelDB 1.23, through `final`'s binary with `--engine=leveldb` | |

These are the builds `v011`, `final` and `leveldb` of the 2026-11 session. The `tools/` of `v0.1.2` is
the `tools/` of `ae1e1d4`, which every build of 2026-11 used: its SHA-256, computed as `build.sh` computes
it, is `ca41f15c4166466c24380f8e865d28444043cbe99cd35dcc0513f9abb990f933`, the figure the 2026-11
evidence records, and the driver stops unless both builds have it. The engine of `v0.1.2` is that of
`c7af18b`, the `final` of 2026-11, except for the version in `CMakeLists.txt`; the driver checks that
too.

- **Main table.** The three builds, in both passes (block A), with `fillsync` as a single run.
- **Read rows and write rows.** The three builds in three interleaved rounds each (blocks B and W).
- **Not run.** E and E+F, the steps between the two releases: in 2026-11 they apportioned the gain among
  the three changes, and this session does not repeat that apportioning. The diagnostic rounds of block
  C. The probes of block D: they count system calls with `DYLD_INSERT_LIBRARIES` and profile with macOS
  `sample`, and a Linux port would be new instruments, not a repetition. So no figure of this session
  says why a row is what it is, beyond the counters that `shale_bench` itself writes.

## 2. Builds

**The compiler.** Ubuntu 24.04's clang 18 with libstdc++, `CC=clang-18` and `CXX=clang++-18`, for LevelDB
and for both shale builds. The M2 used Apple clang 21 with libc++; the two are compilers of the same
family at different versions, with different standard libraries. CMake is 4.4.3, the M2's version, installed
from PyPI (`uv tool install cmake==4.4.3`) for every build on the machine: the Droplet is shared with quarry's
session, whose Arrow build needs a newer CMake than Ubuntu 24.04's 3.28.3. Ninja is Ubuntu's.

**LevelDB 1.23** is built from source, because Ubuntu's package is not built with the flags of a CMake
Release build: the tag `1.23` of `https://github.com/google/leveldb`, which must be commit
`99b3c03b3284f5886f9ef9a4ef703d57373e61be`, cloned into `$WORK/leveldb-src`, configured with

```
cmake -S "$WORK/leveldb-src" -B "$WORK/leveldb-src/build" -G Ninja -DCMAKE_BUILD_TYPE=Release \
      -DBUILD_SHARED_LIBS=ON -DLEVELDB_BUILD_TESTS=OFF -DLEVELDB_BUILD_BENCHMARKS=OFF \
      -DCMAKE_INSTALL_PREFIX="$LEVELDB"
cmake --build "$WORK/leveldb-src/build" -j4 && cmake --install "$WORK/leveldb-src/build"
git -C "$WORK/leveldb-src" rev-parse HEAD > "$LEVELDB/commit"
```

with `LEVELDB=$WORK/leveldb-1.23`. On the M2, `otool -L` of Homebrew's LevelDB library named libc++ and
libSystem and nothing else, so it was linked to none of snappy, tcmalloc and crc32c. LevelDB's CMake
links each of them when it finds it, so none of their development packages is installed on this
machine, and the driver stops if the library links any of them. Compression is off in every run either
way (section 7 of the 2026-11 protocol).

**shale.** Each of `v011` and `final` is made by `build.sh <name> <engine commit> v0.1.2` (section 6): a
clean export of the engine commit into `$WORK/<name>`, its `tools/` replaced by the one exported from
`v0.1.2`, and the CMake command of the 2026-11 protocol with `-DCMAKE_PREFIX_PATH="$LEVELDB"` in place of
Homebrew's prefix, building the target `shale_bench` at `-j4`. Every build is made before the first run.

## 3. The machine

**The machine.** A DigitalOcean CPU-Optimized Droplet of size `c-4` (4 dedicated vCPUs, 8 GB of
memory) in region `sfo2`, from the image `ubuntu-24-04-x64`, created for this session and for one
session of quarry's benchmarks, and deleted after both. quarry's session runs first; this one starts after
it has ended, and no quarry process runs during it. The databases are on the Droplet's root filesystem.

**The record.** Before the first run, `record.sh` (section 6) writes the date, `lscpu`, `nproc`, the
memory, `/etc/os-release`, `uname -srm`, the filesystem and the disk that hold `$WORK`, the compiler,
CMake and Ninja versions, `ldd` of `final`'s binary and of the LevelDB library, the LevelDB commit, the
services that are running, and the first line of `/proc/stat`.

**Before the session.** The services that wake on a timer are stopped: `unattended-upgrades`, the
`apt-daily` and `apt-daily-upgrade` timers, `snapd`, `fwupd-refresh` and `motd-news`.

**The quiet check, before every run.** As in the 2026-11 protocol: the 1-minute load average is under
2.0, and no process runs whose name is one of a set of builders and installers, matched as whole names.
For Linux the set is `ninja`, `clang`, `clang++`, any name beginning `clang-`, `cmake`, `ctest`, `ld` and
any name beginning `ld.`, `gcc`, `g++`, `cc1`, `cc1plus`, `collect2`, `apt`, `apt-get`, `dpkg`, any name
beginning `unattended-upgr`, `quarry`, `uv`, and any name beginning `shale_` or `fuzz_`. The check is made
every 15 seconds and waits up to 2 hours of wall time; past that, the run is not made and the session
stops. A virtual machine has no power source to read and does not sleep, so the AC-power condition and
`caffeinate` of the M2 are dropped. Each run's record adds the first line of `/proc/stat` at its start
and its end, so that the CPU time the hypervisor took from the guest (`steal`) over the run can be worked
out.

## 4. Order and commands

The session runs the checks of `driver.sh`, then **M**, then A, B and W in that order, then the check
that the first-pass databases did not change. Every command, its JSON path apart, is that of section 9.5
of the 2026-11 protocol, and every run goes through `measure.sh`.

- **Paths.** `2026-11-m2` becomes `2026-12-linux-c4` in every JSON path: for example
  `docs/benchmarks/2026-12-linux-c4-final.json`, `docs/benchmarks/2026-12-linux-c4-reads/v011-first-2.json`
  and `docs/benchmarks/2026-12-linux-c4-masters/shale-open.json`.
- **Copies, not clones.** Where the 2026-11 session made an APFS clone of a first-pass database
  (`cp -c -R`), this one makes a copy (`cp -R`): the root filesystem is ext4, which has no clones. Every
  file of the copy is then read once before the quiet check, as in 2026-11.
- **The order of builds in a round** is that of section 4 of the 2026-11 protocol with `e` and `ef` taken
  out:

  | Round | Order |
  | --- | --- |
  | 1 | `v011 final leveldb` |
  | 2 | `leveldb final v011` |
  | 3 | `v011 leveldb final` |

- **A** runs the three builds in the order `v011, final, leveldb`: the writes on an empty database, then
  the first pass on a copy, then the compacted pass on a copy.
- **B** runs rounds 1 to 3, each with every build's first pass and then every build's compacted pass, in
  the round's order, on a copy.
- **W** runs rounds 1 to 3 of `fillseq,fillrandom,overwrite`, in the round's order, on an empty database.

A run that fails is run again once, and both are recorded; a second failure, a quiet check that times
out, a database that cannot be made, or a first-pass database that changed stops the session.

**The evidence.** `docs/benchmarks/2026-12-linux-c4-evidence.txt` holds, in this order: the record of
section 3; `$WORK/builds.txt`; the LevelDB build's commit and the lines of its configuration that say
which libraries it found; the run records that `measure.sh` and the driver wrote; and the driver's log.

## 5. What is reported

Sections 6 and 9.6 of the 2026-11 protocol hold unchanged: the main table of each run's medians, the
median of the three rounds' medians as the figure to quote, "interleave", "moved" (all three rounds on
one side and at least 3% apart), "level with LevelDB" (the rounds interleave and the ratio is within 0.95
to 1.05), the trees each read row read and left, both figures of every write row, "two levels", and no
run dropped. The tables are made with `table.py` of section 9.9 of the 2026-11 protocol, unchanged.

- **Because.** No probe runs, so every "because" cites a counter in the JSON files (compactions, bytes,
  the trees, the wait for the background) or says "not examined".
- **The other machine.** The figures of this session are not set beside those of the M2 as one result.
  Each session's ratios (0.1.2 over v0.1.1, and 0.1.2 over LevelDB) are comparisons made inside that
  session, and the two sessions' ratios may be listed side by side, each labelled with its machine. No
  claim rests on a difference between one machine's ops/s and the other's.
- **One session.** How much a second session on another Droplet of the same size would differ is not
  measured.

## 6. Appendix: the scripts

These are the scripts the session runs. The driver checks, before anything else, that each is the text
below, and that `$WORK/table.py` is the `table.py` of section 9.9 of the 2026-11 protocol.

#### `measure.sh`

```
#!/usr/bin/env bash
# measure.sh <label> <argument>...
# The measure.sh of section 9.9 of the 2026-11 protocol, for Linux. Makes the database, waits for the
# machine to be quiet, then runs one command and appends the record of the run to $EVIDENCE. $BENCH is
# the command (shale_bench), $DB the database directory, $WORK the scratch directory. $DB is made empty,
# or, if $DB_FROM is set, a copy of the directory $DB_FROM (cp -R: ext4 has no clones), so that the run
# reads the files of that database and none of another run's; every file of the copy is then read once,
# so that its blocks are in the operating system's cache when the run starts. All of that is done
# before the quiet check, so that the check waits for the machine to be quiet after it. Paths under
# $WORK and $DB are written to the record as $WORK and $DB. Standard output and standard error are kept
# in $WORK/logs (never in the repository), and a non-empty standard error is named in the record. Exit
# status: the run's, 3 if the machine was not quiet within two hours of wall time, or 4 if the database
# could not be made as asked (the run is not made).
set -uo pipefail
: "${BENCH:?}" "${DB:?}" "${EVIDENCE:?}" "${WORK:?}"
label=$1; shift
in_work() { local s=$*; echo "${s//"$WORK"/\$WORK}"; }
rm -rf "$DB"
if [ -n "${DB_FROM:-}" ]; then
  made="a copy of $(in_work "$DB_FROM") (cp -R), every file read once before the quiet check"
  if ! mkdir -p "$(dirname "$DB")" || ! cp -R "$DB_FROM" "$DB"; then
    echo "$label: the copy of $(in_work "$DB_FROM") could not be made at $(in_work "$DB")" | tee -a "$EVIDENCE" >&2
    exit 4
  fi
  if ! find "$DB" -type f -exec cat {} + > /dev/null; then
    echo "$label: the files of the copy at $(in_work "$DB") could not be read" | tee -a "$EVIDENCE" >&2
    exit 4
  fi
else
  made="empty"
  mkdir -p "$DB"
fi
names='^(ninja|clang|clang\+\+|clang-.*|cmake|ctest|ld|ld\..*|gcc|g\+\+|cc1|cc1plus|collect2|apt|apt-get|dpkg|unattended-upgr.*|quarry|uv|shale_.*|fuzz_.*)$'
busy='process named ninja, clang, cmake, ctest, ld, ld.*, gcc, g++, cc1, cc1plus, collect2, apt, apt-get, dpkg, unattended-upgr*, quarry, uv, shale_* or fuzz_*'
limit=7200 poll=15 begin=$(date +%s)
while :; do
  load=$(awk '{print $1}' /proc/loadavg)
  procs=$(ps -eo comm= | grep -E "$names" || true)
  waited=$(($(date +%s) - begin))
  if awk -v l="$load" 'BEGIN{exit !(l < 2.0)}' && [ -z "$procs" ]; then break; fi
  if [ "$waited" -ge "$limit" ]; then
    echo "$label: not quiet after $waited s: load $load, processes '${procs//$'\n'/ }'" | tee -a "$EVIDENCE" >&2
    exit 3
  fi
  sleep "$poll"
done
base="$WORK/logs/${label//[^A-Za-z0-9._-]/_}"
errfile="$base.stderr" outfile="$base.stdout"
for a in "$@"; do case "$a" in --json=*) mkdir -p "$(dirname "${a#--json=}")";; esac; done
mkdir -p "$WORK/logs"
shown() { local s=$*; s=${s//"$DB"/\$DB}; s=${s//"$WORK"/\$WORK}; echo "$s"; }
{
  echo "$label"
  echo "  quiet: load average (1 min) $load, no $busy, waited $waited s"
  echo "  start: $(date '+%Y-%m-%d %H:%M:%S %z')"
  echo "  uptime at start: $(uptime)"
  echo "  cpu at start: $(head -n 1 /proc/stat)"
  echo "  database: \$DB is $(in_work "$DB"), $made"
  echo "  command: $(shown "$BENCH $*")"
  echo "  standard output kept in: $(shown "$outfile")"
} >> "$EVIDENCE"
"$BENCH" "$@" > "$outfile.run" 2> "$errfile.run"
status=$?
{
  echo "  exit status: $status"
  if [ -s "$errfile.run" ]; then
    echo "  standard error kept in: $(shown "$errfile")"
    echo "  last line of standard error: $(shown "$(tail -n 1 "$errfile.run")")"
  fi
  echo "  end: $(date '+%Y-%m-%d %H:%M:%S %z')"
  echo "  uptime at end: $(uptime)"
  echo "  cpu at end: $(head -n 1 /proc/stat)"
  echo
} >> "$EVIDENCE"
cat "$outfile.run" >> "$outfile"; cat "$outfile.run"
if [ -s "$errfile.run" ]; then cat "$errfile.run" >> "$errfile"; cat "$errfile.run" >&2; fi
rm -f "$errfile.run" "$outfile.run"
exit "$status"
```

#### `build.sh`

```
#!/usr/bin/env bash
# build.sh <name> <engine rev> <tools rev>: the build.sh of section 9.9 of the 2026-11 protocol, for
# Linux. Exports <engine rev> into $WORK/<name>, replaces its tools/ with the tools/ of <tools rev>, and
# builds shale_bench in Release at -j4 with $CC and $CXX, against the LevelDB installed at $LEVELDB. It
# appends to $WORK/builds.txt the name, the two commits, the SHA-256 of the build's tools/ (the SHA-256
# of the sorted list of its files' SHA-256), the LevelDB that CMake found, and the time. $REPO is the
# repository checkout. Refuses a <name> that is already there.
set -euo pipefail
: "${WORK:?}" "${REPO:?}" "${LEVELDB:?}" "${CC:?}" "${CXX:?}"
name=$1 engine=$2 tools=$3
dir="$WORK/$name"
if [ -e "$dir" ]; then
  echo "build.sh: $dir is already there" >&2
  exit 2
fi
mkdir -p "$dir"
git -C "$REPO" archive "$engine" | tar -x -C "$dir"
rm -rf "$dir/tools"
git -C "$REPO" archive "$tools" tools | tar -x -C "$dir"
start=$(date +%s)
cmake -S "$dir" -B "$dir/build" -G Ninja -DCMAKE_BUILD_TYPE=Release -DSHALE_BUILD_BENCH=ON \
  -DSHALE_BUILD_TESTS=OFF -DCMAKE_PREFIX_PATH="$LEVELDB" > "$WORK/$name.cfg.log" 2>&1
cmake --build "$dir/build" --target shale_bench -j4 > "$WORK/$name.build.log" 2>&1
digest=$(cd "$dir" && find tools -type f | LC_ALL=C sort | xargs sha256sum | sha256sum | cut -d' ' -f1)
leveldb=$(grep -o 'found leveldb [0-9.]*' "$WORK/$name.cfg.log" || echo "no leveldb found")
echo "$name engine $(git -C "$REPO" rev-parse "$engine^{commit}") tools $(git -C "$REPO" rev-parse "$tools^{commit}") tools-sha256 $digest $leveldb built in $(($(date +%s) - start)) s" >> "$WORK/builds.txt"
```

#### `record.sh`

```
#!/usr/bin/env bash
# record.sh: writes the record of section 3 to standard output. $WORK is the scratch directory, $LEVELDB
# the LevelDB install, $CC and $CXX the compilers. Paths under $WORK are written as $WORK.
set -uo pipefail
: "${WORK:?}" "${LEVELDB:?}" "${CC:?}" "${CXX:?}"
{
  echo "== date"; date -u '+%Y-%m-%d %H:%M:%S UTC'
  echo "== lscpu"; lscpu
  echo "== nproc"; nproc
  echo "== memory"; grep -E '^(MemTotal|SwapTotal):' /proc/meminfo
  echo "== /etc/os-release"; cat /etc/os-release
  echo "== uname -srm"; uname -srm
  echo "== the filesystem of \$WORK"; findmnt -T "$WORK"; df -h "$WORK"
  echo "== disks"; lsblk -o NAME,SIZE,TYPE,ROTA,MODEL,MOUNTPOINT
  echo "== compilers"; "$CC" --version; "$CXX" --version
  echo "== cmake"; cmake --version
  echo "== ninja"; ninja --version
  echo "== LevelDB"; echo "commit $(cat "$LEVELDB/commit")"; ldd "$LEVELDB"/lib/libleveldb.so
  echo "== shale_bench (final)"; ldd "$WORK/final/build/tools/shale_bench"
  echo "== services running"; systemctl list-units --type=service --state=running --no-pager --plain --no-legend
  echo "== timers"; systemctl list-timers --all --no-pager --plain --no-legend
  echo "== /proc/stat"; head -n 1 /proc/stat
} 2>&1 | sed "s#$WORK#\$WORK#g"
```

#### `driver.sh`

```
#!/usr/bin/env bash
# Runs the session of this protocol: the checks, the two first-pass databases, then blocks A, B and W,
# each run through measure.sh, then the check that the first-pass databases did not change. Run from
# the root of the repository checkout. Always ends: it writes $WORK/driver.done on exit.
set -uo pipefail
: "${WORK:?}" "${LEVELDB:?}"
export WORK DB=${DB:-$WORK/db} EVIDENCE=${EVIDENCE:-$WORK/evidence-runs.txt}
MEASURE=${MEASURE:-$WORK/measure.sh} NUM=${NUM:-1000000} R=${R:-docs/benchmarks} P=2026-12-linux-c4
log=$WORK/driver.log
rm -f "$WORK/driver.done"
trap 'echo "$(date +%H:%M:%S) driver exit" >> "$log"; touch "$WORK/driver.done"' EXIT
say() { echo "$(date +%H:%M:%S) $*" >> "$log"; }
stop() { say "STOP: $1"; echo "STOP: $1" >> "$EVIDENCE"; exit "$2"; }
ALL="v011 final leveldb"
order() { case $1 in 1) echo "v011 final leveldb";; 2) echo "leveldb final v011";; 3) echo "v011 leveldb final";; esac; }
bin() { echo "$WORK/$([ "$1" = leveldb ] && echo final || echo "$1")/build/tools/shale_bench"; }
eng() { [ "$1" = leveldb ] && echo --engine=leveldb || echo --engine=shale; }
# The first-pass database that a build reads: LevelDB's for leveldb, shale's for every shale build.
master() { [ "$1" = leveldb ] && echo "$WORK/master-leveldb" || echo "$WORK/master-shale"; }
tools_digest() { (cd "$1" && find tools -type f | LC_ALL=C sort | xargs sha256sum | sha256sum | cut -d' ' -f1); }

say "checks"
# 1. The checkout is clean, every script the session runs is the text of section 6 of this protocol,
#    and table.py is the text of section 9.9 of the 2026-11 protocol.
[ -z "$(git status --porcelain)" ] || stop "the checkout has changes" 6
protocol=$R/$P-protocol.md
text_of() { awk -v h="#### \`$2\`" '$0 == h { p = 1; next } p && /^```/ { if (++c == 2) exit; next } p && c == 1' "$1"; }
pinned() {
  local doc=$1 name=$2 file=$3 text
  text=$(text_of "$doc" "$name")
  [ -n "$text" ] || stop "no $name in $doc" 6
  [ -f "$file" ] && [ "$text" = "$(cat "$file")" ] || stop "the $name given is not the $name of $doc" 6
}
pinned "$protocol" measure.sh "$MEASURE"
pinned "$protocol" driver.sh "${BASH_SOURCE[0]}"
pinned "$protocol" build.sh "$WORK/build.sh"
pinned "$protocol" record.sh "$WORK/record.sh"
pinned "$R/2026-11-m2-protocol.md" table.py "$WORK/table.py"
# 2. The engine of v0.1.2 is that of c7af18b but for its version, and its tools/ that of ae1e1d4. The
#    two builds are the engine commits of section 1, each with the tools/ of v0.1.2, as builds.txt
#    records them, with LevelDB found, and the SHA-256 of their tools/ is the one of 2026-11.
git diff --quiet c7af18b v0.1.2 -- src include CMakePresets.json || stop "the engine of v0.1.2 is not c7af18b's" 6
[ "$(git diff -U0 c7af18b v0.1.2 -- CMakeLists.txt | grep -E '^[-+] ')" = "$(printf -- '-  VERSION 0.1.1\n+  VERSION 0.1.2')" ] ||
  stop "CMakeLists.txt of v0.1.2 differs from c7af18b's by more than the version" 6
git diff --quiet ae1e1d4 v0.1.2 -- tools || stop "the tools/ of v0.1.2 is not that of ae1e1d4" 6
for n in v011 final; do
  case $n in v011) engine=9fefedf ;; final) engine=v0.1.2 ;; esac
  engine=$(git rev-parse "$engine^{commit}")
  d=$(tools_digest "$WORK/$n")
  rec=$(grep "^$n engine " "$WORK/builds.txt" | tail -1)
  [ "$(echo "$rec" | awk '{print $3}')" = "$engine" ] || stop "build $n was not made from the engine commit $engine" 6
  tools_rev=$(echo "$rec" | awk '{print $5}')
  [ -n "$tools_rev" ] && [ "$(git rev-parse "$tools_rev:tools")" = "$(git rev-parse v0.1.2:tools)" ] || stop "build $n was not made with the tools/ of v0.1.2" 6
  case "$rec" in *"tools-sha256 $d found leveldb"*) ;; *) stop "build $n: tools/ $d, or its LevelDB, is not what builds.txt records" 6;; esac
  [ "$d" = ca41f15c4166466c24380f8e865d28444043cbe99cd35dcc0513f9abb990f933 ] || stop "build $n: tools/ $d is not that of 2026-11" 6
done
# 3. LevelDB is the tag 1.23, final's binary links the library at $LEVELDB, and the library links none
#    of snappy, tcmalloc and crc32c.
[ "$(cat "$LEVELDB/commit")" = 99b3c03b3284f5886f9ef9a4ef703d57373e61be ] || stop "LevelDB is not the commit of the tag 1.23" 6
lib=$(ldd "$(bin final)" | awk '/libleveldb/ {print $3}')
case "$lib" in "$LEVELDB"/*) ;; *) stop "final's shale_bench links '$lib', not the LevelDB at \$LEVELDB" 6;; esac
if ldd "$lib" | grep -E -q 'snappy|tcmalloc|crc32c'; then stop "the LevelDB library links snappy, tcmalloc or crc32c" 6; fi
{
  echo "checks, all passed:"
  echo "  the checkout: $(git rev-parse HEAD), clean"
  echo "  the scripts, each the text of its protocol (SHA-256):"
  for f in "$MEASURE" "${BASH_SOURCE[0]}" "$WORK/build.sh" "$WORK/record.sh" "$WORK/table.py"; do
    echo "    $(sha256sum < "$f" | cut -d' ' -f1)  $(basename "$f")"
  done
  echo "  the builds: v011 9fefedf, final $(git rev-parse --short 'v0.1.2^{commit}') (v0.1.2), each with the tools/ of v0.1.2 (SHA-256 ca41f15c4166466c24380f8e865d28444043cbe99cd35dcc0513f9abb990f933, that of 2026-11), LevelDB found"
  echo "  LevelDB: commit $(cat "$LEVELDB/commit") (tag 1.23), $(echo "$lib" | sed "s#$WORK#\$WORK#"), which links: $(ldd "$lib" | awk '{print $1}' | tr '\n' ' ')"
} >> "$EVIDENCE"
say "checks passed"
if [ "${CHECK_ONLY:-0}" = 1 ]; then say "CHECK_ONLY: stopped after the checks"; exit 0; fi

# run <label> <build> <database> <args...>: one run of shale_bench through measure.sh. <database> is
# "-" for an empty one, or a directory, of which measure.sh makes a copy and reads every file once
# before the quiet check. A failure is run again once; a second failure, a quiet check that timed out
# or a database that could not be made stops the driver.
run() {
  local label=$1 build=$2 from=$3; shift 3
  [ "$from" = - ] && from=""
  for attempt in 1 2; do
    say "start $label (attempt $attempt)"
    local l=$label; [ $attempt = 2 ] && l="$label (rerun)"
    DB_FROM=$from BENCH=$(bin "$build") bash "$MEASURE" "$l" "$@"
    local rc=$?
    say "end $label rc=$rc"
    [ $rc = 0 ] && return 0
    [ $rc = 3 ] && stop "quiet check timed out" 3
    [ $rc = 4 ] && stop "the database could not be made" 4
  done
  stop "$label failed twice" 1
}
READS=readrandom,readmissing,readseq,seekrandom

say "M: the first-pass databases"
for e in shale leveldb; do
  b=$([ $e = leveldb ] && echo leveldb || echo final)
  made=$WORK/master-$e-made m=$WORK/master-$e
  DB=$made run "M write $e" $b - $(eng $b) --benchmarks=fillrandom,overwrite --num=$NUM --repeat=1 --db=$made --json=$R/$P-masters/$e-write.json
  DB=$m run "M open $e" $b "$made" $(eng $b) --existing_db=overwrite --benchmarks=readseq --num=$NUM --repeat=1 --db=$m --json=$R/$P-masters/$e-open.json
  (cd "$m" && find . -type f | LC_ALL=C sort | xargs sha256sum) > "$m.sha256"
  {
    echo "M record $e"
    echo "  made by: $(bin $b | sed "s#$WORK#\$WORK#") $(eng $b)"
    echo "  files per level: $(python3 -I -c 'import json,sys; d=json.load(open(sys.argv[1])); print("/".join(map(str, d["results"][0]["after"]["files_per_level"])))' "$R/$P-masters/$e-open.json") (the tree that readseq left, settled)"
    echo "  checksums (sha256sum, kept in \$WORK/master-$e.sha256):"
    sed 's/^/    /' "$m.sha256"
    echo
  } >> "$EVIDENCE"
  say "master $e recorded"
done

say "A writes"
for b in $ALL; do run "A writes $b" $b - $(eng $b) --benchmarks=fillseq,fillrandom,fillsync,overwrite --num=$NUM --repeat=3 --db=$DB --json=$R/$P-$b-writes.json; done
say "A first pass"
for b in $ALL; do run "A first $b" $b "$(master $b)" $(eng $b) --existing_db=overwrite --benchmarks=$READS --num=$NUM --repeat=3 --db=$DB --json=$R/$P-$b.json; done
say "A compacted pass"
for b in $ALL; do run "A compacted $b" $b "$(master $b)" $(eng $b) --existing_db=overwrite --benchmarks=$READS --num=$NUM --repeat=3 --db=$DB --json=$R/$P-$b-compacted.json --compact_before_reads; done
say "B"
for r in 1 2 3; do
  for b in $(order $r); do run "B first r$r $b" $b "$(master $b)" $(eng $b) --existing_db=overwrite --benchmarks=$READS --num=$NUM --repeat=3 --db=$DB --json=$R/$P-reads/$b-first-$r.json; done
  for b in $(order $r); do run "B compacted r$r $b" $b "$(master $b)" $(eng $b) --existing_db=overwrite --benchmarks=$READS --num=$NUM --repeat=3 --db=$DB --json=$R/$P-reads/$b-compacted-$r.json --compact_before_reads; done
done
say "W"
for r in 1 2 3; do
  for b in $(order $r); do run "W r$r $b" $b - $(eng $b) --benchmarks=fillseq,fillrandom,overwrite --num=$NUM --repeat=3 --db=$DB --json=$R/$P-writes/$b-$r.json; done
done
say "check of the first-pass databases"
for e in shale leveldb; do
  if (cd "$WORK/master-$e" && find . -type f | LC_ALL=C sort | xargs sha256sum) | cmp -s - "$WORK/master-$e.sha256"; then
    echo "M check $e: every file as recorded" >> "$EVIDENCE"; say "master $e unchanged"
  else
    echo "M check $e: CHANGED since it was recorded" >> "$EVIDENCE"; stop "master $e CHANGED" 5
  fi
done
say "ALL DONE"
```
