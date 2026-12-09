# akatsubaki plus (formerly butō deck)

A plugin project for Akatsubaki Emu that enables DroidDeck and iDeck capabilities. Akatsubaki Emu remains the standalone host application; this repository contains optional extensions and does not replace or fork the core runtime.

## Standalone host boundary

Akatsubaki Emu and its Kenran Butō runtime remain independently usable without Akatsubaki Plus or any third-party plugin. Plugins may add optional interfaces, diagnostics, configuration and host-approved capabilities, but they must not become prerequisites for importing or launching guests.

The planned **ARM64e capability plugin** is an optional host-capability/diagnostics module. It does not turn an `arm64` process into `arm64e`, provide a new executable architecture slice, or deliver native code for dynamic loading. PAC-aware native implementations must be built into a compatible, Apple-signed host release. The base app must retain its normal `arm64` path when this plugin is absent.

## Plugin package format

The Akatsubaki plugin bridge must accept **.akatsubakiPI** installation packages. An .akatsubakiPI file is a standard ZIP archive whose filename extension has been changed from .zip to .akatsubakiPI; the archive bytes and ZIP structure remain unchanged.

The importer must validate the ZIP signature and central directory, enforce archive size and expansion limits, reject unsafe paths and malformed archives, validate the root manifest, check host/bridge compatibility and requested capabilities, preserve licence notices, and stage installation atomically. The extension alone is never proof that a file is a valid package.

See [AKATSUBAKIPI format specification](docs/AKATSUBAKIPI-FORMAT.md) for the proposed version 1 archive layout, manifest, validation pipeline, iOS execution constraints, lifecycle rules, error codes, and conformance tests.

## Integration roadmap

The project roadmap covers a modular gaming and device-integration ecosystem:

- **Host architecture and diagnostics:** optional ARM64e/PAC capability reporting, limited to capabilities already exposed by a compatible signed host build.
- **CPU and Windows compatibility:** Madeira FEXCore provenance research, Madeira Wine ARM64EC and madeira-d3d12.
- **Graphics and shaders:** MoltenVK, SPIRV-Cross, ANGLE component selection, Mesa software-renderer research and Vulkan/Metal feasibility.
- **Deck interface and input:** DroidDeck, iDeck and AntiMicroX behavior/component evaluation.
- **XR and tracking:** OpenXR SDK, WiVRn and OpenVINS.
- **Streaming and device tooling:** Sunshine and Android Debug Bridge (ADB).
- **Additional runtime/graphics research:** KosmicKrisp, TinyGL, Softpipe, LLVMpipe, Lavapipe, Zink, virglrenderer, and optional CPU/compiler libraries including MIR, QBE, sljit, AsmJit, Capstone, Keystone, blink, libjit, lightrec, libdrc and Musashi.

These are proposed evaluations, not bundled or working features. **A plugin is not a licence workaround:** components incompatible with the standalone GPL-2.0-only host must remain external/reference-only unless a qualified review establishes a valid independent distribution arrangement. The plan distinguishes licence compatibility from iOS platform support and records the required provenance, security and acceptance gates.

See the **[full integration plan](docs/plan.md)** for the component-by-component roadmap and implementation checklist.

## Implementation status

The `.akatsubakiPI` package format is specified as a proposal. The importer, manifest validator, capability registry, package signing/trust model, installation UI, and runtime plugin activation are not yet implemented. The upstream integrations listed in the roadmap are also planned work; no implementation, build, release artifact or physical-device validation is claimed. Do not advertise package installation or these integrations as working until their respective implementations and acceptance tests are complete.
