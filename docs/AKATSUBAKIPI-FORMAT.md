# Akatsubaki Plugin Installation Package (.akatsubakiPI)

**Status:** Version 1 format proposal for the Buto-deck / Akatsubaki plugin bridge  
**Container:** Standard ZIP archive. The .akatsubakiPI suffix replaces .zip without changing the archive bytes.

## 1. Purpose

An .akatsubakiPI file is an installable Akatsubaki Emu plugin package. It is an ordinary ZIP-compatible archive with a dedicated extension. Renaming a ZIP to .akatsubakiPI does not convert, recompress, encrypt, sign, or otherwise modify it.

The bridge must validate the archive structure and contents. It must never trust the extension alone.

## 2. Version 1 package layout

A package has exactly one manifest at its archive root:

    ExamplePlugin.akatsubakiPI
    ├── manifest.json
    ├── Plugin/       (optional supported extension payload)
    ├── Resources/    (optional images, layouts, translations, data)
    └── Licenses/     (optional applicable licence texts and notices)

Only manifest.json is mandatory. Empty directories are not meaningful. The bridge must not require optional directories to exist.

## 3. Manifest

The root manifest.json is UTF-8 JSON. Version 1 requires these fields:

| Field | Type | Meaning |
|---|---|---|
| formatVersion | integer | Must be 1 |
| identifier | string | Stable reverse-DNS plugin identifier |
| name | string | Human-readable plugin name |
| version | string | Plugin version; SemVer recommended |
| minimumHostVersion | string | Minimum compatible Akatsubaki version |
| entryKind | string | Declared payload kind; must be supported by host |
| capabilities | array of strings | Requested versioned bridge capabilities |
| license | string | SPDX identifier for the package's declared licence |

Optional fields may include description, publisher, homepage, icon, supportedPlatforms, maximumBridgeVersion, dependencies and checksums.

Example manifest:

    {
      "formatVersion": 1,
      "identifier": "org.example.controller-layouts",
      "name": "Controller Layouts",
      "version": "1.0.0",
      "minimumHostVersion": "1.0.0",
      "entryKind": "resource-bundle",
      "capabilities": ["input.layout.v1", "hud.overlay.v1"],
      "license": "GPL-3.0-or-later",
      "supportedPlatforms": ["ios"]
    }

This example is illustrative. The host must publish the authoritative capability identifiers, payload kinds, version rules, and manifest schema before third-party packages are treated as compatible.

Unknown optional fields should be ignored for forward compatibility. Unknown required fields, unsupported format versions, malformed JSON, duplicate JSON keys, invalid identifiers, or unsupported capability requests must fail closed with a useful diagnostic.

## 4. Import and validation pipeline

1. **File admission:** accept the .akatsubakiPI extension case-insensitively. Enforce a configurable maximum input size before reading the complete file.
2. **Container verification:** inspect ZIP signatures and central-directory records. Do not rely on extension or MIME type. Reject non-ZIP files, encrypted entries, unsupported compression methods, malformed archives, multi-disk archives, and inconsistent local/central headers.
3. **Resource limits:** enforce limits for entry count, total expanded bytes, per-entry expanded bytes, path length, and compression ratio. Detect integer overflow and ZIP bombs.
4. **Path safety:** reject absolute paths, drive-letter paths, ambiguous backslash paths, NUL bytes, dot/dot-dot traversal, duplicate normalized paths, case-colliding paths on case-insensitive filesystems, symlinks, and special files unless a future format version explicitly permits them.
5. **Manifest validation:** require exactly one root manifest.json; parse strictly; validate required fields, identifiers, versions, payload declaration, and capability requests.
6. **Compatibility checks:** check host version, platform, bridge API versions, dependencies, and each requested capability before installation.
7. **Integrity and provenance:** verify declared per-file digests when present. A digest detects changes relative to a trusted manifest, but does not authenticate the publisher. Publisher signatures and key distribution require a separately specified signing scheme. Do not treat unsigned packages as publisher-authenticated.
8. **Licence review:** require a valid SPDX `license` identifier for the package's own code; retain applicable licence texts and copyright notices in `Licenses/` and provide a `THIRD_PARTY_NOTICES.md` inventory for every bundled third-party component. Record exact source revisions and provenance. The manifest declaration does not override file-level or dependency licences, and must not claim GPL-3.0-or-later for third-party material that is GPL-3.0-only or differently licensed. Do not silently relicense payloads.
9. **Staging:** extract only validated regular files into a temporary app-controlled staging directory. Never execute code during import. Commit the staged package atomically only after all checks pass; clean up on failure.
10. **Registration:** register the plugin as inactive. Host activation and permission flows decide whether it can run.

## 5. Runtime and iOS constraints

- An .akatsubakiPI package is a container, not permission to load arbitrary executable code.
- The iOS host must only activate payload kinds permitted by the target OS, distribution model, signing, entitlements, and declared extension architecture.
- Do not use downloaded scripts, native libraries, dylibs, or executable payloads to work around iOS code-signing or executable-memory restrictions.
- Prefer declarative resources and host-provided, versioned capabilities. Native extensions must be built, signed, embedded, and distributed through an approved host build pipeline.
- Android-specific code and Android framework dependencies must not be loaded into the iOS process. Use platform-neutral contracts and platform-specific adapters.
- A separate process, app extension, or archive boundary does not by itself resolve licence compatibility or platform policy.

## 6. Installation, update, and removal

- Install into a versioned, app-controlled plugin directory; never overwrite an existing installation before the new package validates.
- Identify a plugin by identifier, not filename or display name.
- Treat an update as a new staged installation. Check identifier continuity, version policy, dependencies, and compatibility before switching the active version.
- Reject identifier collisions and downgrade attempts unless the user explicitly approves a supported rollback.
- Preserve user data separately from package contents.
- Deactivate before removal. Do not delete user data without explicit confirmation.
- Imported packages remain inactive until the user approves requested capabilities.

## 7. Error reporting

Return structured, actionable errors, including:

- invalid_container
- archive_limit_exceeded
- unsafe_archive_path
- invalid_manifest
- unsupported_format_version
- unsupported_payload_kind
- host_version_incompatible
- bridge_version_incompatible
- capability_not_supported
- dependency_missing
- integrity_check_failed
- licence_review_required
- platform_policy_blocked

Diagnostics must not expose private filesystem paths, secrets, or untrusted manifest strings as executable markup.

## 8. Required conformance tests

The importer is not complete until tests cover:

- A valid ZIP renamed to .akatsubakiPI imports without modifying its bytes.
- Wrong extension, non-ZIP content, truncated ZIP, corrupt central directory, encrypted entries, and unsupported compression.
- Missing, duplicate, malformed, or unsupported-version manifest.
- Path traversal, absolute paths, duplicate normalized paths, symlinks, and case collisions.
- ZIP bombs, excessive entry counts, oversized expanded content, and integer-overflow boundaries.
- Unsupported capabilities, incompatible host/API versions, missing dependencies, and platform-blocked payloads.
- Failed import leaves no partial installation; successful install remains inactive until approved.
- Update rollback, identifier collision, removal, and user-data preservation.
- Licence and provenance notices remain available after installation.

## 9. Open decisions before implementation

The host and plugin repositories must agree on the final manifest schema, capability registry, payload kinds, archive limits, signing/trust model, plugin storage location, update policy, and supported iOS extension mechanism.

Until those decisions are implemented and tested, this document is a format contract proposal—not a claim that the importer already exists.

## 9. Project and package licence boundaries

Akatsubaki Plus's original project code is licensed under GPL-3.0-or-later. Each package must declare the licence of its own original code in the required manifest `license` field. Third-party components retain their individual licences and notices; a single package-level SPDX identifier is not a substitute for a complete dependency inventory.

Akatsubaki Emu is a separate GPL-2.0-only host. A Plus package being GPL-3.0-or-later does not by itself establish that the package can be combined with, linked into, or distributed as part of the host. Keep such packages quarantined until the exact code relationship, distribution form, permissions and complete licence closure have been reviewed. The package format must never be used to evade licence terms or platform code-signing restrictions.
