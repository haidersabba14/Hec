# AL-AKRAF JETPACK ULTIMATE

This repository builds an **unsigned iOS IPA package** using GitHub Actions on a macOS runner.

## Build
1. Open the **Actions** tab.
2. Select **Build unsigned iOS IPA**.
3. Press **Run workflow** on the main branch.
4. Download the `ALAKRAF-JETPACK-UNSIGNED-IPA` artifact from the completed run.

## Important
- The IPA is intentionally **unsigned**. It is a package for testing/build workflows, not an installable iPad app by itself.
- iOS/iPadOS will not install or launch it without a valid signing/provisioning method or a compatible sideloading workflow.
- This repository currently wraps the included portrait WebDemo in a native WKWebView shell. It is **not** an Unreal Engine 5 build.
- No Apple certificates, private keys, or paid API keys are included.
