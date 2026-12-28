# LMEGA FF - Sensi Pro (iOS)

Native iPhone wrapper for the LMEGA FF - Sensi Pro web app.
It opens the app full screen with its own icon.

## Build the IPA

Push to `main` or run the **Build IPA** workflow from the Actions tab.
GitHub Actions builds an unsigned `LMEGA-FF.ipa` on a Mac runner and
publishes it in Releases.

The IPA is unsigned on purpose: sign it with ESign (or another signer)
before installing it on your iPhone.
