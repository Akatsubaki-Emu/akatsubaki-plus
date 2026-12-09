# akatsubaki plus (formerly butō deck)

A plugin project for Akatsubaki Emu that enables DroidDeck and iDeck capabilities. Akatsubaki Emu remains the standalone host application; this repository contains optional extensions and does not replace or fork the core runtime.

## Licence

Akatsubaki Plus's original project code is licensed under the **GNU General Public License, version 3 or (at your option) any later version** (**GPL-3.0-or-later**). The complete licence text is in [LICENSE](LICENSE).

This project licence applies only to material that Akatsubaki Plus contributors are authorised to license. Third-party components retain their own licences, copyright notices, patent terms and redistribution obligations; this repository does not relicense them.

Akatsubaki Emu remains a separate GPL-2.0-only host project. Licensing Plus under GPL-3.0-or-later does not change the host's licence or automatically make a Plus component distributable as part of, or loadable by, that host. Any combined plugin/host distribution requires a separate compatibility review; a separate repository or `.akatsubakiPI` archive is not by itself a legal separation.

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
- **Additional ecosystem references:** WinNative, Bannerlator and DroidDeck-Components for Android runtime/packaging research; a32rt for Apache-2.0 ARM32 Linux translation research; D7VK for legacy Direct3D; DwarFS for split-licence read-only guest-image support; OpenCV and MediaPipe for optional XR hand/pose processing; Vulkan-Loader, shaderc, Vulkan-ValidationLayers and Vulkan-Tools for the Apache-2.0 Vulkan toolchain; Apache-2.0 Vulkan-Headers variants and glslang Apache-2.0 portions where selected. uruntime and Mesa Turnip remain Linux/Android-only references, not iOS backends.
- **External proprietary content:** Valve Steam client, Steamworks payloads and commercial games remain user-installed/external and are not bundled.
- **Additional runtime/graphics research:** KosmicKrisp, TinyGL, Softpipe, LLVMpipe, Lavapipe, Zink, virglrenderer, and optional CPU/compiler libraries including MIR, QBE, sljit, AsmJit, Capstone, Keystone, blink, libjit, lightrec, libdrc and Musashi.

These are proposed evaluations, not bundled or working features. Plus's own code is GPL-3.0-or-later, so GPL-3-compatible and Apache-2.0 components may be evaluated for an independently distributed Plus work after exact source and dependency review. GPL-3.0-only components can constrain a release containing them to GPL-3.0-only terms; AGPL-3.0 dependencies are excluded unless the owner explicitly accepts the stronger network-copyleft terms. MIT/BSD/zlib components are not Plus-only on licence grounds, and Linux/Android-only components are not iOS backends. StikDebug remains an external AGPL-3.0-or-later helper, StikJIT an external MPL-2.0 handoff, and MeloNX an unverified external reference; none is bundled. Madeira Wine ARM64EC is not Plus-only merely because it is LGPL-2.1-or-later; only GPL-3-affected fork material or an explicit product decision routes it to Plus. DroidDeck, iDeck, WinNative, Bannerlator and DroidDeck-Components project-authored code is GPL-3.0-or-later; that does not by itself force a GPL-3.0-only Plus release. **A plugin is not a licence workaround:** the standalone Akatsubaki Emu host remains GPL-2.0-only, so combining or distributing Plus payloads with that host still requires a separate compatibility and distribution review. A separate repository or `.akatsubakiPI` archive does not by itself establish legal separation. The plan distinguishes licence compatibility from iOS platform support and records the required provenance, security and acceptance gates.

See the **[full integration plan](docs/plan.md)** for the component-by-component roadmap and implementation checklist.

## Implementation status

The `.akatsubakiPI` package format is specified as a proposal. The importer, manifest validator, capability registry, package signing/trust model, installation UI, and runtime plugin activation are not yet implemented. The upstream integrations listed in the roadmap are also planned work; no implementation, build, release artifact or physical-device validation is claimed. Do not advertise package installation or these integrations as working until their respective implementations and acceptance tests are complete.
