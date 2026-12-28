# XAUMobile Modded (Subscription & Update Check Bypass)

This repository contains a modified/patched version of **XAUMobile**, removing subscription walls, license verification requirements, and startup update checks via Smali patching.

---

## 🛠️ Modifications & Patches Applied

1. **Subscription & License Bypass (`LicenseService` & `LicenseState`)**
   - Forced `LicenseService#I0I()` to always return `true`.
   - Patched all boolean flags and license tiers in `LicenseState` (`he2`) to report an active **Lifetime** subscription (`LicenseType.LIFETIME`).

2. **Startup Update Check Removal (`VersionCheckService`)**
   - Bypassed the startup network version check and force-update launch gate in `VersionCheckService` (`I0OOo1lo`), setting the launch state to `PASSED` immediately on startup without making network requests.

3. **Email Verification Fallback (`SharedPreferences` / `a52`)**
   - Injected a default fallback email (`user@xau.com`) into the SharedPreferences helper (`a52`) when `license_email` is requested, avoiding unverified email prompts.

4. **Operation Token Mocking (`OperationTokenService`)**
   - Stubbed out `requireToken` and `requireUnlockToken` to return valid mock token structures (`u63`), enabling local workflows without contacting backend servers for token validation.

---

## 📦 Building & Signing

This project is structured as a decompiled Apktool workspace. To rebuild and sign the APK:

1. **Build the APK using Apktool**:
   ```bash
   java -jar apktool.jar b decoded -o XAUMobile-Modded.apk
   ```

2. **Sign the APK**:
   ```bash
   java -jar uber-apk-signer.jar --apks XAUMobile-Modded.apk
   ```

3. **Install on Device**:
   ```bash
   adb install -r XAUMobile-Modded-aligned-debugSigned.apk
   ```
