# Submitting ClimaPilot to F-Droid

F-Droid does not accept uploads. It **builds the app from this git repo** (from a
tag), signs it with **F-Droid's own key**, and publishes it. You get in by adding
a metadata file to F-Droid's data repository via a **merge request on GitLab**.

## Prerequisites (already done)

- [x] Source is public and FOSS-licensed (MIT — see `LICENSE`).
- [x] No proprietary dependencies (Google Play Services / Wear removed).
- [x] No in-app updater / no `REQUEST_INSTALL_PACKAGES` (updates come via F-Droid).
- [x] Clean Gradle build from source (`./gradlew :app:assembleRelease`).
- [x] Tagged release `v0.6` (versionCode 11) on the repo.
- [x] Store listing + screenshots under `fastlane/metadata/android/`.
- [x] Build recipe ready: `fdroid/com.climapilot.free.yml`.

## Steps (you, on GitLab — account: pit711-group)

1. **Fork** the F-Droid data repo: https://gitlab.com/fdroid/fdroiddata
2. In your fork, create the file
   `metadata/com.climapilot.free.yml`
   with the contents of `fdroid/com.climapilot.free.yml` from this repo
   (drop the leading comment block — keep from `Categories:` onward).
3. Commit on a new branch and open a **Merge Request** against `fdroiddata` `master`.
   Title it e.g. `New app: ClimaPilot (com.climapilot.free)`.
4. F-Droid's CI runs `fdroid lint` and a **test build**. A maintainer reviews it.
   Answer any feedback on the MR; once merged, the next index pulls in the app.

Alternative (simpler, slower): open a **Request For Packaging** issue at
https://gitlab.com/fdroid/rfp/-/issues and let a maintainer write the metadata.

## Optional: test the build locally before submitting

Requires the `fdroidserver` tooling (`pip install fdroidserver`, plus the Android SDK):

```
git clone https://gitlab.com/fdroid/fdroiddata
cd fdroiddata
cp /path/to/fdroid/com.climapilot.free.yml metadata/
fdroid lint com.climapilot.free
fdroid build -v -l com.climapilot.free
```

## Things to expect / mention in the MR

- **Bleeding-edge toolchain.** The build uses Android Gradle Plugin 9.2.1 and
  `compileSdk 36`. If F-Droid's build server doesn't have these yet, the reviewer
  may ask to pin to a version they support — easy to adjust in
  `gradle/libs.versions.toml` / `app/build.gradle.kts`.
- **Anti-feature: NonFreeNet (likely).** Core control is 100% local, but the
  one-time token is fetched from Midea's NetHome Plus cloud on the first connect.
  F-Droid may tag the listing with the *NonFreeNet* anti-feature. This is a label,
  not a rejection. (No tracking, no ads, no analytics.)
- **Signature differs from the GitHub build.** F-Droid signs with its own key, so
  the F-Droid build cannot update over a sideloaded `pit711/climapilot` APK and
  vice-versa — they are separate installs. This is normal and expected.
