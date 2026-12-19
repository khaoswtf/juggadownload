# Release checklist

The desktop updater checks the latest **published stable GitHub Release** at application startup.

## First release

1. Build the updater-enabled Windows installer from the release build kit.
2. Test the installer on Windows 10/11, including upgrade over the current installation and uninstall.
3. In this repository, create a GitHub Release with tag `v1.0.0`.
4. Attach the compiled installer named exactly `juggadownload-setup-1.0.0.exe`.
5. Publish the release. The app's first-run version is 1.0.0, so it will correctly report no update when 1.0.0 is the latest release.

## Later releases

1. Increase `APP_VERSION` in the app and `MyAppVersion` / installer output filename in the Inno Setup script to the same version.
2. Build and test the installer.
3. Create and publish a stable release tag such as `v1.0.1`.
4. Attach the matching asset `juggadownload-setup-1.0.1.exe`.
5. Include concise release notes. The app displays them before downloading.

## Updater behaviour

- Checks in a background thread shortly after every launch.
- Does not block app startup if GitHub or the internet is unavailable.
- Offers **Update now** or **Later**; it never silently installs.
- Downloads the exact versioned installer asset and verifies its size and SHA-256 digest if GitHub provides one.
- Requires a confirmation before closing the app and launching the installer.

## Distribution policy

Keep application source code out of this public repository. Publish only compiled Windows installers and their release notes. Use only installer assets created and tested by the project maintainer.
