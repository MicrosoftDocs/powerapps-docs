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
