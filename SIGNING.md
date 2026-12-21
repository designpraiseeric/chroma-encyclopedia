# Android signing

Colored Lens's APK is signed with a private release key (RSA 4096, valid to 2056), alias `coloredlens`.

- `android-keystore/coloredlens-release.jks.enc` is the keystore, encrypted (AES-256, PBKDF2 600,000 rounds).
- The repository secret `ANDROID_RELEASE_PASSWORD` decrypts it and is also the keystore and key password. Without it the APK workflow stops and nothing is released.
- The workflow checks every APK's certificate against the expected SHA-256 fingerprint before releasing.
- Keep a copy of the keystore and password somewhere safe. If either is lost, no future update can install over the app.
