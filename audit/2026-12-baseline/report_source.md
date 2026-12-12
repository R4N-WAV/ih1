---
title: IH1 — Baseline engineering brief
subtitle: R4N · experimental multi-FX with an irreversible COMMIT workflow (67 effects) · audited commit bad885d (claude/clever-knuth-7syfzn) · source version 1.0.0 (feedback round V6) · PDF r1 · 2026-12-12
status: PARTIAL — no DAW capture, no Windows run, no listening verdict
footer: IH1_Baseline_1.0.0_bad885d · R4N plugin baseline audit
---

## Producer summary (one page)

**What it is.** IH1 is a Windows VST3 creative multi-effect built around a **commit workflow**:
1. A carousel lets you scroll to one of **67 effects** and audition it ("staged"). It plays *after* everything already committed.
2. You shape it, then press **COMMIT**.
3. It becomes an **immutable** instance at the end of a serial chain of up to 16 slots: its parameters are frozen and have no setters.
4. A fresh copy of the same effect waits, muted ("standby"), so the committed sound is never doubled.

Committed instances can still be **reordered, deleted or bypassed**, but never edited. There is **no undo** (KNOWN_ISSUES). Preset macros (Damage / Chaos / Space) modulate committed values at runtime without changing them. A visual "formation" field grows with the chain.

**Audition → commit → committed-tree playback (traced and tested).**
- The message-thread `Session` owns the drafts, the staged FX and the committed chain.
- Every change builds an immutable *program* (a frozen snapshot of each instance). The audio-thread `Engine` installs it through an SPSC queue and re-applies the snapshot on each install, so parameters "can never drift".
- Project tests verify the behaviour, among them: *"commit snapshots … resets and mutes the staged copy, and is immutable"*, *"commit hand-over is seamless"*, *"reorder changes real processing order, delete removes one instance, both click-free"*, *"SOLO auditions only the staged FX; MUTE hears only the committed chain"*, and *"state: preset holds the chain only, session holds drafts; round trip is exact"*.

**Where committed choices persist.**
- In the **host project**: the plugin state, as JSON per instance (`id`, `type` = string type ID, frozen parameters, enabled), plus macro targets.
- In **presets**: chain only, in `Documents/IH1/Presets`.
- **Not persisted:** Looper recordings (by design).

**Verified on this build (Linux, same source).**
- `ih1_tests`: **183 test cases, 30.3 M assertions, all passed**.
- `ih1_uitest`: real editor driven by synthetic input, PASSED, 13 snapshots.
- `ih1_hosttest`: VST3 lifecycle, PASSED.
- pluginval strictness 5: SUCCESS.

**Main findings.**

| Area | Finding | Severity | Recommendation |
|---|---|---|---|
| Workflow | "Irreversible" means *parameters* are frozen. Instances can still be deleted, reordered or bypassed, and there is no undo. | Info | Confirm this is the intended meaning. |
| Engine | 67 effects in 22 source files, all project code (no third-party DSP); heavily tested; per-effect latency is reported (spectral effects add 2048 samples each). | – | **Keep.** Per-effect listening decides tune/replace. |
| Identity | Manufacturer code **`R4nW`** (lower-case n). The other R4N plugins use `R4Nx` / `R4Nn` / `R4Nw` / `XAud`. The UI label reads "v1.0.0 dev". Source said 0.6.0 until it was renumbered for release. | Low | Never change the codes; drop "dev" from the label. |

<div class="pagebreak"></div>

## 1. Identity and version ledger

| Item | Value | Source |
|---|---|---|
| Public name | IH1 — creative multi-FX | README, manifest |
| Internal | Core library `ih1_core` (JUCE-free); plugin `IH1`; tools uitest, hosttest, soak, bank/preset/click/safety audits; launcher ID `r4n.ih1` | `CMakeLists.txt`, `tools/` |
| Repo / branch / commit | R4N-WAV/ih1 · `claude/clever-knuth-7syfzn` · **bad885d** (2026-12-06). Contains all 8 branches (V1–V6). 61 commits from 2026-11-18. | git |
| Version | Source **1.0.0** (was 0.6.0, "feedback round 6"). Built, published and moduleinfo all 1.0.0 (CID `ABCDEF019182FAEB52346E5749683178`). The UI label shows "v1.0.0 dev". | `CMakeLists.txt:3`; release; screenshot |
| Release commit | v1.0.0 manifest → bad885d (built from this commit) | manifest |
| Framework | JUCE **9.0.5** pinned by commit d60b7a7; doctest 2.4.11 | `plugin/CMakeLists.txt:8-10` |
| Installed / FL | **Unknown**. `docs/FL_STUDIO_TEST_CHECKLIST.md` exists; results not recorded here. | – |
| Engine / UI revision | Feedback rounds V1, V2.1, V3, V4, V5, V6 (documented per round). The registry order is frozen per round. | `docs/V*_IMPLEMENTATION.md` |
| Screenshot ID | IH1-B1-* (audit reference) | – |
| PDF revision | r1 | – |

## 2. What the musician does

**Example.**
1. Insert IH1 on a vocal in FL Studio.
2. Scroll the carousel to *Vowel Morph*, shape it while it plays, press **COMMIT**.
3. Scroll to *Echo Matrix*: it now plays after the committed Vowel Morph. Press **COMMIT**.
4. Use **S** (solo: staged FX only) or **M** (mute: committed chain only) to compare.
5. Reorder or bypass committed items in the chain strip.
6. Save a preset (chain only) or the project.
7. Render. Spectral effects add 2048 samples of latency each, reported to the host.

**Controls.**
- Host: In, Mix, Out, macros (Damage / Chaos / Space, or generated combo macros), Mute, Solo.
- Output Safety mode and ceiling, quality.
- Per effect: its own parameters (staged only; committed are frozen).

**Presets.** 246 factory presets (a Vocal / Voice category of 37, bank audited by measurement).

## 3. What it was built on

| Layer | What | Evidence |
|---|---|---|
| Language | C++20 | `CMakeLists.txt` |
| Framework | JUCE 9.0.5 (commit pin), OpenGL editor (optional `IH1_NO_OPENGL`) | `plugin/CMakeLists.txt` |
| Core | `core/` dsp (FFT, SVF, delay lines, grain engine, spectral, TD pitch, output safety), fx (67 effects), engine (program + SPSC), model (Session, JSON), presets, visual (formation) | `core/include/ih1/*` |
| Research basis | "KADAL" research map cited per effect in `docs/FX_CATALOGUE.md` (references such as KNW-… IDs) | docs |

```
cmake -S src/ih1 -B build/ih1 -G Ninja -DCMAKE_BUILD_TYPE=Release -DIH1_JUCE_DIR=deps/JUCE-ih1 -DIH1_STANDALONE=OFF
cmake --build build/ih1 --target IH1_VST3 ih1_tests ih1_uitest ih1_hosttest     # ok (220 steps, LTO)
ih1_tests                    # 183 test cases / 30,341,343 assertions passed
IH1_SNAPSHOT_DIR=… IH1_NO_OPENGL=1 ih1_uitest   # PASSED: 0 failure(s), 13 PNGs
ih1_hosttest IH1.vst3        # PASSED: 0 failure(s)
pluginval --strictness-level 5 --validate-in-process --skip-gui-tests IH1.vst3   # SUCCESS
```

## 4. Audition / commit / playback path and ownership

```dot
digraph G { rankdir=TB; nodesep=0.3; ranksep=0.25; node [shape=box, style="rounded,filled", fillcolor="#efe9f5", fontname="DejaVu Sans", fontsize=11]; edge [fontname="DejaVu Sans", fontsize=9];
ui [label="Editor: carousel (staged type), staged controls, COMMIT / RESET, S / M, chain strip (reorder, delete, bypass), macros"];
ses [label="Session (message thread): drafts per type · staged processor · committed chain (immutable instances, ids) · macros"];
prog [label="Program = frozen snapshot of every committed instance + staged processor + routing; built and freed on the message thread"];
spsc [label="SPSC hand-over → audio thread (retired programs pulled back later)"];
in [label="Host input", fillcolor="#e8e8e8"];
chain [label="Committed chain: slot 1 → … → slot n (snapshot re-applied on install; bypass = latency-matched pass, tails ring out for Time & Space)"];
staged [label="Staged FX (audition) after the chain; standby-muted after COMMIT"];
route [label="SOLO / MUTE routing · macros add depth×value at runtime (stored values unchanged)"];
safe [label="Output Safety (Guard / TruePeak) · In / Mix / Out"];
out [label="Host output", fillcolor="#e8e8e8"];
st [label="Project state / preset JSON: id, type (string), frozen params, enabled, macro targets", fillcolor="#f6efe2"];
ui -> ses -> prog -> spsc -> chain; in -> chain -> staged -> route -> safe -> out; ses -> st [style=dashed];
}
```
<p class="foot">Figure 1 — Traced from <code>core/include/ih1/model/Session.h</code>, <code>core/include/ih1/engine/Engine.h</code> (program, SPSC, bypass and macro comments) and <code>core/src/model/Session.cpp</code> (serialisation L494-512).</p>

**Each effect mapped (registry order = `core/src/fx/RegisterAll.cpp`; implementation file in brackets).** All effects are project code built on the shared `core/dsp` primitives. Algorithm notes per effect are in `docs/FX_CATALOGUE.md`, which lists 48 rows and so lags the 67-effect registry.

| Category | Effects (source file) — 70 registered |
|---|---|
| Hidden test effect | TestLatency (RegisterAll.cpp) |
| Time & Space | Delay (Delay.cpp), TapeEcho (TapeEcho.cpp), Reverb (Reverb.cpp), Reverse (Reverse.cpp), Shimmer (VoiceB.cpp), Convolution (BatchC.cpp), Doppler (BatchC.cpp) |
| Pitch & Voice | Harmony (SpectralFx.cpp), PitchShift (SpectralFx.cpp), Formant (SpectralFx.cpp), Doubler (Modulation.cpp), PitchCorrect (VoiceB.cpp), Vocoder (VoiceB.cpp) |
| Modulation | Chorus (Modulation.cpp), Flanger (ModulationB.cpp), Phaser (ModulationB.cpp), Vibrato (ModulationB.cpp), Tremolo (ModulationB.cpp), Filter (Tone.cpp), RingMod (ModulationB.cpp), Rotary (ModulationB.cpp), FreqShifter (BatchC.cpp) |
| Texture & Spectral | GrainEngine (GrainEngineFx.cpp), Granular (Texture.cpp), Spectral (SpectralFx.cpp), Stutter (Texture.cpp), Looper (BatchC.cpp), Resonator (BatchC.cpp) |
| Tone & Dynamics | Eq (Tone.cpp), Saturation (Tone.cpp), Width (Tone.cpp), Compressor (Dynamics.cpp), Gate (Dynamics.cpp), DeEsser (Dynamics.cpp), Transient (Dynamics.cpp), TapeColour (ToneB.cpp), Bitcrusher (ToneB.cpp), Exciter (ToneB.cpp), Amp (BatchC.cpp) |
| V3 additions | SpectralSmear (V3Fx.cpp), SpectralDelay (V3Fx.cpp), TimeWarp (V3Fx.cpp), GlitchScatter (V3Fx.cpp), Degrade (V3Fx.cpp), FoldCrush (V3Fx.cpp) |
| V4 additions | SliceShuffler (V4Fx.cpp), AttackBody (V4Fx.cpp), EchoMatrix (V4Fx.cpp), ReversePitchEcho (V4Fx.cpp), Dispersion (V4Fx.cpp), ModalResonator (V4Fx.cpp), TextureImprint (V4Fx.cpp), SpectralShatter (V4Spectral.cpp), PartialRecomposer (V4Spectral.cpp), SpectralGraft (V4Spectral.cpp) |
| V5 additions | CloudChamber (V5Atmos.cpp), ReflectionSculptor (V5Atmos.cpp), ReverseBloom (V5Atmos.cpp), Swell (V5Atmos.cpp), PulseShaper (V5Drums.cpp), DrumCrush (V5Drums.cpp), DrumSpace (V5Drums.cpp), BandTransients (V5Drums.cpp), HitMelody (V5Drums.cpp), TestGain (TestGain.cpp), TestLatency (RegisterAll.cpp) |
| V6 additions | VowelMorph (V6Vocal.cpp), Whisper (V6Vocal.cpp), VocalThrow (V6Vocal.cpp) |


| Stage | File | Implementation | Provenance | Confidence |
|---|---|---|---|---|
| Session / commit | `core/src/model/Session.cpp` | immutable instances, standby, macros | Project-specific | High (183 tests) |
| Engine | `core/src/engine/Engine.cpp`, `Spsc.h` | program swap, de-click of fresh processors, per-slot telemetry | Project-specific | High |
| DSP primitives | `core/src/dsp/*`, `core/include/ih1/dsp/*` | FFT, SVF, grains, spectral frames, TD pitch, output safety | Custom (standard methods) | High |
| 67 effects | `core/src/fx/*.cpp` | see table above | Custom compositions | Medium (code + tests; not each effect read line by line) |
| Visual field | `core/include/ih1/visual/*` | CPU simulation, GL render | Project-specific | Medium |

## 5. Actual UI

<figure><img src="../out/IH1/shots/v4_editor.png"><figcaption>Figure 2 — Editor with the factory preset "Signal Collapse": carousel on Modal Resonator, which has just been committed. The fresh copy is muted (M lit) and the message explains it. The chain strip at the bottom reads Spectral Shatter · Degrade (bypassed) · Echo Matrix · Reverb · Chorus +1. Capture: <b>ih1_uitest</b> with <code>IH1_SNAPSHOT_DIR</code> and <code>IH1_NO_OPENGL=1</code> (software render path), Linux build of bad885d, JUCE 9.0.5, xvfb 1920×1200, editor 1500×900. The UI label reads "v1.0.0 dev". Audit ID IH1-B1-editor.</figcaption></figure>

<figure><img src="../out/IH1/shots/v6_fx_menu_1120x700.png" style="max-width:49%"> <img src="../out/IH1/shots/v6_presets_1120x700.png" style="max-width:49%"><figcaption>Figure 3 — Effect browser menu and preset browser at 1120×700 (same harness and build). The 1600×1000 and 2× variants, nested menu, clear dialog and grain engine views are in <code>out/IH1/shots/</code>.</figcaption></figure>

**Missing.** FL Studio capture with the OpenGL path on Windows (the formation looks different under GL): the editor at 100 % and 150 %, and the chain strip with more than 8 items.

## 6. Engineering status

| Topic | Status | Evidence |
|---|---|---|
| State | JSON: committed instances (hex id, string type, frozen params, enabled), macros, drafts (session only); malformed or hostile state fails safely (test) | `Session.cpp:494-512`; tests |
| Identity | **`R4nW`** / `Ih1x`, bundle `com.r4n.ih1` | `plugin/CMakeLists.txt:22-26` |
| Latency | Sum of the committed chain plus staged; spectral FX 2048 each; TruePeak safety adds latency; reported to the host | Engine.h; KNOWN_ISSUES |
| Real-time | Programs built off the audio thread; fresh processors de-clicked; soak and leak tools exist (`ih1_soak`) | Engine.h; tools |
| Tests | 183 doctest cases, UI test, host test, pluginval: all pass here. CI also runs ASan editor tests (V6 crash fix). | `out/IH1/*.log` |
| Known | No undo; Looper audio not saved; Filter/Wah resonance gain; chain strip overflow; CPU of formation | `docs/KNOWN_ISSUES.md` |

**Rename must preserve.**
- `R4nW`/`Ih1x`.
- The effect **type ID strings** (they are stored in projects and presets).
- The registry order within families (the "colour tier" relies on it).
- The JSON state schema.
- `Documents/IH1/Presets`. A rename of "IH1" should not move this folder silently.
- Launcher ID `r4n.ih1` and Inno key `{7B3E8C51-6A0D-4E7F-9B1C-1A2D3E4F5061}_is1`.

## 7. Decision page

| Track | Finding | Severity | Next action |
|---|---|---|---|
| **Naming** | Short code-name; mixed-case manufacturer code; "dev" in the UI label. | Low | Rename at display level; keep IDs and folders; remove "dev". |
| **UI** | Distinctive carousel plus formation field; tested by an automated UI test. | Info | Keep; FL capture with GL. |
| **Engine** | Commit workflow verified by tests; 67 effects. | – | **Keep.** For effects: **insufficient evidence** per effect until a listening pass; use `ih1_bank_audit` numbers as the baseline. |

**FL Studio listening test (≈15 min).**
1. On a vocal: audition and commit Vowel Morph, then Echo Matrix, then Reverb. Toggle S and M.
2. Reorder Echo Matrix before Vowel Morph while playing: any click?
3. Bypass Reverb: does the tail ring out?
4. Save, close and reopen FL: is the chain identical?
5. Load five factory presets (one per category) and note keep or reject per effect.
6. Watch FL's CPU meter with the editor open vs closed.

**Pending owner decisions.**
1. Meaning of "irreversible" (is delete allowed? undo?).
2. Effects to cut or rework after listening.
3. The UI "dev" label.
4. Naming.

## 8. Evidence index

| Claim | Evidence (bad885d) | Kind |
|---|---|---|
| Commit immutability, hand-over, reorder/delete, SOLO/MUTE, state round trip | `tests/*.cpp` test names; `work/out/IH1/ih1_tests.log` (183 passed) | Verified |
| Program snapshot re-applied on install | `core/include/ih1/engine/Engine.h` comments | Verified (code) |
| Persistence format | `core/src/model/Session.cpp:494-512` | Verified (code) |
| 67 effects / 70 registered (incl. hidden test FX) | `core/src/fx/RegisterAll.cpp`; README | Verified |
| No undo, Looper audio not saved | `docs/KNOWN_ISSUES.md:231-232` | Verified (doc) |
| UI test, host test, pluginval | `work/out/IH1/{uitest,hosttest,pluginval}.log` | Verified (Linux) |
| Per-effect sound quality | – | Unknown |
