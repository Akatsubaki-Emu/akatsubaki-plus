# Akatsubaki Plus — Integration Plan

**Status:** Proposed roadmap; none of the components below should be described as integrated until their adapters, builds, tests and runtime acceptance evidence exist.

**Project licence:** Akatsubaki Plus original project code is licensed under **GPL-3.0-or-later**; see the root [LICENSE](../LICENSE). This is independent of the standalone Akatsubaki Emu host, which remains GPL-2.0-only.

This plan extends the existing Akatsubaki plugin project. Preserve the current `.akatsubakiPI` package-format proposal and its fail-closed import, quarantine, licensing and iOS execution rules in [AKATSUBAKIPI-FORMAT.md](AKATSUBAKIPI-FORMAT.md).

## 1. Goals

Bring the following upstream projects and component families into one coherent, modular feature roadmap:

- Madeira FEXCore
- Madeira Wine ARM64EC
- madeira-d3d12
- MoltenVK
- SPIRV-Cross
- ANGLE (Apache-2.0-licensed parts only)
- DroidDeck
- iDeck
- AntiMicroX
- OpenXR SDK
- WiVRn
- OpenVINS
- Sunshine
- ADB (Android Debug Bridge)
- Optional ARM64e host-capability and pointer-authentication diagnostics plugin

The intended result is a modular gaming, compatibility, controller, streaming and XR ecosystem. This is an integration plan, not a commitment to bundle every upstream project into the iOS app. Each component must first pass platform, architecture, licence, security and maintenance review.

## 2. Component responsibilities

| Component | Planned responsibility | Integration boundary |
| --- | --- | --- |
| Madeira FEXCore | x86-64 Linux user-mode instruction translation to ARM64 | CPU execution backend; keep separate from Windows API compatibility and graphics |
| Madeira Wine ARM64EC | Windows API/runtime compatibility for supported ARM64EC and x86-64-on-ARM64 workloads | Wine process/runtime adapter; prove the exact ARM64EC ABI and upstream build target rather than assuming ordinary Wine ARM64 support is equivalent |
| madeira-d3d12 | D3D12 compatibility/translation work | Separate D3D12 backend; validate API coverage and its exact relationship to Wine, Vulkan and Metal |
| MoltenVK | Vulkan-to-Metal implementation | Vulkan backend candidate; Apple-platform feature/extension coverage and licence gate |
| SPIRV-Cross | SPIR-V reflection and shader translation/cross-compilation | Shader toolchain/library used by the graphics backend; preserve source-language and resource-layout semantics |
| ANGLE (Apache-2.0-licensed parts only) | OpenGL ES / EGL compatibility layer | Evaluate only the specifically identified Apache-2.0-licensed components; keep the enabled backend/dependency closure explicit and isolated from incompatible GPL-2.0-only combined distribution unless separately approved |
| DroidDeck | GPL-3.0-or-later for project-authored source; each bundled component keeps its own licence | Plus-only source/reference candidate; do not wholesale port the Android app. Select only individually cleared components and preserve payload licences. |
| iDeck | GPL-3.0-or-later for iDeck-authored additions, Madeira Converter Exception only where granted; imported upstream files retain original licences | Plus-only for authored additions; individually re-evaluate upstream files and select non-overlapping components rather than maintaining two UI stacks. |
| AntiMicroX | Controller-to-keyboard/mouse mapping and profiles | Input mapping adapter; reuse the existing host input/event routing and preserve press/release lifecycle |
| OpenXR SDK | OpenXR API/runtime integration contracts | XR API layer; SDK presence alone is not an OpenXR runtime |
| WiVRn | Wireless PC-VR streaming/client ecosystem | Optional XR transport/backend; validate protocol, latency, codecs, discovery and platform support |
| OpenVINS | Visual-inertial odometry and pose estimation | Optional tracking subsystem; isolate camera/sensor access, calibration and pose timestamps |
| Sunshine | Game-streaming host/server interoperability | Remote-streaming host integration; do not assume the iOS app can or should host Sunshine |
| ADB | Android device discovery, debugging and file/command bridge | Optional external-device tooling; isolate transport and command permissions, and do not bundle an unrestricted shell |
| ARM64e capability plugin | Optional host capability reporting, PAC-aware diagnostics and configuration for explicitly exposed host APIs | Declarative `.akatsubakiPI` plugin only; no ABI conversion, downloaded native code or dependency from the standalone host app |

## 3. Target architecture

Keep the following layers independent and connected through narrow, versioned interfaces:

1. **CPU and guest execution:** Kenran Butō owns guest CPU state, memory, process lifecycle, ABI and backend selection. FEXCore is one candidate x86-64 Linux translator; it must not duplicate or silently replace the interpreter/AOT fallback. Box64 or another translator remains an alternative backend, not a second engine executing the same process.
2. **Windows compatibility:** Wine owns Win32/NT compatibility. ARM64EC support is a distinct ABI/loader/dispatch problem and must be validated with real PE fixtures, imports, thunking and mixed-architecture calls. Proton or Steam-specific components are a later optional layer, not a prerequisite for basic Windows applications.
3. **Graphics:** Keep guest API frontend, shader translation, Vulkan implementation and host presentation separate. Evaluate ANGLE and SPIRV-Cross as focused components. Treat madeira-d3d12 as an independent D3D12 route. MoltenVK is only a Vulkan-to-Metal candidate when the required Vulkan feature set is genuinely exposed on the target OS/device.
4. **Input and deck UX:** DroidDeck/iDeck contribute reusable interface and handheld interaction ideas/components. AntiMicroX contributes mapping concepts. Route all input through one canonical event pipeline with focus, cancellation, disconnect and cleanup semantics.
5. **XR and tracking:** OpenXR SDK defines API contracts; a functioning runtime is still required. WiVRn is a candidate transport/streaming path. OpenVINS is an optional pose-estimation component, not a substitute for OpenXR runtime/device integration.
6. **Streaming and external devices:** Sunshine interoperability and ADB are separate optional services. Keep host/server responsibilities outside the iOS guest process where appropriate; use explicit pairing, authentication and user consent.

### ARM64e capability plugin boundary

The ARM64e work belongs in the optional Akatsubaki Plus plugin layer, not as a prerequisite or replacement for Akatsubaki Emu/Kenran Butō.

- The current app's generated `project.yml` sets `ARCHS: arm64`. Keep that as the supported app ABI unless a separately verified Apple toolchain, signing and distribution path authorises another target. Do not infer an `arm64e` app slice from the device CPU's pointer-authentication hardware.
- Treat ARM64e/PAC as a host ABI and platform-interoperability concern, distinct from the guest x86-64-to-ARM64 translator. Do not route x86-64 guest instructions through an ARM64e-specific guest ISA.
- The optional plugin may report host capability/version information, expose diagnostics, select configuration for capabilities already compiled into the signed host app, and explain why a capability is unavailable.
- The plugin must not convert the host process ABI, inject or download executable code, patch signed binaries, bypass code signing, or assume that a package can add an `arm64e` architecture slice at runtime.
- Any PAC-aware native implementation, pointer-authentication intrinsic or architecture-specific code must be compiled and linked into a compatible signed host build under Apple's supported toolchain and distribution rules. The plugin can only negotiate an existing host API.
- Keep the normal `arm64` interpreter and AOT fallback operational when the plugin is absent, invalid, outdated or incompatible. No guest workload may require the plugin.
- Until the package importer and bridge support activation, the proposed plugin remains quarantined/inactive; do not claim it is installable or operational.

**Acceptance tests:** plugin absent versus present; host API/version mismatch; PAC capability unavailable; malformed or over-privileged manifest; no native payload execution; safe fallback to the standalone `arm64` path; and host-build verification for any PAC-aware native code.

## 4. Phased implementation order

### Phase 0 — Inventory, provenance and admission gates

- Identify the exact upstream repository, owner, licence, release/tag/commit and maintenance status for every named project.
- Resolve whether each Madeira-named project is an upstream branch, maintained fork, patch set or independent implementation. Record canonical URLs and immutable commit IDs.
- Read complete licences, file-level exceptions, submodules, generated sources, bundled assets and transitive dependencies. Record SPDX expressions and notices in the project inventory.
- Produce an architecture-fit matrix for iOS/iPadOS, macOS, Linux and Android separately. Mark each feature as native, portable with an adapter, external service, unsupported or research-only.
- Build a dependency graph and identify duplicate responsibilities before importing source.
- Reject or quarantine any candidate whose provenance, licence, security posture or platform requirements cannot be verified.

**Exit criteria:** every candidate has a pinned source, documented role, licence/provenance record, target-platform assessment and explicit accept/reject/defer decision.

### Phase 1 — Deck UX and input foundation

- Compare DroidDeck and iDeck against the existing app/plugin UI and choose only components that add distinct value.
- Define a stable plugin-facing UI, overlay, controller and profile API. Do not expose private host internals.
- Adapt AntiMicroX mapping concepts to the existing input event model; preserve keyboard, pointer, touch and controller event semantics.
- Add profile import/export, validation, safe defaults and per-game mapping selection.
- Test focus loss, app suspension, controller disconnect, touch cancellation, key-up synthesis, axis clamping and queue saturation.

**Exit criteria:** one coherent deck interface and one input pipeline; no duplicated input managers or unbounded event queues.

### Phase 2 — CPU and Windows compatibility foundations

- Audit Madeira FEXCore independently from other FEXCore revisions. Verify exact source history, licence changes, patches, Apple ARM64 build support and all Linux host assumptions.
- Define a minimal FEX adapter over existing guest memory, process/thread, signal, TLS, futex, syscall, executable-memory and lifecycle services.
- Compare FEXCore against the existing interpreter/AOT path using identical deterministic guest workloads. Keep backend selection explicit and per-process.
- Audit Madeira Wine ARM64EC source and establish exactly which guest formats and ABIs it supports. Add PE loader, ARM64EC metadata, import/thunk and mixed-architecture conformance fixtures before runtime integration.
- Bring up small console applications before graphical programs. Keep unsupported APIs deterministic and observable.

**Exit criteria:** repeatable guest process execution with ABI tests, differential CPU results, bounded memory, correct cleanup and no unsupported API reported as successful.

### Phase 3 — Graphics and D3D12

- Define graphics capability negotiation and a backend-neutral resource, synchronization and presentation contract.
- Evaluate SPIRV-Cross for shader reflection/translation needs and ANGLE for the specific GLES/EGL compatibility requirements demonstrated by workloads.
- Audit madeira-d3d12 as a separate implementation. Establish whether it is a D3D12 frontend, translation layer, fork or patch set; map its dependencies and API coverage.
- Evaluate MoltenVK on actual supported iOS/iPadOS targets, including required Vulkan extensions, synchronization, memory model, descriptor features, shader formats and performance.
- Do not assume desktop Vulkan parity or that MoltenVK plus SPIRV-Cross automatically provides a complete D3D12 implementation.
- Retain the existing native Metal presentation path as a fallback and avoid parallel frame stores/render loops.

**Exit criteria:** deterministic graphics conformance tests, validated resource lifetime/synchronization, feature-based backend admission, guest-generated frames displayed on target hardware and reproducible performance measurements.

### Phase 4 — Streaming and Android device tooling

- Define a secure remote-streaming protocol boundary and determine whether Sunshine is an external host, a separately deployed service or a reusable protocol reference. Do not embed a desktop server into iOS by assumption.
- Evaluate ADB as an opt-in external-device bridge with explicit device pairing, command allowlists, user-visible permissions and bounded transfers.
- Separate ADB transport from Android guest emulation; ADB access to a physical Android device does not implement an Android guest.
- Add authentication, session expiry, disconnect handling, data minimisation and audit logs before exposing remote control.

**Exit criteria:** authenticated connection lifecycle, explicit user consent, transfer limits, command policy tests and no accidental exposure of host shell or device credentials.

### Phase 5 — OpenXR, WiVRn and OpenVINS

- Establish whether the target is an OpenXR application client, an OpenXR runtime, or a remote XR streaming client. These are different deliverables.
- Audit OpenXR SDK platform/build support and identify the actual runtime implementation required for each target.
- Evaluate WiVRn protocol and client/server responsibilities, codec availability, transport latency, reprojection requirements and device discovery.
- Evaluate OpenVINS only where camera/IMU access, calibration, sensor timestamps and pose quality are available. Keep sensor permissions explicit and tracking isolated from rendering.
- Define coordinate systems, units, handedness, reference spaces, prediction timestamps, frame pacing and loss/recovery behavior.
- Integrate XR only after ordinary display, input, graphics and streaming lifecycle contracts are stable.

**Exit criteria:** validated pose and frame timing, tracked-device lifecycle, reproducible latency/quality measurements and a real OpenXR runtime/client path on the named target device.

### Phase 6 — Packaging, plugin bridge and release

- Expose only supported, versioned capabilities through the existing `.akatsubakiPI` manifest and plugin bridge.
- Keep downloaded packages quarantined and inactive until archive validation, compatibility checks, licence/provenance review and explicit capability approval complete.
- Do not use plugins to bypass iOS code-signing, executable-memory, App Store or platform security restrictions. Native executable code must be included through an approved signed host build/distribution path.
- Keep third-party notices and source/provenance records available to users.
- Publish per-platform feature matrices. A feature is enabled only after its adapter, dependency, build, tests and target-device acceptance all pass.

**Exit criteria:** reproducible builds, package conformance tests, licence inventory, secure update/removal behavior, release notes and verified artifacts for each supported platform.

## 5. Licensing and distribution policy

No third-party licence is changed by this plan. Akatsubaki Plus's own original code is GPL-3.0-or-later. The following checks are mandatory before third-party source is copied, linked, bundled, distributed or exposed through a plugin. A dependency's compatibility with Plus does not automatically establish compatibility with a combined distribution involving the separate GPL-2.0-only Akatsubaki Emu host:

- Madeira FEXCore: verify the exact commit and all Madeira modifications. GPL-3.0-or-later modifications are within Plus's project-licence family and may be considered for an independently distributed Plus build after provenance, dependency-closure and platform review. They remain incompatible with the separate GPL-2.0-only host if the resulting distribution is one combined work; a plugin archive is not an automatic cure.
- Madeira Wine ARM64EC and madeira-d3d12: audit each repository and every submodule/file exception independently. LGPL-2.1-or-later material may be compatible with Plus subject to LGPL compliance; GPL-3-affected madeira-d3d12 material may be considered for an independently distributed Plus build under GPL-3.0-or-later. Do not infer licence from the Wine name or another upstream fork.
- MoltenVK: Apache-2.0 is compatible with GPL-3.0; it may be evaluated for an independently distributed Plus build after exact revision, notices, patent terms and dependency closure are checked. It remains a separate compatibility gate for any combined distribution with the GPL-2.0-only host.
- SPIRV-Cross: Apache-2.0 is compatible with GPL-3.0; it may be evaluated for an independently distributed Plus build after exact upstream revision, enabled transitive dependency closure and generated code are checked. A combined GPL-2.0-only host distribution remains separately gated.
- ANGLE: inventory BSD-3-Clause and Apache-2.0 files and their complete dependency closure. Both licence families can be evaluated for a GPL-3.0-or-later Plus distribution; do not infer the licence of the whole tree from selected files. A combined GPL-2.0-only host distribution remains separately gated.
- DroidDeck/iDeck, AntiMicroX, OpenXR SDK, WiVRn, OpenVINS, Sunshine and ADB: record exact repositories, revisions, licences, notices, patents, bundled dependencies and redistribution obligations individually. GPL-3-compatible and Apache-2.0 material can be considered for Plus; If a GPL-3.0-only dependency is selected, it may constrain the combined Plus release to GPL-3.0-only. The current DroidDeck, iDeck, WinNative, Bannerlator and DroidDeck-Components project-authored sources are GPL-3.0-or-later, not GPL-3.0-only; their payloads keep their own licences. Platform and runtime gates remain independent.
- Preserve all upstream copyright and licence notices. Do not relicense third-party code or omit source/relinking obligations where applicable.
- If an incompatible component is useful only as a protocol reference, design reference or external tool, document that boundary and do not copy/link its code.

## 5A. Expanded licence and platform routing

The following inventory routes candidates between the separate GPL-2.0-only host and GPL-3.0-or-later Plus. Plus's licence permits GPL-3-compatible and Apache-2.0 dependencies to be evaluated for an independent Plus distribution, subject to exact-source and dependency review. **It does not relicense third-party code or cure compatibility with a combined GPL-2.0-only host distribution.** An `.akatsubakiPI` archive, dynamic-loading boundary or separate repository is not by itself proof of legal separation.

| Project / component | Licence/platform screening | Plus disposition |
|---|---|---|
| Madeira FEXCore pinned fork | GPL-3.0-or-later changes in pinned core | Candidate for independently distributed Plus builds after exact fork, dependency and iOS audit; do not combine with the GPL-2.0-only host without separate compatibility review. |
| Madeira Wine ARM64EC | LGPL-2.1-or-later material is not automatically GPL-2.0-incompatible; fork-specific patches and dependencies need exact audit | Not Plus-only on LGPL grounds. Eligible for standard-edition review if exact selected files and dependency closure remain GPL-2-compatible and LGPL obligations are met; route to Plus only for GPL-3-affected modifications or an explicit product boundary. Host-combined packaging remains a separate review. |
| madeira-d3d12 | GPL-3-affected fork material / source closure not cleared | Candidate for independent Plus distribution under GPL-3 terms after exact fork and dependency audit; not automatically distributable with the GPL-2.0-only host. |
| MoltenVK | Apache-2.0 | Eligible licence family for an independent GPL-3.0-or-later Plus build after exact revision, notices, patent terms and dependency audit; combined host distribution remains gated. |
| SPIRV-Cross | Apache-2.0 | Eligible licence family for an independent GPL-3.0-or-later Plus build after dependency-closure audit; combined host distribution remains gated. |
| ANGLE BSD-3-Clause core | Compatible licence family where the complete selected closure is BSD-compatible | Prefer compatible core candidate in the base-app matrix. Plus may hold UI/configuration adapters only; exclude Apache-2.0 and other incompatible third-party components. |
| ANGLE Apache-2.0 components | Apache-2.0 | Eligible licence family for an independent GPL-3.0-or-later Plus build after per-file and dependency audit; combined host distribution remains gated. |
| DroidDeck / iDeck | Fork-specific licensing, Android/Linux assumptions and overlap with host UI | Evaluate reusable UI concepts and individually cleared files; no wholesale import. Keep one overlay/navigation system and one input event pipeline. |
| AntiMicroX | GPL-3.0-or-later | Candidate for Plus controller mapping after exact revision, dependency and platform audit; keep combined GPL-2.0-only host distribution separately gated. |
| OpenXR SDK | Apache-2.0; SDK alone is not an XR runtime | Eligible Plus SDK candidate after exact dependency and platform audit. A real runtime and target-platform support are separate requirements; combined host distribution remains gated. |
| WiVRn | Platform assumptions and GPL-3-affected distribution review required | Optional external XR streaming/client interoperability research; do not assume Linux/Android stack is an iOS client. |
| OpenVINS | GPL-3-affected candidate and sensor/platform constraints | Candidate for independent Plus tracking component after exact licence/dependency and sensor/platform audit; not for the GPL-2.0-only host absent separate permission. |
| Sunshine | GPL-3.0-affected host/server project and desktop-oriented responsibilities | GPL-3-compatible Plus-side interoperability candidate, but retain host/server as an external service unless iOS role and exact source closure are proven; combined host distribution remains gated. |
| ADB | Apache-2.0 | Eligible Plus-side tooling candidate after exact dependency and platform audit; consider an external user-installed platform-tools workflow first. Use explicit pairing and command allowlists; combined host distribution remains gated. |
| KosmicKrisp | macOS Apple Silicon / Metal 4 implementation; no established iOS backend | Research/reference only; not an iOS plugin target until upstream supports iOS and exact files are cleared. |
| Mesa Softpipe | Mixed per-file licensing; compatible files require exact selection | Potential software-rendering adapter; test iOS build feasibility and disable LLVM JIT paths if a no-JIT renderer is required. |
| Mesa LLVMpipe / Lavapipe | Mixed Mesa licensing plus LLVM/JIT dependencies | Research-only until exact source/dependency closure, executable-memory model and iOS performance are proven. |
| Mesa / Zink | Mixed per-file licensing; requires host Vulkan implementation | Conditional graphics research; Zink is not Vulkan-on-Metal and does not solve the MoltenVK licence gate. |
| TinyGL | MIT on reviewed upstream; fork identity and iOS support need confirmation | Optional low-feature software-renderer research; not a replacement for Metal. |
| virglrenderer | MIT project licence; Mesa-derived files and graphics dependencies need review | Candidate for QEMU virtual-GPU route, but not a native Metal renderer or ready iOS backend. |
| OpenXR + WiVRn + OpenVINS | SDK, runtime, transport and tracking are distinct components | No single XR plugin is sufficient. Require a real runtime/client, sensor permissions, frame/pose timing and hardware validation. |
| Sunshine + ADB | External host/server and external-device tooling | Keep as separate opt-in network/device services with authentication, pairing, consent and command restrictions. |

### Component-family candidates already assigned to the standalone app matrix

MIR, QBE, sljit, AsmJit, Capstone, Keystone, blink, libjit, lightrec, libdrc, Musashi, SDL2/SDL3, libslirp and zstd are recorded in the Akatsubaki Emu GPL-2.0-only component matrix as candidate libraries or tools. Plus should consume only host-published, versioned capabilities; it must not vendor a second copy or create competing CPU, graphics, input, network or storage managers.

`[[clang::musttail]]` is a project-authored interpreter technique, not an upstream plugin. Apple `csops`, `CS_DEBUGGED`, EAGL and other SDK interfaces are platform APIs, not redistributable third-party libraries. A `stikdebug://` URL handoff is distinct from copying or bundling any external StikJIT implementation.

**Repository licensing status:** the root `LICENSE` now contains the verbatim GNU GPL version 3 text. Akatsubaki Plus's original project code is declared **GPL-3.0-or-later** in the README. This declaration does not relicense third-party payloads: preserve their original licence texts, copyright notices, patent terms and source obligations. Review the complete dependency closure and the host/plugin distribution boundary before shipping packages.

## 5B. Additional components identified from the DroidDeck/iDeck ecosystem

The following projects extend the original roadmap. They are classified by actual component role and licence, not by the licence of the app that references them. All remain candidates or references; none is approved for bundling or represented as an iOS-ready backend.

| Project / component | Licence screening | Plus disposition and technical boundary |
|---|---|---|
| [WinNative](https://github.com/WinNative-Emu/WinNative) | GPL-3.0-or-later project; component credits identify separately licensed dependencies such as SDL3 (zlib) and MIT frame-generation code | Plus reference-only for Android UX, frame-generation and controller research. Do not wholesale port its Android app or infer that every bundled component is GPL-3.0. |
| [Bannerlator](https://github.com/The412Banner/Bannerlator) | GPL-3.0-or-later project; individual upstream components retain their own licences | Plus reference-only for Android Wine/Box64 integration, controller support and streaming/game-runtime ideas. Inspect the component-level licence inventory before reusing any file. |
| [DroidDeck-Components](https://github.com/Droid-Deck/DroidDeck-Components) | Repository build/patch infrastructure is GPL-3.0-or-later; published Wine/FEX/DXVK/VKD3D/VR payloads have component-specific licences | Plus research/reference only. Every payload needs its own immutable source revision, checksum, licence and corresponding-source record; the repository licence does not automatically relicense all payloads. |
| [D7VK](https://github.com/WinterSnowfall/d7vk) | zlib/libpng | Not Plus-only on licence grounds; track in the standard app matrix as a legacy D3D3/5/6/7-to-Vulkan candidate. It still depends on a viable Vulkan backend and Wine/Windows compatibility. |
| [DwarFS](https://github.com/mhx/dwarfs) reader libraries | MIT for reader libraries; GPL-3.0 for writer/rewrite libraries | MIT reader code may be evaluated for the standard app after dependency review. GPL-3.0 writer/rewrite tools belong only in a separately distributed Plus/build-tool context; never link them into the GPL-2.0-only host. |
| [uruntime](https://github.com/VHSgunzo/uruntime) | MIT | External packaging reference only: its AppImage/RunImage launch model targets Linux and is not an iOS runtime. No Plus code port is proposed. |
| Mesa Turnip / Freedreno | Mesa file-level mixed licensing; exact files and patches determine the terms | External Android/Adreno reference only. It targets Adreno/Linux GPU stacks, not Apple's iOS GPU driver interface. Do not package it as an iOS graphics backend. |
| [OpenCV](https://github.com/opencv/opencv) | Apache-2.0 | Plus-only evaluation for optional camera/image processing; check selected modules, iOS frameworks, binary size, privacy and sensor permission requirements. |
| [MediaPipe](https://github.com/google-ai-edge/mediapipe) | Apache-2.0 | Plus-only evaluation for optional hand/pose tracking; audit model assets, transitive dependencies and iOS performance/permissions. |
| Valve Steam client, Steamworks components and commercial games | Proprietary terms | External/user-installed only. Do not bundle or redistribute Valve client binaries, games, account data or proprietary SDK payloads in either edition. |

| [a32rt](https://github.com/zw3rk/a32rt) | Apache-2.0 | Plus-only licence candidate for ARM32 Linux guest research; not suitable as a current iOS backend because its host/runtime assumptions are Linux-specific. |
| [StikDebug](https://github.com/StikDebug/StikDebug) | AGPL-3.0-or-later | Excluded external debugger/JIT helper. Do not include it in Plus without an explicit owner decision accepting AGPL obligations. |
| [StikJIT](https://github.com/StikDebug/StikJIT) | MPL-2.0 | External handoff/reference only; no implementation-source reuse until exact file and secondary-licence terms are reviewed. |
| [MeloNX](https://github.com/emuPlace/MeloNX) | Unverified; the referenced repository path was unavailable during this audit | External iOS-emulator architecture reference only; no source reuse or Plus integration approved. |
| [Vulkan-Loader](https://github.com/KhronosGroup/Vulkan-Loader) | Apache-2.0 for most files; more-permissive exceptions | Plus-only evaluation for Vulkan runtime dispatch; audit per-file exceptions and dependencies. |
| [shaderc](https://github.com/google/shaderc) | Apache-2.0 | Plus-only shader compiler candidate; pin glslang/SPIRV-Tools and preserve every notice. |
| [Vulkan-ValidationLayers](https://github.com/KhronosGroup/Vulkan-ValidationLayers) | Apache-2.0 for most files | Plus-only development/debug tooling; do not ship in production unless needed. |
| [Vulkan-Tools](https://github.com/KhronosGroup/Vulkan-Tools) | Apache-2.0 | Plus-only development/diagnostic tools; not a required runtime dependency. |
| [Vulkan-Headers](https://github.com/KhronosGroup/Vulkan-Headers) | Apache-2.0 OR MIT per file | Plus-only when Apache-2.0-licensed variants are selected; choose the MIT alternative for the standard edition where the file's SPDX grant permits it. |
| [glslang](https://github.com/KhronosGroup/glslang) | Mixed BSD-3-Clause, BSD-2-Clause, MIT and Apache-2.0 portions | Plus-only for Apache-2.0 preprocessor/files; compatible BSD/MIT files remain standard-edition candidates after exact source selection. |
### Release-level licence constraints

Plus's own original code remains GPL-3.0-or-later. A release that combines it with a GPL-3.0-only component (for example DroidDeck-derived GPL-3.0 source, WinNative, Bannerlator or GPL-3.0-only DwarFS writer code) may need to be distributed under GPL-3.0-only terms for the combined covered work. Apache-2.0 dependencies can be evaluated with GPL-3.0-or-later Plus code, subject to their notices, patent terms and dependency closure. AGPL-3.0 projects are not automatically accepted into Plus: they may impose AGPL network-copyleft terms on the combined work, so keep McSema and ZinkKrisp out unless the owner explicitly approves that licence consequence. MPL-2.0/StikJIT remains an external handoff/reference unless the exact files and secondary-licence terms are separately reviewed.

**No plugin workaround:** Plus's separate GPL-3.0-or-later licence does not make GPL-3/Apache-2.0 code automatically distributable as part of the GPL-2.0-only host. A .akatsubakiPI package, separate repository, dynamic-loading boundary or optional feature flag is not by itself proof of a legally independent work. Do not bundle incompatible payloads in the host's plugin package pending qualified review of the exact code relationship and distribution model.

## 6. Cross-cutting security and quality requirements

- Pin immutable commits and produce reproducible dependency manifests and build inputs.
- Treat plugin manifests, archives, shader inputs, network peers, ADB commands and guest data as untrusted.
- Apply archive, memory, CPU, queue, file-transfer and network resource limits.
- Keep privileged host operations behind narrow user-consented interfaces.
- Use deterministic fixtures, fuzzing, malformed-input tests and differential testing for parsers and guest-facing APIs.
- Test lifecycle transitions: launch, suspend, resume, disconnect, cancellation, crash, update, rollback and removal.
- Measure startup, frame time, input latency, streaming latency, memory, battery and thermal behavior on named hardware.
- Report host tests, simulator builds, device builds, artifacts and physical-device runs as separate evidence categories.

## 7. Tracking checklist

- [ ] ARM64e capability plugin remains optional, declarative and compatible with the standalone ARM64 host
- [ ] Exact upstream repositories, commits and licences recorded for all named components
- [ ] Dependency graph and platform matrix reviewed
- [ ] DroidDeck/iDeck component selection documented
- [ ] Unified controller mapping and lifecycle tests complete
- [ ] Madeira FEXCore ABI adapter and differential tests complete
- [ ] Madeira Wine ARM64EC PE/ABI compatibility fixtures complete
- [ ] madeira-d3d12 API and backend decision verified
- [ ] SPIRV-Cross shader conformance tests complete
- [ ] ANGLE Apache-2.0 component selection, dependency closure and GPL-2.0-only distribution boundary approved
- [ ] MoltenVK target-device feature and licence gates approved
- [ ] Sunshine interoperability and secure streaming lifecycle tested
- [ ] ADB pairing, permissions and command policy tested
- [ ] OpenXR runtime/client architecture selected and validated
- [ ] WiVRn transport and latency tests complete
- [ ] OpenVINS sensor calibration and pose-quality tests complete
- [ ] .akatsubakiPI capability declarations and quarantine flow updated
- [ ] Licence notices, provenance and release artifacts verified
- [ ] Per-platform end-to-end acceptance evidence recorded

## 8. Current implementation status

At the time this plan is added, the repository README describes Buto-deck as a plugin project and the package specification describes the `.akatsubakiPI` format as a proposal. The importer, capability registry, signing/trust model, installation UI and runtime activation are explicitly not complete in that specification.

No implementation, build, test, release artifact or physical-device execution for the components in this roadmap is claimed by this document.
