# loc

`loc` is a header-only C++20 library that resolves which rank hosts a migratable
entity. `loc::Coordinator<EntityID, Comm>` tracks registration and migration
through an injected backend that satisfies `loc::Communicator`. The embedding
runtime sends entity messages and drives communication progress. See the
[overview](docs/md/overview.md) and [architecture](docs/md/architecture.md).

## How to work

- Check `git status --short` and trace the affected code through its callers and
  tests before editing. Reuse existing helpers, fix the root cause, and keep the
  change focused. Clarify ambiguity that affects behavior, compatibility, or scope.
- Match nearby C++ style. Prefer clear names and direct control flow. Keep
  inline comments brief and explain non-obvious constraints.
- Add a focused regression test when existing coverage misses the behavior.
  Reuse `tests/parallel_harness.h` for MPI coordinator tests.

## Contracts and layout

- `src/loc/coordinator.h` and `coordinator.impl.h` define the resolver protocol.
  Keep the home rank's directory authoritative and other ranks' cached entries
  evictable. Preserve pending lookups before registration and refresh prior
  requesters after migration. Local hits can invoke callbacks immediately.
- Coordinator registration is collective. All ranks construct coordinators in
  the same order, and the communicator must outlive the coordinator.
- Preserve `<loc/...>` headers and the `loc::loc` CMake target. Keep the public
  headers backend-neutral so `add_subdirectory` consumers can supply their own
  communicator without linking `comm` or MPI.
- Keep one compiled `fmt` provider across the CMake hierarchy. Reuse a parent
  `fmt::fmt` only when `cmake/setup_fmt.cmake` verifies the version matches.
  See [lib/UPDATE.md](lib/UPDATE.md) for vendored updates.
- Unit tests for the cache, lookup, and records live in `tests/`. The standalone
  usage example is `examples/resolve.cc`.

## Commands and verification

Run from the repository root. The standalone build needs CMake 3.23 or newer,
a C++20 compiler, MPI, and an installed `comm` package. CMake fetches GoogleTest
if a local package is unavailable. See [README.md](README.md) for setup.

```sh
cmake -S . -B build/agent -DCMAKE_PREFIX_PATH=/path/to/comm/install/cmake
cmake --build build/agent --parallel
ctest --test-dir build/agent --output-on-failure
```

The standalone CTest suite includes a two-rank MPI run (`loc_tests_mpi`) when
an MPI launcher is available. Run it for resolver protocol changes. For public
header or CMake changes, also verify the embedded build without `comm` or MPI.

```sh
cmake -S tests/tpl -B build/agent-tpl
cmake --build build/agent-tpl --parallel
ctest --test-dir build/agent-tpl --output-on-failure
```

Use `ci/build_cpp.sh` and `ci/test_cpp.sh` to reproduce CI locally. Keep
`LOC_BUILD_DOCS=0` for local CI checks because the docs path can publish to
GitHub. Review the diff, run `git diff --check`, and report what you verified.

## Git and PRs

- Stage, commit, push, or open a PR only when requested. Preserve unrelated
  staged and unstaged work.
- For issue work, use the existing `<issue>-<slug>` branch convention and keep
  the issue number consistent in the branch, PR title, and `Fixes #<issue>`
  line in the PR body. Sign commits and use `#<issue>: <summary>` for non-merge
  commits. See the [PR checks](.github/workflows/README.md).
