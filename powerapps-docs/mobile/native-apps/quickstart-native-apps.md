---
title: "Quickstart: Your first Power Apps native app"
description: Build a native mobile app with the Power Platform mobile-app plugin, from empty folder to a device-ready app. Follow the step-by-step guide and deploy today.
author: shwetamurkute
ms.author: ruchidixit
ms.reviewer: smurkute
ms.service: powerapps
ms.subservice: mobile
ms.date: 12/07/2026
ms.topic: how-to
ai-usage: ai-assisted
search.audienceType:
  - developer
  - maker
---

# Quickstart: Build a native mobile app with the Power Platform mobile-app plugin (preview)

[!INCLUDE [cc-beta-prerelease-disclaimer](../../includes/cc-beta-prerelease-disclaimer.md)]

Create a native app, try it on your phone, and publish it when you're ready. For template setup and version options, see the [mobile-app plugin README](https://github.com/microsoft/power-platform-skills/blob/main/plugins/mobile-apps/README.md#setup).

## Step 1: Create the project from the template

From the parent folder where you want to create your app, run this command in Bash, Command Prompt, or PowerShell 7 or later. Replace `field-inspector` in both places with your new folder name.

```sh
npx @microsoft/power-apps-native-template@latest ./field-inspector && npm ci --prefix ./field-inspector
```

The first command creates the app from the latest published npm template. The second installs the dependencies from that template's lockfile in the new folder. To use a specific release, replace `latest` with its exact published template package version. Don't scaffold from the template directory in the Skills GitHub repository: that copy is kept for compatibility testing. To [update an existing project](check-for-updates.md), don't run the starter over it.

## Step 2: Install the mobile-app plugin

Install the coding-agent plugin from the [Power Platform Skills marketplace on GitHub](https://github.com/microsoft/power-platform-skills). You can [review your telemetry settings](faq.yml#how-do-i-control-plugin-telemetry-and-monitor-my-own-app-) before creating the app.

 **GitHub Copilot CLI**:

 ```bash
 copilot plugin marketplace add microsoft/power-platform-skills
 copilot plugin install mobile-app@power-platform-skills
 ```

 **Claude Code**:

 ```bash
 claude plugin marketplace add microsoft/power-platform-skills
 claude plugin install mobile-app@power-platform-skills --scope user
 ```

 **Visual Studio Code with Copilot Chat**:

 1. Open the **Extensions** view.
 1. Search for `@agentPlugins mobile-app`.
 1. Install the extension.
 1. Reload Visual Studio Code if prompted, then open Copilot Chat in Agent mode.

## Step 3: Generate the app

Open the new app folder in your coding agent. For example, open `field-inspector` in Visual Studio Code and enter the following in Copilot Chat:

```text
/create-mobile-app "Build a field app for technicians to view and update work orders."
```

Choose how to start:

- **Screens first** (recommended): Try the screens with sample data. After you approve them, the agent connects the real data.
- **Data model first**: Review the data sources and structure first, then build screens against them. Apps that use only connectors, such as SharePoint or SQL, always use this order.

For apps that support either order, add `--screens-first` or `--data-model-first` to skip this choice.

## Step 4: Sign in and select an environment

When prompted, sign in and confirm the Power Platform environment. Use a development environment for your first app.

> [!NOTE]
> Power Apps CLI and Azure CLI use separate authentication caches. Signing in to one doesn't change the other.

## Step 5: Review and approve the planning gates

Review the proposed screens, tables and relationships, connectors, and device features as the agent presents them. Ask for changes or approve the plan. The agent saves the approved plan in `native-app-plan.md` for later edits.

## Step 6: Configure app registration

Your app needs a Microsoft Entra app registration for sign-in, even if you only use Power Apps Mobile Preview. Choose one option:

- **Create a registration (recommended)**. The plugin opens the app registration page in Power Apps: `make.powerapps.com/environments/<env-id>/wraps#create-app-registration`. The address contains `wraps`, but the registration isn't tied to Wrap. Copy the **Application (client) ID** and paste it into the plugin prompt.

- **Reuse a registration you use with Wrap**. If you already wrap other apps (canvas or native), you can use the same registration here. A new registration also works with Wrap.

- **Configure it later**. Run the following command from the project folder before you first sign in on a device:

   ```text
   /set-app-registration-native
   ```

## Step 7: Wait for scaffolding to complete

The agent initializes the app with the Power Apps CLI installed in your project (`pa`, or `power-apps` in older projects). You don't need to initialize it again. The agent builds the approved screens and data connections, runs its checks, and starts or reuses the development server (Metro).

## Step 8: Run the app on a device

1. Connect your computer and device to the same network. If Metro is already running, use its current QR code. Otherwise, start it once from the app folder:

    ```bash
    npm run dev
    ```

2. Open **Power Apps Mobile Preview** on your device and scan the QR code.
3. Sign in with an account that has access to the selected environment.

The app loads on the device and supports hot reload. Changes made to files in the `app/` directory appear without a full rebuild. Keep the development server running while you test.

If the QR code doesn't appear or scanning it doesn't open the app, [diagnose startup and QR code problems](troubleshoot-native-apps.md#diagnose-startup-and-qr-code-problems). You don't need a running app to start that check.

### Connect through a dev tunnel

If the app doesn't load after you scan the QR code, network restrictions might be blocking the connection between your device and computer. Use a private dev tunnel to connect over HTTPS instead of the local network:

1. Stop the development server by pressing **Ctrl+C**.
2. Sign in to Azure CLI and start the development server with tunneling enabled.

   ```bash
   az login
   npm run dev -- --tunnel
   ```

3. After the tunnel connects, scan the new QR code in **Power Apps Mobile Preview**. Don't reuse the previous QR code.

To use a specific Microsoft Entra tenant, run:

```bash
az login --tenant <tenant-id>
npm run dev -- --tunnel --tunnel-tenant <tenant-id>
```

Replace `<tenant-id>` with your organization's tenant ID.

> [!NOTE]
> Tunnel mode requires outbound HTTPS connections on port 443 with TLS 1.2 or later, to `login.microsoftonline.com`, `global.rel.tunnels.api.visualstudio.com`, `*.rel.tunnels.api.visualstudio.com`, and `*.devtunnels.ms`. If your network blocks these endpoints, contact your network administrator.

The tunnel is authenticated and deleted when the development server exits. Don't share the QR code publicly.

## Step 9: Update the app

Choose the task you want to do next:

- [Change a screen, add a feature, or connect real data](edit-native-app.md).
- [Set up and test offline access](offline-dataverse.md).
- [Check for template and dependency updates](check-for-updates.md).
- [Diagnose a problem without changing the app](troubleshoot-native-apps.md#debug-a-native-mobile-app) with `/debug-app --no-fix`.

## Step 10: Deploy your app

From the project folder, run the following command in your AI coding host:

```text
/deploy
```

Review and confirm the target environment from `power.config.json`. The Microsoft Entra **Application (client) ID** from step 6 is for sign-in. The **Power Apps app ID** identifies the published app in that environment. Don't use one in place of the other.

1. Let `/deploy` verify the target base version, native runtime version, and fingerprint for each platform. If Wrap doesn't show these values, stop and ask your Wrap administrator. For Power Apps support, include the platform, template and host versions, failed step, and Support ID if available. Don't guess the values.
2. Let `/deploy` build and stage the web and native outputs, then confirm the push to the intended environment. On a first push, Power Apps assigns the app ID and records it as `appId` in `power.config.json`. If no ID was recorded, resolve the push error before continuing.
3. If the project had no app ID when the first build started, let `/deploy` **rebuild, restage, and push again**. The native bundles must contain the newly assigned ID. If the project already had its Power Apps app ID before building, this extra first-deployment cycle isn't needed.

Publishing to Power Platform doesn't create or distribute an installable iOS or Android package. To create an installable package for iOS or Android, use Power Apps Wrap:

1. Open **Wrap** in the same environment in [Power Apps](https://make.powerapps.com), or use `/open-wrap-url --app-id <app-id> --env-id <environment-id>` in chat. The command only opens the page.
2. Create or open a Wrap project for the published app.
3. Configure the target platforms, bundle ID, app registration, branding, and signing settings. Use the app registration configured in step 6.
4. Build and sign the package, and then [test it with a limited group](faq.yml) on physical devices before distribution.
5. Distribute the signed package through your organization's approved channel.

Learn more in [Customize and build your mobile app using the wrap wizard](../../maker/common/wrap/wrap-how-to.md).

## Step 11: Add push notifications by using Firebase Cloud Messaging

To receive push notifications in your native app, use React Native Firebase for Firebase Cloud Messaging (FCM) and `expo-notifications` for permissions and foreground notification display.

> [!IMPORTANT]
> The Power Apps Mobile Preview app doesn't currently support testing push notifications. You also can't build apps that use push notifications by using the Power Apps Wrap process in step 10. The template's `npm run build:android` and `npm run build:ios` commands use Wrap, so they aren't a supported build path for these apps.

1. For a self-built app using Expo SDK 55, install the following versions from the app directory. If your app uses another Expo SDK, check the compatible package versions for that SDK instead of copying these pins:

   ```bash
   npm install --save-exact @react-native-firebase/app@25.1.0 @react-native-firebase/messaging@25.1.0 expo-notifications@55.0.23 expo-build-properties@55.0.14
   ```

2. Add Firebase client configuration. Register your Android and iOS apps in the [Firebase console](https://console.firebase.google.com/). Download `firebase/google-services.json` and `firebase/GoogleService-Info.plist` into your app project. The registered app identifiers must match your app's configuration. For iOS, enable the Apple Push Notifications capability and configure APNs credentials in Firebase. See the [Firebase Android integration guide](https://firebase.google.com/docs/cloud-messaging/android/get-started) and [Firebase Apple integration guide](https://firebase.google.com/docs/cloud-messaging/ios/get-started).

3. Update `app.config.js`. Merge these settings into the existing `customizeExpoConfig` function. Preserve the template's `createPowerAppsExpoConfig` call, app identity, and other settings. Merge existing plugin entries instead of adding duplicates, and include only the Firebase client files for platforms you build.

   | Setting | Change |
   |---------|--------|
   | `plugins` | Add `'expo-notifications'`, `'@react-native-firebase/app'`, and `'@react-native-firebase/messaging'`. |
   | `expo-build-properties` plugin | Add `['expo-build-properties', { ios: { useFrameworks: 'static', forceStaticLinking: ['RNFBApp', 'RNFBMessaging'] } }]`. |
   | `android.googleServicesFile` | Set to `'./firebase/google-services.json'`. |
   | `ios.googleServicesFile` | Set to `'./firebase/GoogleService-Info.plist'`. |
   | `ios.entitlements['aps-environment']` | Set to `'development'` for development signing or `'production'` for distribution signing. |
   | `ios.infoPlist.UIBackgroundModes` | Add `'remote-notification'`, preserving other modes. |

4. Add client-side notification handling. Create a native-only helper such as `src/native/pushNotifications.ts` and wire it into your app. See [React Native Firebase messaging](https://rnfirebase.io/messaging/usage) and [Expo SDK 55 notifications](https://docs.expo.dev/versions/v55.0.0/sdk/notifications/) for the client-side integration.

   Subscribe opted-in users to an agreed public topic, or register their FCM tokens through an authenticated backend. Handle `onTokenRefresh`, account changes, and opt-out. Topic membership isn't authorization; don't include confidential data in notifications.

5. Rebuild and reinstall your app-specific native binary before testing. JavaScript-only deployment doesn't apply native dependency or configuration changes. Test permissions, foreground display, background delivery, and notification taps on physical devices. Expo Go doesn't include React Native Firebase; don't assume a shared developer player contains your Firebase configuration. The Preview app and Wrap limitations described earlier apply.

## See also

- [Wrap requirements and prerequisites](../../maker/common/wrap/prerequisites.md)  
- [Manual code sign for iOS](../../maker/common/wrap/code-sign-ios.md)  
- [Code sign for Android](../../maker/common/wrap/code-sign-android.md)  
- [Troubleshoot issues in the native mobile app](troubleshoot-native-apps.md)  
 