# Ridulian (`ridulian-pdf`) v1.1.0 — Release Notes

**Ridulian (`ridulian-pdf`) v1.1.0** renames `vellum-pdf` to `ridulian-pdf` (**Ridulian**) with no breaking API changes and full backward compatibility via the `./dom-pdf.mjs` package export path.

## Changes in `1.1.0`

- Renamed package from `vellum-pdf` to `ridulian-pdf` (**Ridulian**). No breaking API changes.
- Renamed source entrypoints to `ridulian.mjs` and `ridulian.d.mts` (retaining `./dom-pdf.mjs` export alias).
- Added [MIGRATION.md](../../MIGRATION.md).
- Split the source into `src/` modules with a zero-dependency bundler.
- Added opt-in running headers and footers with `{page}` / `{pages}` tokens.
- Replaced banner artwork with `assets/ridulian-banner.svg`.

## Release Artifacts

- **npm package tarball**: `ridulian-pdf-1.1.0.tgz`
- **Complete source archive**: `ridulian-pdf-1.1.0-source.zip`
