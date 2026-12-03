# Soniclaw Code Review

Dec 4, 2026 · @CJ

Soniclaw is in better shape than most audio frameworks at this stage: it builds, Clippy reports only 9 trivial warnings, and every test passes. The review found one confirmed deadlock and a few failure modes where one recoverable problem permanently shuts off a plug-in.

## What was run

Everything ran on a copy of the code; nothing in the project folder was changed.

| Check | Result |
| --- | --- |
| `cargo check` (all crates, all targets) | Passes, except `soniclaw-vst3` (finding 5) |
| Clippy | 9 warnings, all the same simple loop-style lint |
| `cargo fmt --check` | Clean |
| Tests | About 450 tests across 34 crates, 0 failures |
| Size | About 95k lines of Rust in 35 crates |

## Findings, most serious first

### 1. A crashing node in the parallel graph freezes shutdown (confirmed)

- In `soniclaw-graph/src/parallel.rs:298`, the dispatcher waits with `done.recv()`.
- If one worker panics inside a processor while another worker is alive, that wait never returns. The dispatcher never checks `stop` again, so dropping `Owner` (`Owner::drop` → `join()`) blocks forever.
- A test with two nodes, one of which panics, hung past a 3-second timeout when the owner was dropped.
- **Fix:** wrap each worker's `process` in `catch_unwind`, and use `recv_timeout` with a `stop` check in the dispatcher.

### 2. One NaN permanently kills a plug-in running in a separate process

- Audio goes to and from the isolated plug-in as JSON text. serde\_json writes `NaN` as `null` and then refuses to read it back: `[1.0, NaN]` becomes `[1.0,null]`, which fails to parse (verified).
- The failed parse kills the helper process, and the client stays failed until recovered by hand. One non-finite sample from a third-party plug-in takes it out for the session.
- **Fix:** replace non-finite samples with 0 in `helper_main` before replying (near `isolation.rs:1158`).
- Related: sending every audio block as JSON over pipes is expensive. Shared memory, or at least a binary format, would be much cheaper.

### 3. Bursts of MIDI permanently silence a VST3 plug-in

- In `soniclaw-vst3/src/lib.rs:753`, more than 128 events in a 256-frame block (about 5 ms at 48 kHz) sets `shared.stop`. The plug-in then outputs silence for the rest of the run.
- An MPE controller or a dense CC stream can hit that.
- **Fix:** drop the extra events and count them instead of stopping. The 1,024 parameter-point limit behaves the same way.

### 4. CLAP plug-in export: a few host-compatibility gaps

- `lib.rs:584`: a block with more than 1,024 events returns `CLAP_PROCESS_ERROR`, so the host gets silence. `flush()` quietly drops the extra events instead. Both paths should behave the same, preferably by dropping.
- `lib.rs:557`: in 64-bit mode the sidechain is read only from `data32`, so it fails. The 64-bit path (`process_automated64`, line 746) also never passes the sidechain to the processor.
- `save` and `load` aren't wrapped in `catch_unwind` the way the other callbacks are.

### 5. The VST3 crate only builds against a local fork of `vst3-host`

- Without the `[patch.crates-io]` entry pointing at `third-party/vst3-host`, `vst3-host =0.11.1` from crates.io fails with 16 errors: `MusicalTransport`, `set_direct_sample_size` and `direct_restart_flags` are missing, and `queue_processor_parameter_at` is private.
- Soniclaw can't be published to crates.io as it stands. Point the dependency straight at the fork (path or git) or publish the fork.

### 6. The PipeWire audio callback has no panic guard

- `soniclaw-pipewire/src/lib.rs:163` calls the processor with no `catch_unwind`. Any DSP panic, including its own `.expect("prepared")`, is a panic inside an `extern "C"` function and aborts the whole application. The CLAP adapter guards against this; this backend should too.

### 7. Smaller issues

| Area | Issue |
| --- | --- |
| PipeWire build | `build.rs` turns on `-Werror` whenever supported, so a new compiler or newer PipeWire headers can break user builds. |
| PipeWire device list | `global()` in `bridge.c` can add the same object twice: it takes the first empty slot before reaching an existing entry with the same id. |
| Hosted CLAP plug-ins | `save_state` refuses to run while the plug-in is active. CLAP allows saving any time on the main thread, so autosave would have to stop audio. |
| Hosted VST3 and isolated plug-ins | Run on ordinary-priority worker threads that sleep 50–100 µs between checks, behind a fixed-latency buffer. Lock-free for the callback, but under load they drop out before a real-time thread would. Document as a known trade-off. |
| VST3 beat position | Without a musical clock, beat = `sample / rate × bpm / 60`, which is only right if tempo never changes from time 0. |
| `soniclaw-kernels/src/simd.rs` | Every vector add or multiply is a separate non-inlinable call; likely slower than compiler-vectorised scalar code. Benchmark before relying on it. |

## What's done well

- **Unsafe code is well contained.** 28 crates forbid `unsafe` outright. The 7 that need it (CLAP, host, VST3, PipeWire, codecs, editor, SIMD) deny unsafe operations without an explicit `unsafe` block and document why each use is safe.
- **Inputs are checked carefully.** Every ABI and file boundary checks bounds. Asset paths can't escape the project folder (relative paths only, then canonicalised and checked). State size is capped, and failed loads leave things unchanged.
- **The real-time design is sound.** Audio passes through lock-free queues, buffers are sized up front, and tests confirm the audio path doesn't allocate memory.

## Maintainability

- **Test coverage is uneven.** `soniclaw-host` has 18 tests for 9.3k lines and about 170 uses of `unsafe`. The CLAP adapter has 3 tests for 129. A small fuzz or property test of the CLAP event and stream callbacks, run under Miri, would cover the riskiest code.
- **The code is hard to read.** It's dense, with one-letter names (`r`, `i`, `p`, `s`) and very large files (`studio/lib.rs` is 73 KB, `ui/timeline.rs` 56 KB). The core design is clean, but working in these files is hard.
- **The project has sprawled.** About 200 docs, release-batch files such as `DSP_101_TO_114.md` and `TWENTY_FEATURES.md`, and 146 minor versions. Before 1.0, merge the docs, archive the batch files, and settle on a smaller public API (currently about 2,500 `pub` items).

## Next steps

- [ ] Fix the parallel-graph deadlock (finding 1)
- [ ] Sanitise non-finite samples in the isolation helper (finding 2)
- [ ] Replace the VST3 and CLAP hard stops on event overflow with drop-and-count (findings 3 and 4)
- [ ] Add `catch_unwind` to the PipeWire callback (finding 6)
- [ ] Decide how `vst3-host` is sourced so the workspace can be published (finding 5)
