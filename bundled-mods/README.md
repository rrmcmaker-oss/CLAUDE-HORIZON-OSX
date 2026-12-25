# bundled-mods

Put native mods (`.hmod` files) here. The `starling-custom` workflow builds each one into the app, so it plays from the first start, with no Compile.

- Only native mods work (a `.hmod` with a `[native]` section). Plain content mods stay as before: open them in the app.
- Add or remove a file, commit, and run the workflow again to get a new APK.
- A mod whose manifest has `[native.<table>]` sections (mixins and the like) is left out; the workflow log says so.
- A mod that does not compile with this Starling (its code was made for another version of the mod API) is left out of the build; the workflow log names it and shows its first errors.
