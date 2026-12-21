# Progress on the futex (branch `futex`)

This file is for someone who continues the work with no memory of the session that wrote it. `FUTEX.md` is the write-up. Session of 2026-12-20, started 16:27 PST, budget 6 hours.

## Where things are

| Thing | Place |
|---|---|
| The fork | `github.com/boazmohar/rattle`, branch `futex` (default branch unchanged: `main`) |
| The clone, the one source of truth | on the Mac, `/Users/boazmohar/repos/mhs/rattle-mhs/vm/rattle-futex` |
| The build copy | in the container, `/work/rattle-futex` (no `.git`, no `antt/mathlib`), with the compiler copied from `/work/rattle/rattle/build/rattle` |
| The Bazel module that builds everything | `/Users/boazmohar/repos/mhs/rattle-mhs/futex-trial` (its `MODULE.bazel` names `/work/rattle-futex/rattle`) |
| Bazel's outputs and cache | on the Mac's disk: `rattle-mhs/vm/bazel-root-futex` and `rattle-mhs/vm/bazel-disk-cache-futex` |

`/work/rattle` was never edited or built in.

## How to build

Everything runs through `vm/cx.sh`, from the Mac:

    CX=/Users/boazmohar/repos/mhs/rattle-mhs/vm/cx.sh
    T=/Users/boazmohar/repos/mhs/rattle-mhs/futex-trial
    $CX $T './sync.sh'                                          # copy the clone to /work/rattle-futex, compare checksums
    $CX $T 'bazel build --jobs=6 @rattle//library/core'         # first time only: about 7 minutes
    $CX $T 'bazel build --jobs=6 @rattle//library/std'          # proves std with the public futex: about 10 minutes
    $CX $T 'bazel build @rattle//tests/programs/futex/wait:futex_wait'
    $CX $T 'bazel build //slotw:slotw && bazel-bin/slotw/slotw; echo $?'

The fork's own programs are built from the trial's module as `@rattle//...` targets, so that there is one Bazel output tree and not two. Inside the fork they are `//tests/programs/futex/...`.

## Two things that went wrong, so that they do not again

1. **The container's disk is nearly full** (193 GiB, under 7 GiB free at the start, most of it other sessions' Bazel output trees). A first build with Bazel's outputs on that disk filled it to 33 MiB free within ten minutes: proving `core` and `std` writes about 6 GiB. I stopped my Bazel server and removed my own output tree (`/root/.cache/bazel/_bazel_root/6184c0f38d7e18c7d8201d94b099e187`, the one whose `DO_NOT_BUILD_HERE` named `futex-trial`), and moved outputs and cache to the Mac's disk through the mount (`startup --output_user_root=..` and `--disk_cache=..` in `futex-trial/.bazelrc`). Nothing of another session's was removed.
2. **Proving `core` and `std` at once ran out of memory**: the theorem check of `core` was killed while that of `std` ran (each uses 12 threads and several GiB; another session was building too). Build `core` first, then `std`, with `--jobs=6`.
