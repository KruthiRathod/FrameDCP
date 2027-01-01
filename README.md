# FrameDCP v0.1.0

A dependency-free, read-only **manifest integrity inspector** for a supported subset of local Digital Cinema Packages (DCPs). No creation, repair or decryption. It never edits, deletes or moves the package files.

## Quick start

Use Python 3.10–3.13 on Windows or Linux. Run from the extracted source folder:

```console
python -m framedcp "D:/Cinema/Example_DCP"
python -m framedcp "/media/delivery/Example_DCP"
```

The output is JSON to stdout. Save it outside the DCP folder if desired. Exit 0 means all implemented checks passed; exit 1 means an issue was detected. A FAIL may mean unsupported structure rather than actual corruption. CLI usage errors use argparse's exit 2.

Optional local installation: `python -m pip install .` (requires setuptools and pip); run `framedcp DIRECTORY`.

## Checks
- Exactly one root ASSETMAP or ASSETMAP.xml, supported SMPTE/Interop namespace, at least one asset flagged as a PackingList. Strict UUID URN IDs and duplicate ID/path refusal.
- Single-volume and single contiguous chunk per asset; offset zero; optional declared chunk length checked against actual byte count.
- Asset paths must be relative literal paths, with no traversal, drive/UNC/URI syntax, encoded path components, Windows reserved device names, or symbolic links/reparse points. Regular files only.
- Reports missing, extra, corrupt, or unsupported inventory/declaration results. Root VOLINDEX or VOLINDEX.xml is recognized as an auxiliary file, not parsed or validated.
- PKL byte size and base64 SHA-1 digests (including legacy default SHA-1 where algorithm omitted), or explicit recognized SHA-256 algorithm URIs. Digests are calculated directly on file contents. Conflicting declarations are reported.
- Supported CPL root namespaces, PKL/AssetMap references, UUID consistency, per-reel declared edit rate, entry point, intrinsic duration and effective duration. MainPicture and MainSound duration agreement is tested as exact rational seconds; common subtitle/caption track declarations are inspected, but actual cue timing is not.
- A documented PKL/CPL version or extension outside this subset is unsupported, not silently certified.
- Each XML file limited to 8 MiB UTF-8, XML element count/depth and package inventory bounded; DTD/entity declarations refused before parsing. No external entity fetching or network access.
- File stat checks detect ordinary changes during reading. Run against an immutable/offline copy; this is not a sandbox against concurrent adversarial filesystem mutations.

## Important limitations

PASS is **not** theatrical playback certification or DCI/SMPTE/Interop schema validation. No MXF/JPEG2000 decode, encryption/KDM verification, signature or certificate-chain validation, actual track duration measurement, essence/channel/audio checks, subtitle cue validation, media color/brightness compliance, or accessibility verification. Hash checks do not establish authenticity if the manifests themselves have been altered. Supplemental/multi-volume packages, unsupported CPL track types, encrypted tracks, and uncommon XML schemes are refused/reported. SHA-1 support exists for legacy declared digest compatibility, not a recommendation for new cryptographic signing.

All supplied media stays local. Synthetic fixtures intentionally use mock bytes rather than theatrical MXF files. No commercial DCP or hardware screening has been validated.

## Tests

`python -m unittest discover -s tests -v`

Contains mock package validation, explicit SHA-1/SHA-256, malformed XML, traversal, symlink, duplicate path, wrong digest/size, missing reference, incompatible duration/rate, encrypted metadata, and actual CLI exit-code tests. A symlink test may skip on systems that do not allow creating symlinks. Hosted Windows/Linux CI configuration is supplied; only local Linux tests are verified in this release candidate.
