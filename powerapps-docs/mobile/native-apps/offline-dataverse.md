---
title: Set up and test offline Dataverse data in a native mobile app (preview)
description: Choose the Dataverse data a pilot user needs offline and test that it synchronizes after the device reconnects.
author: shwetamurkute
ms.author: ruchidixit
ms.reviewer: smurkute
ms.service: powerapps
ms.subservice: mobile
ms.topic: how-to
ms.date: 12/07/2026
ai-usage: ai-generated
---

# Set up and test offline Dataverse data in a native mobile app (preview)

[!INCLUDE [cc-beta-prerelease-disclaimer](../../includes/cc-beta-prerelease-disclaimer.md)]

Start with a development app [connected to Dataverse](edit-native-app.md#connect-a-screen-to-real-data). You need permission to publish offline profiles or an administrator's help. A profile doesn't make other connectors work offline.

## Set up one pilot user

1. In the app folder, enter `/setup-offline-profile`. Ask to make a technician's work orders available offline.
2. Review offline access and change tracking. Choose the rows, columns, related records, and sync frequency. On approval, the agent publishes the profile and saves `offline-profile.json`.
3. Ask for a download size estimate, then approve assignment to one pilot user or team. Publishing alone doesn't assign users or grant data access.

## Test on a device

Use an [installed test build](faq.yml#how-can-testers-install-the-app-before-a-public-store-release-) that includes this profile and opens without Metro.

1. Sign in online as the pilot user. Wait for the first sync and open a test work order.
2. Disconnect, close and reopen the app, and find the same order. If offline edits are supported, change a field and save.
3. Reconnect and wait for sync. Verify any edit on the same record in Dataverse.

If data is missing, review the profile scope. After a table or column changes, ask the agent to update and republish the profile, then retest.
