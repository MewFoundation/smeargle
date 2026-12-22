# Smeargle - Package Recipes

The **Smeargle** repo houses all of the package **mewos** supports. As mewOS is a source-based distro, we have all industructions for the **otter** package manager in the
`.build` files. `Otter` reads the `.build` files and follows the compile industructions.

## Layout

- `recipes/core/<name>/<name>.build` — package recipes for the core system
  (633 packages). Each recipe is a shell file defining `NAME`, `VERSION`,
  `RELEASE`, `DESCRIPTION`, `LICENSE`, `ARCH`, `SOURCE` and `CHECKSUM`
  (`sha256:...`), optional `BUILD_DEPENDS` / `DEPENDS` / `CONFIGURE_FLAGS`
  arrays, and `prepare()`, `build()`, `check()` and `package()` functions
  using `${SRC_DIR}`, `${PKG_DIR}` and `${BUILD_JOBS}`.
- `schemas/sbs-1.0.schema.json` — Smeargle Build Specification 1.0 schema
  for the recipe metadata fields.
