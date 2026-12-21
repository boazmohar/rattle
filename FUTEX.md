# A futex that a Rattle program can call

Branch `futex` of `github.com/boazmohar/rattle`, a fork of `anthropics/rattle` at its initial release (3237c1496). Written 2026-12-20. `PROGRESS.md` beside this file says how to continue the work.

## The answer

Yes. A Rattle program built against this branch can sleep on a 32-bit word of its own until another thread wakes it:

```rattle
use std::sync::atomic::{AtomicU32, Ordering};
use std::sync::futex;

futex::wait(&word, expected);                          // sleeps unless the word no longer holds `expected`
futex::wait_at_most(&word, expected, Duration::from_millis(100));
futex::wake_all(&word);
futex::wake_one(&word);
```

The change is in the library only. The logic and the compiler are untouched, and the compiler was not rebuilt.

What each contract says:

| Function | Contract | In words |
|---|---|---|
| `wait(word: &AtomicU32, expected: u32)` | `#[partial]`, `panics_only_if { ⊥ }`, no `ensures` | It never panics. It may never return. If it returns, nothing is known: the word may still hold `expected`, because a futex may wake for no reason. |
| `wait_at_most(word, expected, timeout: Duration)` | total (std's default), no `ensures` | It always returns. It says neither that the word changed nor that the time ran out. |
| `wake_all(word: &AtomicU32)`, `wake_one(word)` | total, no clause | It always returns. Any thread may call it at any time. It makes no wait total. |

So a caller writes the usual loop: load the word, decide from the load, wait, load again. Only a load proves anything about the word.

What is proved: `bazel build @rattle//library/std` exits 0 with these four functions public, with no `proved = False`, no axiom, and no `unproved` module beyond the five that std's `BUILD.bazel` already listed (none of them is this one). The proofs of `wait`, `wake_all` and `wake_one` are by hand, against the logic's rules for a futex (`wait_freely`, `wake_freely` and `wake_all_freely` in `rattle/logic/sep/src/Operations/Blocking.antt`). `wait_at_most` is safe code over the private `timed_wait`, whose proof by hand uses `timed_wait_rule`.

## What was there, and why a program could not reach it

Rattle already had a futex, two levels down.

- **MIR, the compiler's intermediate language, has `wait` and `wake` as operations of its own.** "Mapping pages, spawning and futexes are built in" (`rattle/logic/semantics/README.md`). The operation is `wait : Pointer → (expected : ℕ) (has_timeout : Bool) → Request` in `rattle/logic/semantics/denotation/src/Operations.antt`: "If the `u32` holds `expected`, the thread sleeps until it is woken. It may also wake up for no reason, and it must if it has a timeout."
- **The backend turns those operations into the `futex` system call.** `rattle/compiler/backend/runtime/src/futex.rt` emits `FUTEX_WAIT_PRIVATE` and `FUTEX_WAKE_PRIVATE`, and its theorem covers that code. That is why `futex` is on the list `left_out` in `rattle/logic/linux/calls/src/Calls.antt`: "The runtime or Linux makes these, for MIR's own operations. They aren't part of the trace."
- **Only the library may name the operation.** A function marked `#[intrinsic = "wait"]` is refused outside four crates: "only `core`, `alloc`, `os` and `std` can declare this" (`rattle/compiler/resolve/src/error.rt`).
- **The library kept its wrappers private.** `std::sync::futex` was `pub(crate)`. `Condvar`, `Once`, `OnceLock` and `Barrier` are built on it, and `Mutex`, `RwLock` and thread joins on the same two operations. `core::operations`, the public list of MIR's operations for code proved by hand, has the atomics and has no `wait` or `wake`.

So the smallest change was to open a door that was already built and already proved.

## The three ways considered

| Way | What it would mean | Taken |
|---|---|---|
| (a) Make the library's wrappers public | Four `pub`, two proof files that now name the contracts in the public module, a paragraph of documentation. No new trust: the functions call MIR's own operations, which the backend's theorem covers, and their proofs are checked against the logic's rules. | Yes |
| (b) Take the `futex` system call off `left_out` | A change to the stated logic, the system call table that the backend's theorem shares, and a rebuild of the compiler. The result would be worse than (a): see below. | No |
| (c) Add `wait` and `wake` to `core::operations` | A program's own proof by hand could then use every futex rule of the logic on a word with its own invariant, the promised wake included. Not done here; see "What a fuller futex would need". | No |

Why (b) is the wrong door:

- A generated system call is `#[partial]` and `#[unconfined]` (see `nanosleep` in `rattle/library/std/src/os/linux.rt`). Total code cannot call one, and the call counts as IO in the program's contract.
- A call's signature "has only numbers, paths, and buffers" (`rattle/logic/README.md`), and a buffer is passed as `&[u8]` or `&mut [u8]`. A futex word is neither: other threads store to it while the kernel reads it.
- The logic "knows no system call by name". Its account of who sleeps and who owes a wake (`sleep_state`, the obligations) is tied to MIR's `wait` and `wake`. A raw `futex` call would be outside it, so it could never be made total by a promise.
- The backend's theorem leaves the runtime's own `futex` calls out of the trace. A program's `futex` calls in the same trace would have to be told apart from them.
- Other `futex` commands write memory or change queues behind the logic's back (`FUTEX_WAKE_OP`, the PI commands, requeue). The same list leaves out `futex_waitv` and `set_robust_list` because "The runtime owns each thread's state. With some of these, Linux would write memory after the call."

## What changed

One commit for the library and the programs. Files under `rattle/`:

| File | Change |
|---|---|
| `library/std/src/sync.rt` | `pub(crate) mod futex` is `pub mod futex` |
| `library/std/src/sync/futex.rt` | `wait`, `wake_all`, `wake_one`, `wait_at_most` are `pub`, with a module comment that says what the contracts say. No body and no clause changed. |
| `library/std/proofs/Concurrency/Sync/Futex.antt`, `Condvar.antt` | A public function's contract is in `Rattle.std.contracts`, so four names changed their module. No proof step changed. |
| `library/std/README.md` | One paragraph |
| `tests/programs/futex/wait`, `timed`, `promised` | Three small proved programs, below |

## Can `main` be total?

It depends on which wait the reader uses. The three programs under `rattle/tests/programs/futex` are the same two threads three times: one stores a counter and wakes, the other waits for the counter to pass the value 0 that it has seen, and then reads it. Each has `proofs/Guarantee.antt`, which pins by `refl` what the compiler's verdict claims.

| Program | The wait | `main` | The verdict | What it costs |
|---|---|---|---|---|
| `wait` | `futex::wait` on the counter itself | `#[never_panics]`, `ensures { result ≡ 0 }` | no IO, no panic, exit status 0 **if it ends**; `total = none` | Nothing says that it ends. |
| `timed` | `futex::wait_at_most`, at most 50 rounds of 100 ms | `#[total]`, `ensures { result ≡ 0 }` | no IO, no panic, ends on every fair run, exit status 0 | The reader may give up. Its contract is `result.0 ≡ 1 → seen < result.1`. |
| `promised` | `std::sync::promise`: `Waiter::sleep` | `#[total]`, `ensures { result ≡ 0 }` | the same, and the reader always comes back with a count above 0 | The word is a `Condvar`'s own, it is woken once, and the counter sits under a `Mutex` beside the promise's flag. |

A partial `main` gets `detaches = true` from the compiler, so its verdict says nothing of its threads either.

**What a promised wake needs.** In Rattle's logic a wait is total only if some thread owes the wake. The writer takes on a debt (an obligation) when the promise is made. While it owes, it "can't loop, recur, wait or hang freely, even in partial code" (`rattle/logic/README.md`). It pays by storing and then waking every sleeper at the address (`wake_all_rule`); a wake of one sleeper pays nothing. The reader may sleep only on a promise that it can name, below the level of all that it owes itself (`wait_rule`). `std::sync::promise` packages exactly this for one wake: `Promise` is the debt and cannot be dropped, `Waiter::sleep` is the total wait, `Flag` records that the promise was kept. It existed before this branch and `promised` uses it unchanged. It is not a futex on the program's own counter word.

A counter that is woken many times, each wake promised, is not in the library. The logic's README says why it is hard: "A futex has one level at a time and an obligation can't change threads", and a total channel "with several senders or receivers" would need a redesign. The nearest proved thing is the logic's own test of a one-sender, one-receiver channel (`rattle/logic/contracts/tests/src/Threads/Channel`), in handwritten MIR, whose credits are drawn first so that the number of items is bounded before the channel is made.

## Seeded edits

`futex-trial/seeds.sh` in the MHS repository makes each wrong edit, builds, and restores the file. Of its 28 edits, 21 are refused and 7 accepted, each as expected. 13 are on the three programs here: 10 refused and 3 accepted. (The other 15 are on the MHS slot trial, and its README has them.)

| Edit | Program | Build | Why |
|---|---|---|---|
| The wake is never made | `wait` | **accepted**; 3 of 3 runs were still asleep after 10 s | A partial wait is promised nothing. This is the limit of `wait`. |
| A return from the wait counts as progress: it waits with `seen` as the expected value and returns the old load | `wait` | refused | goal `returns`: `seen < result` |
| `found >= seen` in place of `found > seen` | `wait` | refused | goal `returns-then-found-seen` |
| The reader is marked `#[total]` | `wait` | refused | goal `wait-ends`: the wait's `total_if` is false. The loop also has no measure. |
| `main` is marked `#[total]` | `wait` | refused | goal `wait_past-ends`, and `Guarantee.antt` no longer matches |
| The wake is never made | `timed` | **accepted**; 3 of 3 runs returned 0 after the reader gave up | A timed wait is promised nothing either. The contract already allows giving up. |
| `futex::wait` in place of `wait_at_most` | `timed` | refused | goal `wait-ends` |
| Giving up is reported as a count that was seen | `timed` | refused | goal `returns` |
| A return from the wait counts as progress | `timed` | refused | goal `returns` |
| The wake is never made | `promised` | refused | "a value that can't be dropped is lost here": the `Promise` |
| The count is not stored before the wake | `promised` | refused | goal `invariant_of-inside`: the flag is set and the count is 0 |
| The reader returns the count without looking at the flag | `promised` | refused | goal `returns-then`: `0 < result` |
| The wake is made before the store, both under the lock | `promised` | **accepted**; 3 of 3 runs returned 0 | Harmless: nobody can look between the two. |

In the last full run (`futex-trial/final_check.log`) all six programs built with exit 0 and each returned 0 in 30 of 30 runs.

So the build refuses a missing wake only where the wake is promised. With `wait` and `wait_at_most` a missing wake is a program that hangs or gives up, and the proof does not see it.

## On the MHS slot

`futex-trial` in the MHS repository puts a sleeping reader on the smallest proved MHS slot (`m0/slotn`), three ways: `slotw` (partial `wait`), `slotwt` (`wait_at_most`, total) and `slotwp` (a promised wake, total, with std as it was). The slot's code, specs and proofs by hand are unchanged copies, and its read contract is the same. The writer bumps and wakes a separate 32-bit word after each write, since the slot's counter has 64 bits. Its README has the details.

## What it does not cover

- **A word in memory shared with another process.** Three separate things stand in the way, in the sources:
  1. MIR has no shared pages. `rattle/logic/semantics/README.md`, "Not modeled": "Signal handlers and shared mappings." `left_out` drops `shmget`, `shmat`, `shmdt` and `shmctl` because "Another process could write shared memory, and MIR has no such pages". It drops `mmap` as one of the calls that the runtime makes for MIR's own operations, and the runtime maps only private memory (`MAP_PRIVATE_ANONYMOUS` in `rattle/compiler/backend/runtime/src/pages.rt`). `os::linux` "doesn't have `mmap`" (`rattle/docs/GUIDE.md`).
  2. The runtime's futex is private. `FUTEX_WAIT_PRIVATE` and `FUTEX_WAKE_PRIVATE` match sleepers by address within one process. A wake in one process would never reach a sleeper in another, even on the same shared page. So this futex is not only unproved across processes: it would not work there.
  3. The threat model assumes "no other process modifies the program's memory" (`rattle/docs/THREAT_MODEL.md`).

  The model of x86 and Linux underneath does have the case: a wake on a word is a call to the outside world "just if the word `isExternalFutex`", and "A shared futex in a shared mapping" has its own row (`x86-model/x86-user/docs/CLAIM.md`). Rattle's logic does not use that part.
- **A 64-bit word.** The machine's futex takes a `u32`, and so does the rule: `word_waiter` asks for `type_size c ≡ 4` (`rattle/logic/contracts/src/AtomicSteps.antt`), and std's proof gives it `four_bytes`. MHS waits on the low 32 bits of a 64-bit counter, which works on x86-64 Linux. Rattle's model gives that program no meaning, and the reason is in the model of the machine, not in a missing lemma. See "Why half of a 64-bit atomic cannot be waited on" below. A program keeps a separate 32-bit word beside its counter instead, bumps it after each change and waits on that. `futex-trial/slotw` does so, and so does `final-futex/waits` in the MHS repository.
- **A word with a proved invariant.** `wait` takes a plain `&AtomicU32`. A type that wraps an atomic and keeps an invariant on it by hand (as the MHS `Word` does) cannot pass its inner atomic to `wait`. Since a wait proves nothing about the word, a plain word beside it loses nothing.
- **A wake that is proved to happen.** With `wait` and `wait_at_most` the build accepts a writer that never wakes. See the seeded edits.
- **Lost wake-ups.** Nothing checks that the expected value was loaded early enough. A reader that loads it too late still builds, and may sleep through the last wake.
- **A promised wake on the program's own word**, once or many times.

## Why half of a 64-bit atomic cannot be waited on

Read on 2026-12-21, in `rattle/logic/semantics/machine/src`. This is a statement about the model. No proof was attempted, because the model settles it.

- A wait is an atomic read of 4 bytes at the word's address: `perform (wait pointer expected has_timeout)` in `World.antt` takes `access_at pointer 4 false true` and reads the messages of that 4-byte location.
- A store to an `AtomicU64` is an atomic write of 8 bytes at the same address.
- Two accesses that overlap conflict if one of them writes, "unless both are atomics on the same bytes" (`conflict` in `History.antt`). "The same bytes" is `same_location`: the same block, the same first address and the same size. 4 bytes and 8 bytes are not the same location, so the wait and the store conflict.
- An access is defined only if its thread has seen every earlier access that it conflicts with (`record_access` asks for `sees_conflicts`, with `require`). A sleeper cannot have seen a store that another thread makes just before its wait, and a writer cannot have seen a wait that another thread has just made. So in some order of the threads the program has undefined behaviour in the model: a data race.
- The messages of a location are kept by its block, first address and size (`messages_at`). The 4-byte location has no messages of the 8-byte stores, so even a wait that did not race would compare with the bytes in memory and not with the stores that its thread may see.

So the wait rule is not what stops it. `WaitAccessor` asks for `word_at p 4`, and nothing can give that for half of a word that is stored to as 8 bytes, because the model calls that pair of accesses a race. To allow it the model would need atomics of mixed sizes on the same bytes: a new `conflict`, messages that a 4-byte read can find among 8-byte writes, and then the proofs that rest on them (`logic/reordering`, the adequacy of `logic/sep`, the backend's theorem), and a rebuilt compiler. That is a change of what a Rattle program means, not an addition to the library.

On an x86-64 processor the two instructions do not interfere, and the kernel's futex reads the 4 bytes atomically. The limit is the model's.

## What a fuller futex would need

In rising order of work:

1. **`wait` and `wake` in `core::operations`**, beside `atomic_load` and `fetch_add`. That is two declarations, with no contract and no proof, since a call "becomes the operation, in place" and its caller is proved by hand. A program's own crate could then prove a wait on a word with its own invariant (`word_waiter` takes any invariant on the word's messages), and could use `wait_rule` and `wake_all_rule` for a promised wake of its own design. Such a proof needs lemmas that are private today: `four_bytes`, `has_ledger` and `only_partial` in std's proofs, and for a word with an invariant `all_readable` in core's (that every message of the word is a number). I read the rules and did not write such a proof.
2. **A counter with promised wakes in the library**: the channel test's protocol, ported from handwritten MIR to a library type with contracts. Each wake needs a promise made before it and a credit drawn before the counter's bound is fixed, so the number of wakes is bounded when the counter is made.
3. **A 4-byte view of an 8-byte atomic**, in MIR's machine and then in the logic, to wait on half of a `u64`. The machine calls a 4-byte atomic access and an 8-byte atomic store on the same bytes a race (the section above), so this changes what a program means, re-proves what rests on it, and rebuilds the compiler.
4. **Shared mappings.** MIR would need pages that another process can write, which means a logic in which a load from such a page gives a value that the program does not control, under a stated protocol for the other side (today's `p2final` in the MHS repository states that as axioms). The runtime would need the shared futex commands, which the Linux model treats as calls to the outside world, so the backend's theorem and the trace change too. The threat model's assumption that no other process writes the program's memory would have to become a stated contract with that process.

## How to build and check

Rattle runs on x86-64 Linux. With a compiler already built at `rattle/build/rattle`:

```sh
cd rattle
bazel build //library/core && bazel build //library/std        # about 7 and 10 minutes; do them in turn, each needs several GiB of memory
bazel build //tests/programs/futex/...
bazel-bin/tests/programs/futex/wait/futex_wait; echo $?         # 0
```

On the Mac where this was written, everything is built from the MHS repository's `futex-trial` module, through a container. `PROGRESS.md` has those commands.
