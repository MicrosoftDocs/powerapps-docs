---
title: Mobile Support for Code Apps on Android and iOS
description: Learn about supported functionality, mobile differences, troubleshooting, and support for code apps in the Power Apps mobile app on Android and iOS.
#customer intent: As a developer, I want to understand mobile support, adapt browser-specific functionality, and troubleshoot my code app on Android and iOS.
ms.topic: concept-article
ms.service: powerapps
ms.subservice: code-apps
ms.author: agrawaln
ms.reviewer: jdaly
author: nikhil5642
ms.date: 12/08/2026
ai-usage: ai-assisted
---

# Mobile support for code apps

You can run published code apps in the [Power Apps mobile app](../../mobile/run-powerapps-on-mobile.md) on Android and iOS without a separate native build. Open an app from the app list or by using a deep link. The app runs in [Android System WebView](https://developer.android.com/develop/ui/views/layout/webapps/webview) on Android and in [WKWebView](https://developer.apple.com/documentation/webkit/wkwebview) on iOS.

This article applies only to the Power Apps mobile app, not to code apps opened in a mobile web browser. The [wrap feature](../../maker/common/wrap/overview.md) doesn't support code apps.

To detect when your app runs in the Power Apps mobile app, call the [`getContext` function](how-to/retrieve-context.md) and check `host.platform`. The value is `android` or `ios` in the Power Apps mobile app, and `web` in a web browser, including a mobile browser.

## Supported functionality for code apps on mobile

Use the same [Power Apps client library](https://www.npmjs.com/package/@microsoft/power-apps) APIs as in a browser. The Power Apps mobile app supports these capabilities:

| Capability | Supported functionality |
| --- | --- |
| Web UI | Reuse your HTML, CSS, JavaScript, and client-side framework. The device's WebView renders your app. |
| Dataverse | [Read, create, update, and delete rows](how-to/connect-to-dataverse.md), and work with file and image columns. |
| Connectors | Call supported tabular and action-based connectors through generated services. Existing [connector exclusions](how-to/connect-to-data.md#connectors-that-arent-yet-supported) still apply. |
| Power Automate | Call solution-aware instant flows that use the Power Apps trigger. See the [flow requirements](how-to/add-flows.md#prerequisites). |
| Context | Read app, environment, and user context through the [`getContext` function](how-to/retrieve-context.md). |

For exceptions and workarounds, see [Mobile differences and limitations](#mobile-differences-and-limitations). Test other web features in the Power Apps mobile app before you depend on them. Existing [Code Apps licensing, access requirements, and platform limitations](overview.md) still apply.

## Mobile differences and limitations

The Power Apps mobile app hosts your code app in a WebView, so some browser features work differently:

| Area | On mobile |
| --- | --- |
| Choosing files | On Android, the file picker might show only images. If a required file type isn't available, open the app in a desktop browser to upload it. |
| Reading files | Use [`Blob`](https://developer.mozilla.org/docs/Web/API/Blob) instead of `File` or `FileReader`. Read contents with the [`arrayBuffer` method](https://developer.mozilla.org/docs/Web/API/Blob/arrayBuffer), and check types with `instanceof Blob`. See [Work with files](#work-with-files). |
| Downloads | Downloading files isn't supported. To download a file, open the app in a mobile or desktop browser. See [Detect the Power Apps mobile app](#detect-the-power-apps-mobile-app) to hide unsupported features. |
| PDFs | On iOS, an `<iframe>` shows only the first page of a PDF. To show all pages on iOS 26 and later, use an [`<object>`](https://developer.mozilla.org/docs/Web/HTML/Reference/Elements/object) element with `type="application/pdf"`, and put the `<iframe>` inside it as a fallback. Earlier iOS versions show only the first page. See [Display PDFs](#display-pdfs). |
| Navigation | Use an in-memory router, such as [`MemoryRouter`](https://reactrouter.com/api/declarative-routers/MemoryRouter), and provide back navigation in your app instead of relying on device **Back** gestures. See [Navigate between screens](#navigate-between-screens). |
| Keyboard and screen edges | When the keyboard opens or closes, the mobile app can change the styles and scroll position of [`<body>`](https://developer.mozilla.org/docs/Web/HTML/Reference/Elements/body). Put your layout and scrolling on the element that your app renders into, such as `<div id="root">`, instead. Add safe-area padding only where the mobile app doesn't already provide it. Test your app as the keyboard opens and closes. See [Handle the keyboard and screen edges](#handle-the-keyboard-and-screen-edges). |
| Device permissions | A browser permission prompt alone might not be enough. Check the permissions granted to Power Apps in device settings, such as the microphone permission on Android. See [Handle device permissions](#handle-device-permissions). |
| Offline use | Not supported. You need an internet connection, even if you opened the app before. See [Handle connection loss](#handle-connection-loss). |
| App updates | After you republish, an app that's already open might show the previous version. Follow the update prompt and reopen the app if needed. |

## Adapt your code app for mobile

Use these approaches to handle the differences in the previous table. Most of them also work in a browser.

### Detect the Power Apps mobile app

To hide features that the Power Apps mobile app doesn't support, such as downloads, check `host.platform`:

```typescript
import { getContext } from '@microsoft/power-apps/app';

export async function isPowerAppsMobileApp(): Promise<boolean> {
  const { host } = await getContext();
  return host.platform === 'android' || host.platform === 'ios';
}
```

Earlier versions of the mobile app don't return `platform`.

### Work with files

To read the file that a user selects:

```typescript
export async function readSelectedFile(input: HTMLInputElement): Promise<ArrayBuffer | undefined> {
  const file = input.files?.[0];
  return file instanceof Blob ? file.arrayBuffer() : undefined;
}
```

To create a file, use `new Blob()` with a separate file name instead of `new File()`.

### Display PDFs

To show every page of a PDF on iOS 26 and later:

```html
<object data="document.pdf" type="application/pdf" width="100%" height="600" aria-label="Document">
  <iframe src="document.pdf" title="Document" width="100%" height="600"></iframe>
</object>
```

On earlier iOS versions, tell users to open the app in a desktop browser to see every page.

### Navigate between screens

Hash routers can show a blank screen in the mobile app, so use an in-memory router. The device **Back** button or gesture can close your app, so add a back link to each screen except the first. For example, with React Router:

```tsx
import { Link, MemoryRouter, Route, Routes } from 'react-router-dom';

export default function App() {
  return (
    <MemoryRouter>
      <Routes>
        <Route path="/" element={<Link to="/details">View details</Link>} />
        <Route path="/details" element={<Link to="/">Back</Link>} />
      </Routes>
    </MemoryRouter>
  );
}
```

For Vue Router, use [memory mode](https://router.vuejs.org/guide/essentials/history-mode#Memory-mode).

### Handle the keyboard and screen edges

On Android, while the keyboard is open, the mobile app adds an element to the end of `<body>`, so don't make `<body>` a flex or grid container. Android `env(safe-area-inset-*)` values can also include space that the mobile app already reserves, so using them as padding can double the space at screen edges.

### Handle device permissions

If a request for the microphone or another device feature fails, tell users to allow that permission for Power Apps in device settings, and offer another way to finish the task.

### Handle connection loss

When a request fails, keep the user's input on screen and offer a retry.

### Test in the Power Apps mobile app

Browser device emulation doesn't reproduce the mobile app. Test your published app in the Power Apps mobile app on Android and iOS, including file uploads, navigation, the keyboard in forms and dialogs, permissions, network loss, and republishing.

## Collect telemetry from code apps on mobile

The Power Apps mobile app doesn't call the `logMetric` function that you pass to `setConfig({ logger })`, so your logger doesn't receive built-in metrics such as `sessionLoadSummary` and `networkRequest`. To collect telemetry on mobile, record custom events directly from your app.

For example, to track successful file uploads with Azure Application Insights:

1. Follow [Set up Application Insights for your code app](how-to/set-up-azure-app-insights.md) to install the SDK and initialize the `appInsights` client when your app starts.
1. After an upload succeeds, call `appInsights.trackEvent({ name: "FileUploadSucceeded" })`, then call `appInsights.flush()`. The SDK holds events for up to 15 seconds before it sends them, and the Power Apps mobile app discards held events when the user closes your app. Don't include the file name or contents.
1. In your Application Insights resource, open **Monitoring** > **Logs** and run this query to see the events:

   ```kusto
   customEvents
   | where name == "FileUploadSucceeded"
   ```

## Troubleshoot code apps on mobile

Use the following guidance to resolve common issues and collect diagnostic information for code apps on mobile.

| Issue | Guidance |
| --- | --- |
| The app won't open | Check that the signed-in user has access to the published app and meets the [licensing requirements](overview.md#license-end-users-with-power-apps-premium). |
| You need console output | If device inspection is available, see [Android WebView debugging](https://developer.android.com/develop/ui/views/layout/webapps/debugging) or [iOS Web Inspector](https://webkit.org/web-inspector/enabling-web-inspector/#ios-device). |

If you contact Microsoft Support, include the device and OS, the Power Apps mobile app and `@microsoft/power-apps` versions, when the issue occurred (with time zone), steps to reproduce it, and any relevant console errors. Exclude credentials and customer data. For questions about undocumented functionality, see [Feedback and support](feedback-support.md).
