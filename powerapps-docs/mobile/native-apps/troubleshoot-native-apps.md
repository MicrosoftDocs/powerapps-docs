---
title: Troubleshoot issues in the native mobile app (preview)
description: Use the mobile-app plugin to diagnose startup, QR code, and runtime problems in a Power Apps native mobile app. Learn which issues the debugger can fix.
author: shwetamurkute
ms.author: ruchidixit
ms.reviewer: smurkute
ms.date: 12/07/2026
ms.topic: troubleshooting-problem-resolution
ai-usage: ai-assisted
---

# Troubleshoot issues in the native mobile app (preview)

[!INCLUDE [cc-beta-prerelease-disclaimer](../../includes/cc-beta-prerelease-disclaimer.md)]


If the [mobile-app plugin](quickstart-native-apps.md#step-2-install-the-mobile-app-plugin) is available in your coding agent, start with `/debug-app`. If the plugin itself won't load, see [Installation](#installation).

## Debug a native mobile app

Open the app folder that contains `package.json` and enter a command in your coding agent's chat, not in a terminal. Choose the command based on **where the problem occurs**:

| What you want to do | Enter in chat |
|---|---|
| Diagnose a failed install, a development server that won't start, or a QR code that won't open the app. No running app is required. | `/debug-app startup "npm run dev exits before the QR code appears"` |
| Trace a problem you can reproduce, even if there's no visible error. Name the screen, the action you took, and what happened. | `/debug-app "The Orders list is empty after I refresh it"` |
| Monitor a running native app for new errors and let the agent fix problems in your app code. | `/debug-app` |
| Inspect a startup or runtime problem without changing the app. | `/debug-app "The Save button does nothing" --no-fix` |

With `--no-fix`, the agent doesn't edit source or configuration, add diagnostic logging, install packages, or restart the server. It can still record local diagnostic state.

### Diagnose startup and QR code problems

Startup mode checks the app's Node.js requirements, installed dependencies against the lockfile, package entry points, and scripts that run before Metro (the development server). This can distinguish a missing package from an unsupported version, a registry access problem, or a script that failed before Metro produced a log.

If the installation is broken, the agent can offer to restore the **same locked versions**. It asks separately before starting or restarting Metro. It doesn't upgrade dependencies or replace the lockfile. If a version change is needed, use [Check for updates](check-for-updates.md).

If Metro starts but the app won't open, the agent matches the QR code to the current session and asks you to check reachability on the device. It also compares the app's native requirements with the client version when that information is available. If you're already using an [authenticated dev tunnel](quickstart-native-apps.md#connect-through-a-dev-tunnel), include `--tunnel` and, if needed, `--tunnel-tenant <tenant-guid>` with `startup`. The agent doesn't switch a local network session to a tunnel on its own.

Scan the current code again to verify the result. If the server recovered but you haven't confirmed the app opens, the result is `verification-pending`, not a verified fix. Startup mode returns without monitoring.

### Diagnose a problem in a running app

Open the app in a native development client on an iOS or Android device or simulator. The agent reads recent and new sanitized Metro output from `.powernative/metro-logs/`; it doesn't need a terminal ID. For a symptom such as a blank screen, it asks you to reproduce the problem. In fix mode, it can add temporary logging to your app code to trace the action from the screen through a hook or service, then remove that logging.

| Problem | What the agent can do |
|---|---|
| Bundling or runtime errors | Locate broken imports, syntax errors, React render failures, and JavaScript exceptions. It can fix app-owned screens, components, hooks, and services. If a missing package is JavaScript-only, it asks before installing a compatible version. |
| Empty or stale data, wrong navigation, or unresponsive controls | Trace a query, filter, field mapping, route, or event handler to see where the observed result first differs from the expected one. A quiet log alone doesn't mean the problem is fixed. |
| Dataverse, connector, or sign-in failures | Inspect app configuration and generated services. When needed, check Dataverse metadata or identity without changing it. For missing tables, connections, or app registrations, the agent points you to `/add-dataverse`, `/list-connections`, `/add-connector`, or `/set-app-registration-native`. It doesn't edit generated services, write to Dataverse, or change registrations. |
| Native features | Trace PDF viewing or report generation, pen or signature capture, and location tracking or uploads. For example, the agent distinguishes missing location permissions from a missing native module. It can fix app-side handling or recommend `/add-native` for setup, but it doesn't rebuild the native app, edit native build configuration, or patch installed packages. |

The agent fixes one issue at a time, type-checks the change, and checks fresh output after the app reloads. Repeat the original action on the device to verify a visible symptom. If the same error persists after two fix attempts, the agent stops trying that fix and reports the next step. For a confirmed defect in a Microsoft native package, use `/report-issue` with the sanitized reproduction details rather than editing the package or generated source.

### Control a debug session

- **Find or select a session.** `/debug-app status` lists project sessions, recorded fixes, and unresolved issues without starting monitoring. Use `--working-dir <path>` to select a project, `--port 8082` to select a Metro server, or `--platform ios` or `--platform android` to filter by platform. If multiple live sessions match, the monitor asks you to choose one.
- **Limit monitoring.** For example, `/debug-app --no-fix --cycles 5 --timeout 10m` watches for five consecutive clean intervals or up to ten minutes. You can choose 1 to 50 clean intervals and a timeout from 30 seconds to 1 hour. The defaults are three intervals and five minutes. Monitoring runs in the foreground; starting `npm run dev` alone doesn't start the debugger.
- **Stop or get help.** `/debug-app stop` ends monitoring without stopping Metro. `/debug-app help` lists the supported forms and options. `/debug-app version` shows the installed mobile-app plugin version, not the app's native runtime version.
- **Review or share findings.** The agent keeps sanitized fix and unresolved-issue summaries in `.powernative/debug-app/`. Share a minimal reproduction, the platform, and the relevant error, not raw logs, credentials, or customer records.

## Installation
| Problem | Resolution |
|----------|----------|
|The plugin doesn't appear or won't install| - Confirm that your coding agent supports agent plugins. <br> - In VS Code, search Extensions for `@agentPlugins mobile-app`, then install the mobile-app plugin. <br> - Restart or reload VS Code after installation. <br> - If the plugin is still unavailable, ask your administrator whether organizational policies block agent plugins.|
|VS Code reports that the plugin source wasn't found|- Close VS Code. <br> - Delete the cached plugin folder under `%USERPROFILE%\.vscode\agent-plugins\github.com\microsoft\power-platform-skills/tree/main/plugins/mobile-apps`. <br> - Reopen VS Code and search Extensions for `@agentPlugins mobile-app` to reinstall it, published by Microsoft.
|`node` or `npm` isn't found, or `/create-mobile-app` fails at prerequisite checks| - Install latest version of Node.js and npm. Learn more in [Prerequisites](overview.md#prerequisites) <br> - Restart your terminal and coding agent. <br> - Confirm the installation with `node --version` and `npm --version`.

## Connection
| Problem | Resolution |
|----------|----------|
|Offline data is missing| Check the following items in order: <br> - `IsAvailableOffline` and `ChangeTrackingEnabled` are set (run `/enable-tables-offline`). <br> - The profile is published. <br> - The user is assigned. <br> - The table is in scope. <br> - The column is included in `selectedColumns`. <br> - The relationship is traversed. <br> - The initial sync completed. <br> - Schema changes are reconciled after `/add-dataverse`.
|Invalid server URL when scanning|- Scan the dev server QR code from your terminal to load the bundle. <br> - Sign in. <br> - Navigate inside the loaded app to your scanner screen and scan the business code there. <br> - Make sure the phone and the authoring device are on the same network.
|Sign-in fails or uses the wrong account|- Retry the connection and choose the correct organizational account. <br> - If your host offers connection options, select browser sign-in or provide the account email as a login hint.

## App authoring
| Problem | Resolution |
|----------|----------|
|The agent doesn't recognize a command|Some hosts namespace plugin commands. Try `/mobile-app:create-mobile-app` instead of `/create-mobile-app`. Run `/help` to see the command list that your installed version actually exposes.|
|Controls, connectors, or data sources are missing|- Confirm that the plugin is connected to the intended app and environment. <br> - Add the required connectors and data sources, then ask your agent to list them again. <br> - Check whether organizational data policies restrict what's available.|
|Generation stopped partway through|Re-run the same command from the same folder. The agent reads `memory-bank.md` and resumes from where it stopped rather than starting over.|

## Project updates

If [`/check-updates`](check-for-updates.md) stops, use the reason in the agent's summary to decide what to do next:

- **No supported upgrade is available.** Keep the existing app. An npm package can be available before there's a matching template or a supported upgrade from your version. Don't force-install the newest Expo or React Native packages or change the project's recorded template version by hand.
- **A legacy app has no recorded native runtime version.** If the agent can't identify a supported migration, [move the app to a new template folder](check-for-updates.md#move-a-legacy-app-to-a-new-template-folder) without changing the original.
- **Your changes conflict with the proposed update.** Review the affected files and the proposed fix in the test copy. Run the checks again before approving the changes for your original app.
- **A previous update was interrupted.** Keep the backup and recovery files. Follow the recovery instructions for that project before starting another update.