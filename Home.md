# Block macOS Tahoe (watchdog package) — v1.0.1

Blocks only **Install macOS Tahoe** by:
- Killing `InstallAssistant` **when** launched from Tahoe bundle paths
- Removing `Install macOS Tahoe.app` bundle(s)
- Displaying a **Jamf Helper** notice (fallback to AppleScript)
- Leaving **Sequoia** and enterprise app updates untouched

## How it works
- Verifies the installer’s `CFBundleIdentifier` is `com.apple.InstallAssistant.macOSTahoe`
- Checks `/Applications` and `/Volumes/*` for installers
- Watchdog runs every **60s** via `LaunchDaemon`

## Toggle / Off switch
- **Disable enforcement (keep files):**
  ```bash
  sudo touch /Library/Preferences/com.company.block-tahoe.disabled
  sudo launchctl unload /Library/LaunchDaemons/com.company.block-tahoe.plist
````

*   **Enable enforcement:**
    ```bash
    sudo rm -f /Library/Preferences/com.company.block-tahoe.disabled
    sudo launchctl load /Library/LaunchDaemons/com.company.block-tahoe.plist
    ```

## Uninstall

```bash
sudo launchctl unload /Library/LaunchDaemons/com.company.block-tahoe.plist 2>/dev/null || true
sudo rm -f /Library/LaunchDaemons/com.company.block-tahoe.plist
sudo rm -f /Library/Scripts/com.company.block-tahoe.sh
sudo rm -f /Library/Preferences/com.company.block-tahoe.disabled
```

## Build locally (macOS with Xcode CLT)

```bash
xattr -dr com.apple.quarantine .
./build.sh
# Output: block-tahoe-1.0.1.pkg
```

## Sign (optional)

```bash
productsign --sign "Developer ID Installer: Your Org" block-tahoe-1.0.1.pkg block-tahoe-1.0.1-signed.pkg
pkgutil --check-signature block-tahoe-1.0.1-signed.pkg
```

## Deploy via Jamf Pro

1.  Upload the `.pkg` in **Settings → Computer Management → Packages**
2.  Create a **Policy** with the package and set **Trigger** (e.g., `recurring check-in`)
3.  Scope to target Macs

## Paths of interest

*   Watchdog script: `/Library/Scripts/com.company.block-tahoe.sh`
*   LaunchDaemon: `/Library/LaunchDaemons/com.company.block-tahoe.plist`
*   Jamf Helper: `/Library/Application Support/JAMF/bin/jamfHelper.app/Contents/MacOS/jamfHelper`
*   Log: `/var/log/block-tahoe.log`

````

---

## 6) Continuous Integration (GitHub Actions)

Add **`.github/workflows/build.yml`** to automatically build the `.pkg` on macOS runners and upload it as a workflow artifact:

```yaml
name: Build pkg

on:
  push:
    tags:
      - 'v*'        # build on version tags (e.g., v1.0.1)
  workflow_dispatch:

jobs:
  build-pkg:
    runs-on: macos-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Read version
        id: readver
        run: echo "VERSION=$(cat VERSION)" >> $GITHUB_ENV

      - name: Ensure execute bits
        run: |
          chmod 700 Payload/Library/Scripts/com.company.block-tahoe.sh
          chmod 644 Payload/Library/LaunchDaemons/com.company.block-tahoe.plist
          chmod 755 Scripts/postinstall
          chmod 755 build.sh

      - name: Build package
        run: ./build.sh

      - name: Upload pkg artifact
        uses: actions/upload-artifact@v4
        with:
          name: block-tahoe-${{ env.VERSION }}.pkg
          path: block-tahoe-${{ env.VERSION }}.pkg
````

> You can extend this to **sign** and **notarize** using secrets:
>
> *   Certificate in Keychain (import via runner or use a signing service)
> *   `APPLE_ID`, `APP_SPECIFIC_PASSWORD`, `TEAM_ID` for `notarytool`

***

## 7) Versioning & Releases

*   Keep a text file `VERSION` with `1.0.1`.
*   When you change the script or plist:
    1.  Update `VERSION`
    2.  Commit changes
    3.  Tag and push:
        ```bash
        ver=$(cat VERSION)
        git add .
        git commit -m "Release v$ver"
        git tag "v$ver"
        git push origin main --tags
        ```
*   **GitHub Releases** can auto-attach the artifact built by CI if you add a release step or manually upload.

***

## 8) Optional: org identifiers & intervals

If you want to personalize:

*   Change **identifier** in `build.sh`:
    ```bash
    PKG_ID="com.<yourorg>.block-tahoe"
    VERSION="$(cat VERSION)"
    ```
*   Adjust the **interval** in the LaunchDaemon plist:
    ```xml
    <key>StartInterval</key>
    <integer>60</integer>
    ```
*   Update README paths/messages as needed.

***

## 9) Quick sanity check

Before pushing:

```bash
# Local build from repo root
xattr -dr com.apple.quarantine .
./build.sh

# Verify outputs are ignored by git
git status
```

***

Tell me your preferred repo name, org identifier, and interval, and I’ll prep the files accordingly so you can just `git push`.