# Hush performance and audio reliability overhaul

## Baseline

- Source baseline: Hush v1.3.1 plus the validated `perf/low-cpu-v1` branch.
- Baseline CI: GitHub Actions run 1 passed both `release-build` and `test`, including installer build/test, workspace tests and Clippy.
- The current experimental installer is an artifact, not a published release.
- `main` remains untouched. All work in this plan stays on an experimental branch until it is validated on real hardware.

## Goals

1. Reduce worker and real-time callback CPU use on a Ryzen 5 5600 without increasing glitches.
2. Eliminate audible discontinuities on stream start, worker underruns, fallback and mode changes.
3. Preserve quiet consonants, word endings, voice tone and noise suppression. A CPU reduction is not accepted if level-matched speech quality gets worse.
4. Improve diagnostics so failures can be attributed to model CPU, callback CPU, queue starvation or Windows audio-engine behaviour.
5. Keep latency predictable and avoid blocking, allocation, locks, logging, file I/O or kernel waits on the real-time callback.

## Workstreams

### A. Measurement before tuning

- Keep separate worker and callback CPU windows.
- Add non-real-time-readable counters for worker underruns, skipped samples, queue starvation, worker startup/fallback and callback worst/percentile time.
- Capture diagnostics before and after each meaningful DSP/runtime change.
- Use the existing offline render/analyze/clicklab harness and the existing level-matched listening procedure. Keep raw speech private.

### B. Real-time continuity and bypass

- Audit the worker's LOADING, READY, FAILED and fallback transitions.
- Audit short underruns separately from the 400 ms permanent-fallback watchdog. A short underrun currently emits zero samples; this can create an audible discontinuity even when the stream is otherwise healthy.
- Review the fixed-latency path: the current so-called bypass uses the denoiser output at a near-zero attenuation limit; it is not a raw-input bypass. Any true dry bypass must preserve alignment with the processed path and must be crossfaded without clicks.
- Add tests for stream start, brief worker starvation, recovery, persistent failure, switching Noise Removal and switching the master enable.
- Choose a recovery/concealment design only after measuring latency and checking its behaviour against the existing signal chain.

### C. Callback CPU

- Profile per-sample logarithms, exponentials and gain calculations in AutoLevel, Leveler, PopGuard and DeEsser.
- Consider lower-rate control/envelope updates with interpolation only where offline A/B renders prove no measurable or audible speech degradation.
- Avoid running optional stages whose output is fully bypassed, but preserve filter-state continuity and click-free reactivation.
- Review neutral-gain and mono fast paths without changing floating-point semantics.
- Do not change the release profile blindly; it already uses opt-level 3, thin LTO and one codegen unit.

### D. Worker/model CPU

- Measure DeepFilterNet3, ProtectionCleaner and RNNoise VAD contributions separately where possible.
- Keep speech protection and the learned noise profile unless new recordings prove a better alternative; previous repository evaluations show that apparently better suppression metrics can sound worse.
- Review the 1 ms idle worker poll for actual idle CPU cost, but do not add a blocking kernel wait or event operation to the real-time callback.
- Benchmark alternate inference backends on the same model, same frames, same machine and identical settings before considering replacement. Record real-time factor, CPU, peak callback/worker time, latency and output difference.

### E. Existing VST repositories

- Treat the VST projects as research references, not drop-in code. They run in a different host/audio lifecycle and use a different interface and buffering model.
- The `DeepFilterNetProcessor.cpp` currently present in `noise-suppression-vst` initializes ONNX Runtime but its `process()` implementation is explicitly a pass-through skeleton; it is not an implemented or benchmarked DeepFilterNet backend.
- The RNNoise VST fork is useful as a reference for its RNNoise/VAD buffering and x86 dispatch, but replacing Hush's speech-probability path requires an A/B test and latency/quality validation.
- Do not modify the VST repositories or transplant their code as part of this Hush branch.

## Acceptance gates

A candidate change is kept only when:

- Windows CI passes, including release installer build and installer tests.
- Existing PCM regression tests remain valid or any intended output change has a new explicit, level-matched reference.
- Offline metrics show no unacceptable increase in speech dips, flutter, short drops or word-tail loss.
- Level-matched listening does not show worse voice quality.
- The real PC test shows lower or equal CPU, no new underruns/skips and no audible crackle.
- The change is documented and isolated in a commit so it can be reverted independently.

## Grouped implementation in `perf/overhaul-v1`

The branch now contains these grouped changes, pending the final Windows CI and
real-microphone validation:

- Separate worker and callback CPU readings, plus a cumulative count of samples
  emitted as silence during worker loading, queue priming, and short underruns.
- The existing per-buffer control hoist, exact mono fast path, and one-per-callback
  AutoLevel gain publication from `perf/low-cpu-v1`.
- Skip unity input-gain multiply/divide work, fuse the ProtectionCleaner input
  energy scan into its existing input-copy pass, and pass the model output slice
  directly to libDF instead of copying a second 480-sample frame.
- When noise suppression and the voice gate are both disabled, bypass neural
  inference at 0 dB and use a preallocated raw delay of `lookahead + 1` frames.
  The existing gate delay keeps total timing aligned. Mode changes crossfade over
  50 ms; after a fully dry interval, DeepFilterNet warms for 200 ms before
  blending back in.
- Preserve the gate at zero suppression strength by retaining a 0.5 dB
  near-transparent model pass when gate classification still needs local SNR.
- Keep the active denoising PCM path bit-exact against the v1.2.0 reference;
  the intentionally changed dry bypass is checked by a dedicated exact-delay
  regression test.

Not included without measurement: short-underrun concealment, lower-rate
compressor/envelope control, changing the idle worker wake strategy, alternate
inference backends, quantization, or importing VST code. These affect timing,
state, speech dynamics, or compatibility and will be considered only after
the worker/callback/silence diagnostics and level-matched listening results.

## Explicit non-goals

- No changes to `main` or upstream.
- No changes to any VST repository.
- No new denoising model, quantization or aggressive DSP tuning without comparable measurements.
- No disabling Windows security features or changing unrelated system settings.
