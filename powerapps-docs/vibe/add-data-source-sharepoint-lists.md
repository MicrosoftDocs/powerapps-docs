---
title: Use SharePoint lists as a data source in Power Apps vibe (preview)
description: Learn how to connect and add SharePoint lists as data sources in Power Apps vibe (preview). Build apps quickly while using existing SharePoint workflows.
author: joshuapartlow
ms.author: joshuapa
ms.reviewer: joshuapa
ms.date: 12/01/2026
ms.topic: how-to
ms.subservice: code-apps
ms.custom: vibe
ms.contributors:
- joshuapa
- yueshu
reviewer: joshuapartlow
---

# Add a SharePoint list in Power Apps vibe (preview)

> [!IMPORTANT]
> Power Apps Vibe is retiring. Migrate your apps to Copilot Studio or Copilot Cowork to continue editing.
>
> - **Through November 30, 2026:** Edit, migrate, or download your Vibe apps.
> - **December 1–31, 2026:** Migrate or download your apps. Editing in Vibe is no longer available.
> - **After December 31, 2026:** You can no longer access your Vibe apps.
>
> For instructions about how to migrate your app, please see [Migrate apps created with Power Apps Vibe](migrate-apps.md).

[This article is prerelease documentation and is subject to change.]

Connect your SharePoint lists directly to Power Apps vibe and start building apps with your existing data in minutes. No migration required.

Build a functional app using your SharePoint list data while keeping your current workflows intact. This approach is ideal for scenarios where you want to:

- Use existing SharePoint lists.
- Build apps quickly without data migration. 
- Maintain your current SharePoint-based workflows.

> [!IMPORTANT] 
> SharePoint lists are currently read-only in Power Apps vibe. To modify list items, you need to make changes directly in SharePoint.

## Prerequisites

You need access to the SharePoint site that contains the list you want to use.

## Add an existing SharePoint list

Select an existing SharePoint list to use with your app. Vibe doesn't suggest or automatically identify available lists.

1. Sign in to [https://vibe.powerapps.com](https://vibe.powerapps.com/).
1. Open an app for editing, and then select **Data** > **Add table** > **Existing SharePoint list**.

    :::image type="content" source="media/sharepoint-data/add-sharepoint-list-vibe.png" alt-text="Connect to a SharePoint list in Power Apps vibe ":::

1. Enter the SharePoint site URL, and then select **Connect**. Alternatively, select a site from **Recent sites**.
1. Under **Select a list**, choose the list you want to add, and then select **Connect**.
1. Vibe connects directly to your SharePoint list. After the list is added, it appears in the data workspace with a SharePoint icon and its columns.

    :::image type="content" source="media/Sharepoint-data/sharepoint-data-added-vibe.png" alt-text="SharePoint list added to vibe":::

## Limitations

- **Location**,**ManagedMetadata**, **Calculated**, **ExternalData**, and **TaskOutcome** columns aren’t currently supported and are converted to text columns.
