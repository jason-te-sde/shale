# shale

[![CI](https://github.com/jason-te-sde/shale/actions/workflows/ci.yml/badge.svg)](https://github.com/jason-te-sde/shale/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

shale is an embedded key-value store for C++20, built as an LSM tree in the shape of LevelDB. Keys
and values are byte strings kept sorted by key, and the API has `Put`, `Get`, `Delete`, atomic
batches, ordered iterators and snapshots. It has no third-party runtime dependency and runs on Linux
and macOS.

A deterministic simulator runs the real engine over a filesystem that can lose power, fail calls and
flip bits, and checks the database against a reference model after every step. A whole run, compaction
timing included, is a function of one seed, so every failure it finds can be replayed.

## Features

- Write-ahead log, memtable, and sorted tables in seven levels with leveled compaction
- Atomic write batches, ordered iterators and snapshots
- Bloom filters, a block cache and a table cache
- Checksums on every log record, table block and `CURRENT` file; synced writes by default
- Recovery that tells a torn tail from damage, and sets aside logs it cannot replay instead of deleting them
- `shalectl` to read, write, verify and dump tables, logs and MANIFESTs
- No exceptions: every operation that can fail returns a `[[nodiscard]]` `shale::Status`

## Getting started

Building needs CMake 3.25 or newer, Ninja, and GCC 13, Clang 17 or Apple Clang 15 or newer. The
library installs as a CMake package:

```
cmake --preset release && cmake --build --preset release
cmake --install build/release --prefix ~/shale
```

A project that uses it needs these three lines, configured with `-DCMAKE_PREFIX_PATH=~/shale`:

<!-- example:quickstart_cmake -->
```cmake
find_package(shale 0.1 REQUIRED)
add_executable(quickstart quickstart.cc)
target_link_libraries(quickstart PRIVATE shale::shale)
```

[`examples/quickstart.cc`](examples/quickstart.cc), which CI builds against an installed copy and runs:

<!-- example:quickstart -->
```cpp
#include <iostream>
#include <memory>
#include <string>

#include "shale/db.h"

int main() {
  shale::Options options;
  options.create_if_missing = true;
  std::unique_ptr<shale::DB> db;
  shale::Status s = shale::DB::Open(options, "/tmp/shale-quickstart", &db);
  std::string value;
  if (s.ok()) s = db->Put(shale::WriteOptions(), "greeting", "hello");
  if (s.ok()) s = db->Get(shale::ReadOptions(), "greeting", &value);
  std::cout << (s.ok() ? value : s.ToString()) << '\n';
  return s.ok() ? 0 : 1;
}
```

[`examples/basic.cc`](examples/basic.cc) shows batches, an iterator and a snapshot.
[`docs/operations.md`](docs/operations.md#shalectl) shows `shalectl`. To run the tests:

```
cmake --preset dev && cmake --build --preset dev
ctest --preset dev
```

## Durability

<!-- table:contract -->
| | The promise |
| --- | --- |
| D1 | With `sync = true`, the default, a `Write` that returns OK is present after a crash of the process and after a loss of power (assuming the device honours `fsync`; macOS uses `F_FULLFSYNC`). |
| D2 | With `sync = false`, an OK write survives a crash of the process; after a power loss the state is the state after some prefix of the acknowledged writes that includes everything up to the last synced write. No holes. |
| D3 | A `WriteBatch` is entirely visible or entirely invisible after any crash. |
| D4 | A read returns the right value or an error, never a wrong value, even after a bit flips on disk (with `verify_checksums`, the default). |
| D5 | After a background I/O error every write returns that error until the database is reopened. Reads keep working. |
| D6 | An open tolerates three traces of a crash, whatever `paranoid_checks` says. In the logs and the MANIFEST: a record cut off by the end of a file, and zeros from a record boundary to the end of the file. In the logs: a gap in the sequence numbers at the start of a log, after which that log and the later ones are set aside as `.dropped` files, never deleted except by `DestroyDB()`. None drops a write that was acknowledged as synced. Any other defect fails `Open` by default, including a garbage tail, zeros followed by any other byte, and zeros inside a record that the file holds in full. |
| D7 | One `DB` per directory at a time, enforced with `flock`. |
<!-- /table:contract -->

`sync = true` is the default, unlike LevelDB and RocksDB. [ADR 0004](docs/design/0004-durability.md)
gives the order of syncs behind each promise and the tests that check it.

## Performance

shale 0.1.2 throughput divided by LevelDB 1.23's, so above 1 means shale is faster. Both engines ran
the same `shale_bench` workloads (1,000,000 keys of 16 bytes, values of 100 bytes); each figure is the
median of three interleaved rounds, and reads are on a database that was not compacted first.

| Workload | Apple M2, macOS | Linux x86, 4 vCPUs |
| --- | ---: | ---: |
| fillseq | 0.97 | 0.96 |
| fillrandom | 0.98 | 0.93 |
| overwrite | 0.81 | 0.62 |
| readrandom | 0.74 | 0.47 |
| readmissing | 2.06 | 1.10 |
| readseq | 0.68 | 0.42 |
| seekrandom | 0.52 | 0.23 |

The M2 session ran on 2026-11-23; the Linux session ran on 2026-12-12 on a DigitalOcean `c-4` (Xeon
Platinum 8168, Ubuntu 24.04, clang 18, ext4). Against the previous release, v0.1.1, 0.1.2 reads
`readseq` 1.97 times as fast on the M2 and 1.71 times on Linux.
[`docs/benchmarks.md`](docs/benchmarks.md) has the method, every run and the compacted figures.

## Documentation

- [Architecture](docs/architecture.md): the layers, and every path (write, read, flush, compaction, recovery) step by step
- [File format](docs/format.md): every byte on disk, held to the code by a test
- [Operations](docs/operations.md): what each error means and what to do, tuning, backup, `shalectl`
- [Testing](docs/testing.md): the test layers, reproducing a seed, bugs found, what is not covered
- [Benchmarks](docs/benchmarks.md): how the numbers were measured
- [Design records](docs/design/): context, decision, costs and rejected alternatives
- [Changelog](CHANGELOG.md), [contributing](CONTRIBUTING.md), [security](SECURITY.md), [releasing](RELEASING.md)

## Limitations

- No compression, reverse iteration, custom comparators, transactions or column families
  ([ADR 0007](docs/design/0007-scope.md)).
- One background thread does all flushes and compactions.
- A library only: one process per database, no server and no replication.
- Slower than LevelDB on random reads, scans and seeks, and on Linux x86 on writes as well.
- Tested on ext4 and APFS, on x86-64 Linux and arm64 macOS only.

## License

MIT
