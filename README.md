# Alwy TV updates

Signed over-the-air updates for the Alwy TV app. A TV runs a file here only if it carries a valid signature from the release key, so editing these files cannot change what a TV runs.

Publish a release with `node tools/build-update.cjs` in the app repository, then copy `build/update/*` here and push.
