# Starling with native mods built in

Native mods (`.hmod` with a `[native]` section) play from the first start. There is no Compile button.
They are built into the app when you build it on GitHub, not on the phone, because Rust code can only
run once it has been compiled and a phone cannot do that.

## Put the changes in your repository

1. Open your Starling repository on GitHub and start a Codespace (Code > Codespaces > Create).
2. Drag `starling-custom-overlay.zip` into the Codespace's file list (left side).
3. In the Codespace terminal:

       unzip -o starling-custom-overlay.zip
       rm starling-custom-overlay.zip
       git add -A
       git commit -m "Native mods built in, no Compile"
       git push

   The workflow runs only from your repository's default branch (the one GitHub opens first), so push to that one.
   If your repository is a fork, open its Actions tab once and press the green button that enables workflows.

## Pick the mods and build

Either of these, or both:

- **From the catalog:** Actions > starling-custom > Run workflow, then type the mod ids in the
  first box, separated by spaces (for example `accelerateddecay cloudglass`).
- **Your own files:** upload `.hmod` files into the `bundled-mods` folder of the repository and commit them,
  then run the workflow with the box left empty.

The build takes a while the first time (an hour or more) and a good deal less after that.
When it ends, open the run and download the **starling-custom-arm64-v8a** artifact. It holds the APK (arm64 only).
Unzip it and install the APK. It installs as Starling Preview, beside any Starling you have.

## What to expect

- The mods are on in every start. Turning one off on the Mods page does nothing; take its file out of
  `bundled-mods` (or its id out of the box) and build again.
- A mod added on the phone later is not built in. The Mods page says so and tells you to add it to `bundled-mods`.
- Each build has its own signing key unless the repository has the secret `STARLING_DEBUG_KEYSTORE_BASE64`.
  Without it, uninstall the old Starling Preview before installing a new build. Starling's files in shared storage stay.
- The libraries are made for this exact build. A new commit means a new build with the mods in it again.
