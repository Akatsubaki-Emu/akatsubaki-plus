# Buto-deck

A plugin project for Akatsubaki Emu that enables DroidDeck and iDeck capabilities.

## Plugin package format

The Akatsubaki plugin bridge must accept **.akatsubakiPI** installation packages. An .akatsubakiPI file is a standard ZIP archive whose filename extension has been changed from .zip to .akatsubakiPI; the archive bytes and ZIP structure remain unchanged.

The importer must validate the ZIP signature and central directory, enforce archive size and expansion limits, reject unsafe paths and malformed archives, validate the root manifest, check host/bridge compatibility and requested capabilities, preserve licence notices, and stage installation atomically. The extension alone is never proof that a file is a valid package.

See [AKATSUBAKIPI format specification](docs/AKATSUBAKIPI-FORMAT.md) for the proposed version 1 archive layout, manifest, validation pipeline, iOS execution constraints, lifecycle rules, error codes, and conformance tests.

## Implementation status

The package format is specified as a proposal. The importer, manifest validator, capability registry, package signing/trust model, installation UI, and runtime plugin activation are not yet implemented. Do not advertise package installation as working until those components and the conformance tests are implemented.
