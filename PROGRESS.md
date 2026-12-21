# Progress on the futex (branch `futex`)

This file is for someone who continues the work with no memory of the session that wrote it. `FUTEX.md` is the write-up. One session, 2026-12-20, started 16:27 PST with a budget of 6 hours.

## State

Done and checked (the last full check is `futex-trial/final_check.log` in the MHS repository):

| What | Target | Build | Runs |
|---|---|---|---|
| std with `sync::futex` public | `@rattle//library/std` (in the fork: `//library/std`) | exit 0 | |
| A partial wait on a counter | `@rattle//tests/programs/futex/wait:futex_wait` | exit 0 | 30 of 30 returned 0 |
| A wait with a time limit, total | `@rattle//tests/programs/futex/timed:futex_timed` | exit 0 | 30 of 30 |
| A promised wake, total | `@rattle//tests/programs/futex/promised:futex_promised` | exit 0 | 30 of 30 |
| The MHS slot with a sleeping reader | `//slotw:slotw`, `//slotwt:slotwt`, `//slotwp:slotwp` in `futex-trial` | exit 0 | 30 of 30 each |
| Seeded edits | `futex-trial/seeds.sh` | see `futex-trial/seeds.log` | |

No crate has `proved = False`, a new `unproved` entry or `axioms`. No contract was weakened: the four functions made public keep the clauses that they had.

Not done, in the order I would take them (`FUTEX.md`, "What a fuller futex would need"):

1. `wait` and `wake` in `core::operations`, and a proof by hand through them in a program's own crate. I read the rules and the lemmas that such a proof needs, and wrote nothing.
2. A counter with a promised wake at every change.
3. A wait on half of a 64-bit atomic. Read on 2026-12-21: the machine model calls it a data race (`FUTEX.md`, "Why half of a 64-bit atomic cannot be waited on"), so it is not a library change.
4. Anything across processes.

Not tried at all: taking the `futex` system call off `left_out` (`FUTEX.md` says why), and rebuilding the compiler (nothing needed it).

## Where things are

| Thing | Place |
|---|---|
| The fork | `github.com/boazmohar/rattle`, branch `futex`. Its default branch is unchanged (`main`). No pull request and no issue was opened anywhere. |
| The clone, the one source of truth | on the Mac, `/Users/boazmohar/repos/mhs/rattle-mhs/vm/rattle-futex` |
| The build copy | in the container, `/work/rattle-futex` (no `.git`, no `antt/mathlib`), with the compiler copied from `/work/rattle/rattle/build/rattle` |
| The Bazel module that builds everything | `/Users/boazmohar/repos/mhs/rattle-mhs/futex-trial` (its `MODULE.bazel` names `/work/rattle-futex/rattle`). It is not committed to the MHS repository. |
| Bazel's outputs and cache | on the Mac's disk: `rattle-mhs/vm/bazel-root-futex` (about 7 GiB) and `rattle-mhs/vm/bazel-disk-cache-futex` |

`/work/rattle` was never edited or built in.

## How to build

Everything runs through `vm/cx.sh`, from the Mac:

    CX=/Users/boazmohar/repos/mhs/rattle-mhs/vm/cx.sh
    T=/Users/boazmohar/repos/mhs/rattle-mhs/futex-trial
    $CX $T './sync.sh'                                          # copy the clone to /work/rattle-futex, compare checksums
    $CX $T 'bazel build --jobs=6 @rattle//library/core'         # first time only: about 7 minutes
    $CX $T 'bazel build --jobs=6 @rattle//library/std'          # proves std with the public futex: about 6 to 10 minutes
    $CX $T './b.sh @rattle//tests/programs/futex/wait:futex_wait'
    $CX $T './b.sh //slotw:slotw && bazel-bin/slotw/slotw; echo $?'
    cd $T && ./final_check.sh                                   # everything, with 30 runs of each program and every seeded edit: about 40 minutes

The fork's own programs are built from the trial's module as `@rattle//...` targets, so that there is one Bazel output tree and not two. Inside the fork they are `//tests/programs/futex/...`, and `program_test` also gives each a test `NAME_test` that I did not run.

`b.sh` runs `sync.sh` first, so a build never sees a stale copy of the fork. `seed.py` waits until the container sees the edited file.

## Things that went wrong, so that they do not again

1. **The container's disk is nearly full** (193 GiB, under 7 GiB free at the start, most of it other sessions' Bazel output trees). A first build with Bazel's outputs on that disk filled it to 33 MiB free within ten minutes: proving `core` and `std` writes about 6 GiB. I stopped my own Bazel server and removed my own output tree (`/root/.cache/bazel/_bazel_root/6184c0f38d7e18c7d8201d94b099e187`, the one whose `DO_NOT_BUILD_HERE` named `futex-trial`), and moved outputs and cache to the Mac's disk through the mount (`startup --output_user_root=..` and `--disk_cache=..` in `futex-trial/.bazelrc`). Nothing of another session's was removed. Builds through the mount were not noticeably slower.
2. **Proving `core` and `std` at once ran out of memory**: the theorem check of `core` was killed while that of `std` ran (each uses 12 threads and several GiB; another session was building too). Build `core` first, then `std`, with `--jobs=6`.
3. **`main` takes only `ensures` and `always` clauses.** A partial `main` that never panics is `#[never_panics]`, not `panics_only_if { ⊥ }`. Its verdict then has `total = none` and `detaches = true`, which `proofs/Guarantee.antt` pins.
4. **`#[total]` and `panics_only_if` on one function is an error** ("this says twice when it ends, or when it may panic"). Two seeded edits were first refused for that reason and not for the one meant; they were rewritten.
5. **A `loop` is named after the first variable of its first `if`,** as in `loop-given` and `loop-is_set`. A seeded edit that removes that `if` renames the loop, and is then refused for the wrong reason.

## What the first proof attempt of each thing took

Every program built at the first or second try. The library change needed no new proof: the four functions were proved already, and only the module of their contracts' names changed. The slot trial needed no change to the slot's specs or to its proofs by hand.

## 2026-12-21: used by the MHS core

A second session built `final-futex/` in the MHS repository against this branch as it is (no change to `rattle/`): the merged MHS core with a crate `waits` (a wake word, writes and pushes that wake, reads, cursor steps and claims that sleep), and three programs (`p1w` total with time limits, `p1wait` partial with the plain wait, `p1promise` total with a promised wake). Its `README.md` has what is proved. The only commit of that session here is to `FUTEX.md` and this file.
