---
title: Change an existing native mobile app (preview)
description: Connect a data source, update a screen, or change the colors in an existing Power Apps native mobile app.
author: shwetamurkute
ms.author: ruchidixit
ms.reviewer: smurkute
ms.service: powerapps
ms.subservice: mobile
ms.topic: how-to
ms.date: 12/07/2026
ai-usage: ai-generated
---

# Change an existing native mobile app (preview)

[!INCLUDE [cc-beta-prerelease-disclaimer](../../includes/cc-beta-prerelease-disclaimer.md)]

Open your app folder in the coding agent. `/edit-app --plan-only` saves a plan without changing app code.

## Connect a screen to real data

1. Confirm your development environment. `/setup-datamodel --plan-only` previews changes. Approve only the tables, lists, or connections you need.
2. Start with `/add-datasource`. For example, ask `/add-sharepoint` to show your existing **Inspections** list on the home screen. For Dataverse, use `/add-dataverse`.
3. Use `/list-connections` to select this environment's connection ID or a solution reference to it. Choose **Full app integration** and check that a known item appears. **Implementation only** adds the source without changing screens.

Refresh a changed connector with `/add-connector --refresh --data-source-name <registered-name>`. To stop using a list, remove its screen references, then run `/add-sharepoint --remove --data-source-name <registered-name>`. The list and its records stay in SharePoint.

Screen previews use local sample data in screens-first mode. `/add-sample-data` inserts **real Dataverse records**. Review the environment, tables, and row count before approving.

## Change a feature or the design

Try `/edit-app "Add signature capture to the work order screen"`. Choose where to save it, such as a Dataverse Image column. To add the code without changing screens, use `/add-native pen-input --implementation-only`. On a supported device, test saving, reopening, and cancelling a signature.

Use `/design-system --refresh palette` to change colors or `/design-system --reskin` for a new theme. `/preview-screens` shows the layout, not sign-in, live data, or native controls.
