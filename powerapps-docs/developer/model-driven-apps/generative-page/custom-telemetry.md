---
title: Add custom telemetry to generative pages (preview)
description: Record custom events, measurements, diagnostics, dependencies, and caught errors from generative pages using the optional appInsights object.
author: jasongre
ms.author: jasongre
ms.date: 12/10/2026
ms.topic: how-to
ms.service: powerapps
search.audienceType:
  - maker
  - developer
ai-usage: ai-assisted
---

# Add custom telemetry to generative pages (preview)

Use custom telemetry to measure business actions that automatically collected telemetry doesn't cover, such as completing a task, applying a filter, or finishing an approval. You can request custom telemetry in the Power Apps generative page designer or through AI code generation tools with the `model-apps` plugin. Both automatic and custom telemetry are preview features.

> [!IMPORTANT]
> This feature is in preview. Preview features aren't meant for production use and might have restricted functionality.

Custom telemetry uses the environment's configured Application Insights export. Don't install the Application Insights JavaScript SDK or add a connection string to your page.

## Prerequisites

- An administrator must [configure Application Insights data export](/power-platform/admin/set-up-export-application-insights) for the environment, including the applicable data categories. Export settings must cover the signals you want to collect; receiving events doesn't establish that exception export is also configured.
- For external authoring, use the current `model-apps` plugin. For installation instructions, see [Create and edit generative pages with AI code generation tools](../../../maker/model-driven-apps/generative-page-external-tools.md#install-the-plugin).

## Automatically collected telemetry

Power Apps automatically collects the following telemetry for published generative pages when the applicable telemetry capability and environment export configuration are enabled:

| Automatically collected signal | Coverage |
| --- | --- |
| Page loads | Completed generative page loads and load duration. |
| Unhandled errors | Page-rendering errors and unhandled promise rejections. |
| Supported Data API operations | Duration and result of `createRow`, `updateRow`, `deleteRow`, `retrieveRow`, and `queryTable`. |
| Navigation | Records navigation attempts from a generative page, including source and target information. A navigation event doesn't confirm that the destination finished loading. |

Don't add custom instrumentation solely to duplicate these signals. Use custom telemetry for business outcomes, caught errors, or measurements not covered automatically, such as an approval completing successfully or the elapsed time of a multistep workflow.

Automatic Data API telemetry doesn't cover every API or network request. Connector calls, custom API calls, metadata lookups, and pagination operations aren't included in the coverage listed above. A business-specific data-load timer or an explicitly instrumented connector operation can provide information that the automatic signals don't.

For more information, see [Monitor a generative page with Application Insights (preview)](../../../maker/model-driven-apps/generative-pages.md#monitor-a-generative-page-with-application-insights-preview).

## Add custom telemetry

Displaying a dashboard or business metrics doesn't automatically instrument the page. You must edit existing pages to include the calls you want. The plugin's own usage telemetry setting doesn't control telemetry emitted by the published page.

1. Open a new or existing page in the generative page designer, or use your AI code generation tool with the `model-apps` plugin.
1. In your authoring prompt, describe the action you want to measure, when the signal should be recorded, and the non-sensitive properties to include. For example:

   > Add telemetry to the Approve button. After the approval operation succeeds, record an event named ApprovalCompleted with outcome success and source approval-button. Don't include record contents, names, email addresses, or reviewer comments.

1. Review the generated code to confirm it instruments only the requested actions. Custom telemetry uses the optional `appInsights` object supplied by Power Apps. For example, this call belongs in the successful completion path of the approval operation:

   ```typescript
   props.appInsights?.trackEvent("ApprovalCompleted", {
       outcome: "success",
       source: "approval-button"
   });
   ```

   Keep the optional access (`?.`) so the page continues to work when telemetry isn't available.

1. Save and publish the page, and perform the action in the published app. Verify results in the published app rather than designer preview.
1. Open **Logs** in the destination Application Insights resource and run the [custom-event query](#query-custom-events) after allowing time for export. Custom events appear in `dependencies` with `type == "GenPage CustomEvent"`, not in `customEvents`.

> [!IMPORTANT]
> Use stable event names and non-sensitive property values. Don't include customer field contents, names, email addresses, search text, reviewer comments, response bodies, credentials, or other sensitive information. A supported property key doesn't make sensitive content appropriate to send.

For frequently occurring interactions, such as typing or changing filters, ask the agent to debounce or throttle telemetry to avoid excessive events.

Other supported signals include numeric measurements, diagnostic traces, explicitly instrumented dependencies, caught errors, and named operation timers. The following sections describe the shared API and exported signals.

## Runtime behavior

`props.appInsights` is a platform-provided facade, not the `ApplicationInsights` object from the Application Insights JavaScript SDK. Don't install that SDK, initialize a separate telemetry client, or provide a connection string or instrumentation key to generated page code. Power Apps routes the signals through its telemetry export pipeline.

Telemetry calls return `void`; don't await them or make business-operation success depend on a telemetry result. Use the current prop rather than storing the facade in a ref. If you declare local page-prop types, include only the telemetry methods your page uses and preserve their signatures.

## API contract

```typescript
interface GenUXTelemetryProperties {
    entityName?: string;
    recordId?: string;
    outcome?: string;
    category?: string;
    itemType?: string;
    source?: string;
    statusCode?: string;
    count?: number;
    durationMs?: number;
    detail?: string;
}

interface GenUXTelemetryCallOptions {
    throttle?: {
        key: string;
        windowMs?: number;
        mode?: "trailing" | "leading";
    };
}

interface IGenUXPageAppInsightsTelemetry {
    trackEvent(name: string, properties?: GenUXTelemetryProperties,
        options?: GenUXTelemetryCallOptions): void;
    trackMetric(name: string, value: number, properties?: GenUXTelemetryProperties,
        options?: GenUXTelemetryCallOptions): void;
    trackTrace(message: string, properties?: GenUXTelemetryProperties,
        options?: GenUXTelemetryCallOptions): void;
    trackException(error: unknown, properties?: GenUXTelemetryProperties,
        options?: GenUXTelemetryCallOptions): void;
    trackDependency(name: string, properties?: GenUXTelemetryProperties,
        options?: GenUXTelemetryCallOptions): void;
    startTrack(name: string): void;
    stopTrack(name: string, properties?: GenUXTelemetryProperties,
        options?: GenUXTelemetryCallOptions): void;
}
```

These signatures show the page API. They don't provide instructions for importing a telemetry package. The API doesn't support SDK-style overloads such as `trackEvent({ name: "ApprovalCompleted" })`.

### Methods

| Method | Use |
| --- | --- |
| `trackEvent` | Record a meaningful business action or page milestone by using a stable event name. |
| `trackMetric` | Record a numeric measurement, such as a returned row count. |
| `trackTrace` | Record a non-sensitive diagnostic breadcrumb. Use sparingly. |
| `trackException` | Report a caught error through the page's error-reporting path without duplicating reports. Use a sanitized error rather than raw service responses or customer data. |
| `trackDependency` | Record an explicitly instrumented operation. This method doesn't execute the operation. The supplied duration and outcome must describe the actual operation. |
| `startTrack` / `stopTrack` | Measure an operation by using a matching name. The stopped timer is exported as a custom event. |

### Supported properties and privacy

Only the following property keys are supported. The system drops other keys.

| Property | Type | Guidance |
| --- | --- | --- |
| `entityName` | `string` | Table logical name, such as `account`. |
| `recordId` | `string` | Record identifier, only when appropriate under your organization's data policies; not a record name or field contents. |
| `outcome` | `string` | Stable result category, such as `success`, `failure`, or `cancelled`. |
| `category` | `string` | Coarse classification, such as `approval` or `search`. |
| `itemType` | `string` | Stable classification of the item acted on. |
| `source` | `string` | Call site or trigger, such as `approval-button` or `toolbar`. |
| `statusCode` | `string` | Recognized status code, not an arbitrary error message. |
| `count` | `number` | Numeric count. |
| `durationMs` | `number` | Operation duration in milliseconds. |
| `detail` | `string` | Fixed, non-sensitive diagnostic text; never user input or record contents. |

The host adds page identity and correlation information. Don't supply arbitrary `pageId`, `pageFriendlyName`, or correlation properties in the custom property bag.

> [!IMPORTANT]
> You are responsible for privacy-safe telemetry names, messages, errors, and values. Don't include customer field contents, names, email addresses, query or search text, reviewer comments, response bodies, credentials, or other sensitive information. Supported property keys aren't a sensitive-data detector. For search interactions, measure counts or outcomes rather than what a user typed.

Names are limited to 128 characters and property strings to 256 characters. Values longer than these limits are truncated. Null and undefined property values, objects, arrays, and non-finite numbers are discarded. `count` and `durationMs` are numeric; the other supported properties are strings. A non-finite metric value doesn't emit a measurement.

## Exported signals

Custom telemetry reuses the existing dependency and exception export tables. Don't look for these signals in `customEvents`, `customMetrics`, or `traces`.

| Method or signal | Application Insights table | Filter | Value location |
| --- | --- | --- | --- |
| `trackEvent` | `dependencies` | `type == "GenPage CustomEvent"` | Event name in `name`; properties in `customDimensions`. |
| `trackMetric` | `dependencies` | `type == "GenPage CustomMetric"` | Measurement in `customDimensions.value`, not dependency duration. |
| `trackTrace` | `dependencies` | `type == "GenPage CustomTrace"` | Message in `customDimensions.message`. |
| `trackDependency` | `dependencies` | `type == "GenPage CustomDependency"` | Operation name in `name`; exported duration and success describe the instrumented operation. |
| `trackException` | `exceptions` | `type == "gen_page_custom_error"` | Exported exception fields and custom dimensions. |
| Matched `stopTrack` | `dependencies` | `type == "GenPage CustomEvent"` | Timer name in `name`; elapsed milliseconds in `customDimensions.durationMs`. |

### Query custom events

Run this query from **Logs** in the destination Application Insights resource:

```kusto
dependencies
| where timestamp > ago(24h)
| where type == "GenPage CustomEvent"
| where name == "ApprovalCompleted"
| project timestamp, name,
    outcome = tostring(customDimensions.outcome),
    source = tostring(customDimensions.source),
    pageFriendlyName = tostring(customDimensions.pageFriendlyName),
    pageId = tostring(customDimensions.pageId),
    operation_Id
| order by timestamp desc
| take 100
```

To narrow the query to a page, insert the following filter before `project` and replace the placeholder with your page reference ID:

```kusto
| where tostring(customDimensions.pageId) == "<page-reference-id>"
```

Use `operation_Id` to correlate exported records from the same page operation rather than assuming every signal's record ID is the page-load ID.

These examples use the Application Insights resource schema. When querying a Log Analytics workspace directly, use the corresponding workspace tables and columns, such as `AppDependencies`, `TimeGenerated`, `Properties`, and `OperationId`.

### Metric precision

Don't rely on fractional metric precision without verifying the exported value in your target environment. The metric pipeline can round fractional measurements before export; converting an exported value to `double` can't restore lost precision. Prefer integer units, such as counts or whole milliseconds, when those units meet your measurement needs.

## Frequent interactions and throttling

Debounce rapid interactions at the source and use a distinct, stable throttle key for each call site:

```typescript
props.appInsights?.trackEvent(
    "SearchApplied",
    { count: resultCount, category: "search" },
    {
        throttle: {
            key: "contacts-search",
            windowMs: 1000,
            mode: "trailing"
        }
    }
);
```

This example records a result count, not the search text. Throttle options work as follows:

| Option | Description |
| --- | --- |
| `key` | Identifies the call site. Keys are shared across methods within the same facade, so don't reuse a key for unrelated events. |
| `windowMs` | Specifies a positive coalescing window in milliseconds. The default is 1,000 milliseconds. |
| `trailing` | Reports the latest pending call after the window passes without another call with the same key. This is the default. |
| `leading` | Reports the first call and suppresses subsequent calls with the same key during the window. |

The platform also applies protective emission limits. High-frequency calls can be dropped, and a telemetry method returning doesn't acknowledge delivery to Application Insights. Review exported results when validating instrumentation. The host can replace or dispose the facade. Disposal can flush pending trailing calls.

## Named operation timers

Call `startTrack` when the actual operation begins and exactly one matching `stopTrack` when it settles, including failure paths. A start doesn't emit a row. A matched stop records a custom event with the measured duration, overriding any caller-supplied `durationMs`.

Starting the same name again replaces its previous start time. An unmatched or repeated stop emits nothing. Avoid using the same timer name for overlapping operations in a single page instance.

When multiple components share one in-flight request, place instrumentation inside the code that creates the request, not in every subscriber. Preserve the operation's error handling and don't report the same failure more than once.

## Troubleshooting

If a query returns no rows:

1. Confirm the published page contains the requested instrumentation and exercise that action again.
1. Confirm you're querying the correct Application Insights resource, page, time window, table, and signal type. Allow time for export; don't assume immediate delivery.
1. Confirm custom telemetry is available in the target environment. An absent optional facade leaves the page functional but doesn't emit custom signals.
1. Ask an administrator to check the export configuration and selected data categories, particularly if events arrive but caught exceptions don't.

Automatically collected telemetry and custom telemetry are separate capabilities. Receiving automatic page-load telemetry doesn't establish that a custom call was generated or exported. Likewise, a generated call doesn't prove it reached the destination.

For export setup and troubleshooting, see [Export data to Application Insights](/power-platform/admin/set-up-export-application-insights).

## Related content

- [Generate a page using natural language](../../../maker/model-driven-apps/generative-pages.md)
- [Create and edit generative pages with AI code generation tools](../../../maker/model-driven-apps/generative-page-external-tools.md)
- [dataApi reference for generative pages](data-api/index.md)
