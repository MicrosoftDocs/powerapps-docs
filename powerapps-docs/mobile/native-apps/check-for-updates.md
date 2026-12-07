---
title: Check for updates in an existing native mobile app (preview)
description: Use the Power Platform mobile-app plugin to check for compatible updates, test a native upgrade in a copy of your project, and choose which changes to apply.
author: shwetamurkute
ms.author: ruchidixit
ms.reviewer: smurkute
ms.service: powerapps
ms.subservice: mobile
ms.topic: how-to
ms.date: 12/07/2026
ai-usage: ai-generated
search.audienceType:
  - developer
  - maker
---

# Check for updates in an existing native mobile app (preview)

[!INCLUDE [cc-beta-prerelease-disclaimer](../../includes/cc-beta-prerelease-disclaimer.md)]

Use `/check-updates` to find out whether a compatible template or dependency update is available for a Power Apps native mobile app. You can try a native upgrade in a copy of your project before you decide whether to change the original. Checking for updates doesn't publish your app or update an app already installed on a device.

## Check your project

1. Open your existing project folder in a [supported coding agent](overview.md#workstation). Use the folder that contains `package.json` and the installed dependencies (`node_modules`), not an empty folder or a fresh copy of the starter template.
2. With the [mobile-app plugin installed](quickstart-native-apps.md#step-2-install-the-mobile-app-plugin), enter the following command in the agent's chat, not in a terminal:

   ```text
   /check-updates
   ```

3. If the agent asks you to update the plugin, follow the instructions for your coding agent, restart it or reload its window, and run `/check-updates` again. Updating the plugin doesn't update your project.

## Review a native upgrade

The Power Apps native host, app template, Expo, React Native, and native modules must work together. The agent checks the published versions that work with your project instead of updating each package to its latest version independently. It can identify a template update even if you've already updated the host, or offer to repair the host without changing the template version.

1. Review the current and proposed versions and which files and dependencies need to change. To try the proposal, choose **Test the upgrade in a copy of my app**. You can also skip it. Approving the test doesn't authorize edits to the original project.
2. Review the changes in the test copy, including any fixes needed in your own code. Check the results for Expo compatibility, Expo Doctor, TypeScript, and platform bundling. For example, if a library changes an API that one of your screens uses, review the screen change as well as the package version.
3. If the checks pass and you want those changes, choose **Apply the tested upgrade to my app**. The agent checks that your project still matches the preview, backs up the files it needs to change, applies the reviewed changes, and validates the result. If you skip this step, the native upgrade isn't applied to your project.

If the upgrade fails after you approve it, the agent tries to restore the files it changed from its backup. If it can't safely finish or restore the update, keep the backup and see [Troubleshoot project updates](troubleshoot-native-apps.md#project-updates). Don't run the new-project starter over your existing app.

## Review JavaScript-only updates

The agent offers eligible JavaScript-only dependencies one at a time. Review the package name and proposed version, then choose whether to update or skip it. The agent validates each approved update before offering the next one. Skipping a native upgrade doesn't turn its packages into individual JavaScript updates.

Review the final summary for changed and skipped packages, checks that ran, and any security advisories reported for direct dependencies.

## Test the updated app

[Run the app on a device](quickstart-native-apps.md#step-8-run-the-app-on-a-device) and try the workflows that matter to your users. For example, if the app supports offline work, test it without a network connection. Passing the local checks doesn't verify device behavior.

If the app won't start or a workflow fails after the update, [diagnose the symptom with the debugger](troubleshoot-native-apps.md#debug-a-native-mobile-app) before trying another update.

If the update changes the native runtime, use a compatible version of Power Apps Mobile Preview to test it. [Deployment and creating a new installable package](quickstart-native-apps.md#step-10-deploy-your-app) are separate steps.

## Move a legacy app to a new template folder

Some older projects don't record their native runtime versions. If `/check-updates` can't identify a supported upgrade path for that reason, don't guess the missing versions. Instead, you can port the app into a **separate folder**. This is a one-time move, not an in-place upgrade or a fix for a failed dependency install.

Create the new folder and install its locked dependencies as described in the [mobile-app plugin README](https://github.com/microsoft/power-platform-skills/blob/main/plugins/mobile-apps/README.md#setup). Use the published npm template, not the older template kept in the Skills GitHub repository for compatibility testing.

Paste the following prompt into your coding agent. Replace only `<CURRENT_APP_PATH>`. For example, if the original folder is `field-inspector`, the agent creates `field-inspector-upgraded` beside it. Nothing in this workflow requires publishing the app.

```text
Port my existing Power Apps native mobile app at <CURRENT_APP_PATH> into a
fresh template. Treat the original project and its device data as read-only.

1. Create the destination. Resolve the original app's absolute path and check
   that it exists. In the same parent folder, use the original folder name
   with "-upgraded" appended. Don't ask me for another path. If anything
   already exists at the destination, stop without overwriting it.
   From the parent folder, substitute the same derived absolute path for both
   DESTINATION arguments. Stop if either command fails:
   npx @microsoft/power-apps-native-template@latest "DESTINATION" && npm ci --prefix "DESTINATION"
   Don't use --force. Keep the template's hidden files. If it contains
   gitignore instead of .gitignore, rename it without replacing an existing
   .gitignore. Run every subsequent project command in the destination.

2. Inventory and preserve the original app. Include hidden, ignored, and
   untracked app-owned files. Preserve relative paths for .power/, app/, src/,
   power.config.json, assets, offline profiles, generated services and models,
   hooks, components, tests, scripts, docs, translations, and instructions.
   Account for other app-owned files too. Copy project-local environment files
   privately and make sure secrets stay ignored. Don't display, upload, or
   commit secrets, follow links outside the project, or link files in the new
   folder back to the original.
   Exclude .git/, node_modules/, caches, logs, generated build output, and the
   old dependency lockfile. Preserve handwritten Android or iOS changes for
   compatibility review; don't replace the new project's native directories.

3. Merge rather than overwrite. Keep the new template's entry points, required
   scripts, managed dependency versions, and native runtime setup. Merge
   compatible app dependencies and scripts. In app/_layout.tsx, preserve the
   template's providers and the app's navigation, theme, sign-in, and offline
   behavior. Merge app-specific Expo, Metro, Babel, TypeScript, Tamagui, and
   authentication settings. Preserve the app and environment identity,
   connections, branding, permissions, telemetry choices, and offline settings.
   Leave the new template's protected version fields as generated. Don't copy
   missing values over them or infer versions for the original app.

4. Validate the new project. If the merge changed dependencies, reconcile the
   new folder's lockfile with those changes and run npm ci there again.
   Generate connector schemas locally, run type checks and relevant existing
   tests, and build bundles for the target platforms. Start the new project
   and exercise the workflows available without changing cloud or device data.
   Proceed with this local work and necessary app-owned fixes without
   intermediate confirmations. Don't patch node_modules, force an install,
   suppress errors, weaken checks, remove features, or disable offline.
   If a safe fix isn't available, stop the affected work and explain why.
   Don't deploy, provision resources, or change the app's identity.

Use the original inventory to confirm the source files are unchanged, including
ignored and untracked files. Report the destination, changes, and checks that
passed, failed, or weren't run.
Account for every app-owned file as copied, merged, or blocked with a reason;
list excluded generated files separately. Report unresolved native changes and
device workflows still to test, including offline startup and synchronization.
A running server or a successful bundle isn't proof of device compatibility.
```
