# BLUESTACKS-GEGAFF Panel

SwiftUI starter project for an iPhone settings panel.

## Build with GitHub Actions
1. Upload the contents of this folder to the root of your GitHub repository.
2. Commit to the `main` branch, or open **Actions → Build iOS IPA → Run workflow**.
3. Download the `BLUESTACKS-GEGAFF-unsigned-IPA` artifact from the completed workflow.

## iOS limitations
This app stores sensitivity values locally and can attempt to open Free Fire using its URL scheme.
It can display a system-wide floating panel over Free Fire or directly change the game's internal settings.
Ordinary third-party iOS apps do have those capabilities.

The workflow creates an unsigned IPA. Sign it with a valid signing certificate and provisioning profile
before installing it. Building an IPA does not guarantee that ESign can install it.
