# Harpa Pro download page

`/reports/download` gives site-reporting visitors one place to install Harpa
Pro. The page uses the existing reporting header, footer, colours, and type.
Use a two-column layout with the title beside the platform choices on desktop.
Stack the title and choices in reading order on smaller screens.

Show the official App Store and Google Play badges side by side, with the
signed Android APK link and version underneath. Link both badges to their
public store listings. Link the reporting navigation to the page, include it
in the sitemap, and update the availability FAQ.

On `/reports`, place the same store badges in the hero and final download
section. The store badges are the hero's download actions. The workflow
section follows in the page's reading order.

## Publishing the APK

Build the installable APK with the Android `production-apk` EAS profile.
It uses the production package `com.harpa.pro`, backend, and EAS Android
signing key. Play uses its own app-signing key and may inject an installer
check into exported APKs. Keep existing installs on their original channel
for updates. If a new release is still pending, the initial direct download
can use the source from a known store build. Display the version of the
downloadable APK even when the Play and App Store versions differ.

Verify the package, version name, version code, signing certificate, and
SHA-256 before upload. Confirm the APK opens after installation outside Play.
The 0.1.65 universal APK from Play hit its installer check when sideloaded.
[Google Play installer check](https://support.google.com/googleplay/android-developer/answer/10183279?hl=en)

Publish the APK as `Harpa-Pro-<version>.apk` in a public
`android-apk-v<version>` GitHub release pointing at its source commit. Record
the SHA-256 in the release notes. Verify the asset URL downloads the APK
without an account before deploying the link. Keep previous release assets
available and update the site's APK version when a replacement is ready.
