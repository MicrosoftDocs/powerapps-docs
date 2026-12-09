---
title: "How to: Get context data"
description: "Use the getContext function to get context information about the app and signed-in user. This information enables apps to deliver personalized experiences and make informed decisions at runtime based on metadata."
ms.author: jordanchodak
author: jordanchodakWork
ms.date: 12/08/2026
ms.reviewer: jdaly
ms.topic: how-to
contributors:
- JimDaly
---
# How to: Get context data

The `getContext` function retrieves contextual information about the app and the signed-in user. This information enables apps to deliver personalized experiences and make informed decisions at runtime based on metadata. The `getContext` function communicates with the web player to obtain context data. The `getContext` function is lightweight and focuses on metadata and authentication-related properties.

## Why use context data?

The context data returned by the `getContext` function provides rich details about the app and the user, enabling scenarios that go beyond basic app functionality. Here's why these properties matter:

- **Enhanced telemetry and debugging**: Parameters like `sessionId` allow you to correlate app sessions with platform telemetry, making it easier to troubleshoot issues. Access to identifiers such as [IAppContext.appId](#iappcontext) and [IUserContext.userPrincipalName](#iusercontext) helps track usage patterns and diagnose problems quickly.

- **Personalized experiences**: User context properties simplify personalization without requiring more data calls. You can tailor app behavior based on user identity, delivering dynamic experiences for different roles or individuals.

- **Feature control and conditional logic**: Parameters can act as feature gates or flags, enabling you to turn features on or off for specific users or environments. They can also be used to show different UI elements or workflows depending on the context.

- **Consistency with canvas apps**: These parameters align with session details available in canvas apps, but now you can use them directly in code, unlocking more flexibility.

## Steps

1. Import the `getContext` function.

   ```typescript
   import { getContext } from '@microsoft/power-apps/app'; 
   ```

1. Retrieve context.

   Call `getContext` as an asynchronous function to get the context object.

   ```typescript
   const ctx = await getContext();

   // Now you can access these context properties
   const appId = ctx.app.appId;
   const environmentId = ctx.app.environmentId;
   const queryParams = ctx.app.queryParams;
   const dataverseOrgUrl = ctx.app.dataverseOrgUrl;
   const appUrl = ctx.app.appUrl;
   const fullName = ctx.user.fullName;
   const objectId = ctx.user.objectId;
   const systemUserId = ctx.user.systemUserId;
   const tenantId = ctx.user.tenantId;
   const userPrincipalName = ctx.user.userPrincipalName;
   const sessionId = ctx.host.sessionId;
   ```

## Get the current user's Dataverse ID

Use `ctx.user.systemUserId` to get the ID of the current user's `systemuser` row in the app's linked Dataverse environment without a separate query. This value differs from `ctx.user.objectId`, which identifies the user in Microsoft Entra ID. Use `systemUserId` when you need to reference the user's Dataverse row.

## API response

The context you get back implements the [`IContext`](#icontext) interface.

### `IContext`

The following table describes the properties available in the `IContext` interface:

|Property|Type|Description|
|---|---|---|
| `app` | [IAppContext](#iappcontext) | The app's context |
| `user` | [IUserContext](#iusercontext) | The user's context |
| `host` | [IHostContext](#ihostcontext) | The host's context |

### `IAppContext`

The following table describes the properties available in the `IAppContext` interface:

|Property|Type|Description|
|---|---|---|
| `appId` | string | The ID of the app being played |
| `environmentId` | string | The ID of the environment where the app lives |
| `queryParams` | Record<string, string> | The query parameters added to the URL |
| `dataverseOrgUrl` | string | The dataverse URL of the environment where the app lives |
| `appUrl` | string | The URL of the app. |

### IUserContext

The following table describes the properties available in the `IUserContext` interface:

|Property|Type|Description|
|---|---|---|
| `fullName` | string | The full name of the user playing the app |
| `objectId` | string | The Microsoft Entra object ID of the user playing the app. |
| `systemUserId` | string (optional) | The ID of the current user's `systemuser` row in the linked Dataverse environment. The property can be omitted or empty when unavailable. |
| `tenantId` | string | The ID of the tenant where the app lives |
| `userPrincipalName` | string | The user principal name (UPN) of the user playing the app |

### IHostContext

The following table describes the properties available in the `IHostContext` interface:

|Property|Type|Description|
|---|---|---|
| `platform` | string (optional) | Where the app runs: `web` in a web browser, or `android` or `ios` in the Power Apps mobile app. |
| `sessionId` | string | The ID of the current session. This value changes every time the app is opened |
