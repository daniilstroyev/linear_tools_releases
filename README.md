# Linear Tools

Windows releases for **Linear Tools for Houdini** and **Linear Asset Library**. Each product has its own version and update schedule. You can install either product on its own.

[Browse releases and release notes](https://github.com/daniilstroyev/linear_tools_releases/releases)

| Product | Download under **Assets** | Requirements |
| --- | --- | --- |
| Linear Tools for Houdini | `houdini-v<version>.zip` | Windows x64, Houdini 22.0 with Python 3.13 |
| Linear Asset Library | `library-v<version>.exe` | Windows x64 |

Choose the most recent release for your product. GitHub's **Source code** archives contain this documentation only. If no matching release is listed, a build is not yet available.

## Linear Tools for Houdini

1. In the Houdini Python Shell, enter `hou.getenv("HOUDINI_USER_PREF_DIR")` to locate your preferences folder.
2. Save your scene, close Houdini and open that folder.
3. Create a `packages` folder there if needed. If you already use Linear Tools, back up your settings and move the old package descriptor outside the packages folder to avoid loading two copies.
4. Extract the ZIP directly into `packages`. Check that `linear_tools.json` and the `linear_versions` folder sit side by side.
5. Start Houdini and look for the **Linear** menu.

**Update** — Save your scene, close other Houdini sessions, then choose **Linear → Check for Updates…**. Choose **Update and Restart** when prompted. If the new session fails to confirm startup, the updater restores the previous descriptor. The updater keeps the previous version and copies your JSON preferences. Keep local environment overrides in a separate Houdini package.

**Roll back** — Close Houdini. Copy `linear_versions/v<previous-version>/previous-package.json.bak` to `packages/linear_tools.json`, replacing the active descriptor. Reopen Houdini.

## Linear Asset Library

1. Save the EXE in a writable folder where you want to keep the application.
2. Launch it and select **Choose Library Folder…** to connect your assets.

**Update** — Click **Update** when it appears, or open **Settings → Updates → Check for Updates**. Confirm the restart. The new EXE is installed alongside the current one. Your `library.json` stays in place. After the new window opens, your original shortcut will start the updated version. Keep the original EXE in place.

**Roll back** — Close the application, hold **Shift** and launch the previous EXE directly. Keep Shift held until the window opens. This clears the saved update selection for this folder.

## Update checks

Both products check this repository at startup and on request. Installation requires your confirmation. Beta builds can receive newer betas and stable releases. Stable builds skip betas. The updater verifies the file size and SHA-256 digest supplied by GitHub before installation.

If a download fails, keep using your current build. Check your connection and write access to the installation folder, then try again.
