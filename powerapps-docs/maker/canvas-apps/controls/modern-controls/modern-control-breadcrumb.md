---
title: Breadcrumb modern control in canvas apps (preview) - Power Apps
description: Learn about the properties, selection outputs, active-item styling, and examples of the Breadcrumb modern control in Power Apps canvas apps.
author: yogeshgupta698
ms.topic: reference
ms.custom: canvas
ms.date: 12/07/2026
ai-usage: ai-generated
ms.subservice: canvas-maker
ms.author: yogupt
ms.reviewer: joshuapa
search.audienceType:
  - maker
---

# Breadcrumb modern control in canvas apps (preview)

Show a navigation trail that helps users understand their current location and return to another level.

[!INCLUDE [preview-note](~/../shared-content/shared/preview-includes/preview-note.md)]

## Description

The **Breadcrumb** modern control displays records in the order supplied by **Items**. The last record is the active location. Earlier records can represent parent pages or sections. Add **OnSelect** or **OnChange** formulas to perform navigation; the control doesn't navigate or shorten the trail automatically.

When the trail doesn't fit, the control moves a leading set of records into an overflow menu and keeps the active item visible. Selecting an earlier record changes **SelectedItem**, not **ActiveItem**.

## General

**Items** – The ordered table of records that defines the trail. The last record supplies `ActiveItem`. An empty table displays no trail items.

**ItemDisplayText** – The expression that returns each record's display label. The default is `ThisItem.Value`.

**ItemIcon** – The expression that returns an icon name for each record. The default is `ThisItem.Icon`. Set it to `""` if your records don't have an icon column and you don't want icons. Empty or unrecognized names don't display an icon.

**Visible** – Whether the control appears or is hidden.

### Item schema

The inserted sample uses the following record shape:

| Column | Type | Purpose |
| --- | --- | --- |
| `Key` | Text. | An app-defined identifier that formulas can read from the selected record. It isn't a separately configurable control property. |
| `Value` | Text. | The label that the default **ItemDisplayText** expression uses. |
| `Icon` | Text. | The icon name that the default **ItemIcon** expression uses. Use `""` for no icon. |

You can use different label and icon column names by changing **ItemDisplayText** and **ItemIcon**. Additional columns remain available in the output records. The table order defines the trail; there's no parent-child mapping or nested `Children` schema.

## Behavior

**DisplayMode** – Use `DisplayMode.Edit` to enable item and overflow-menu interaction. `DisplayMode.View` makes the control read-only, and `DisplayMode.Disabled` disables it. Neither read-only nor disabled mode fires selection actions.

**OnSelect** – Actions to perform when the user activates a trail item, including the last item or an item in the overflow menu. `SelectedItem` is committed before this formula runs. This event also fires when the user selects the same record again, so you can use it to refresh the current page.

**OnChange** – Actions to perform only when user interaction changes `SelectedItem`. When both events apply, `OnChange` runs before `OnSelect`. Avoid putting the same navigation action in both events.

While `OnSelect` is running, the control blocks additional item activations.

Use `Reset(Breadcrumb1)` to restore `SelectedItem` to the last record in `Items` without firing `OnChange`. Changing `Items` also resets `SelectedItem` and `ActiveItem` to the new last record, even if the previously selected record remains in the table.

## Output properties

**SelectedItem** – The most recently selected source record. Initially, and after reset or a change to **Items**, this is the last record. It becomes blank when **Items** is empty.

**ActiveItem** – The last source record in `Items`, or blank when the table is empty. Selecting another record doesn't change this output or move the active-item styling. Change `Items` to change the active location.

For example, with a trail of **Home**, **Products**, and **Product details**, selecting **Products** sets `SelectedItem` to the products record. `ActiveItem` remains the product-details record until your formula changes the trail.

## Size and position

**[X](../properties-size-location.md)** and **[Y](../properties-size-location.md)** – The control's position relative to its parent.

**Width** – The width of the control. The template default is `300`.

**Height** – The height of the control. The template default is `48`, or `52` for a phone layout.

The template minimum width and height are `44`. Give the control enough room for your font settings and surrounding layout. The overflow menu adapts to available width; long labels can be truncated.

## Style and theme

The control has separate typography properties for the trail and its active item.

**BasePaletteColor** – The palette override used by the control. The active-item color can use this palette when no explicit text color overrides it.

**Font** – The font family used throughout the trail, including the active item.

**Size** – The text size for the trail. The template default is `14`, or `26` for a phone layout. This property is numeric, not a `"Small"`, `"Medium"`, or `"Large"` enum.

**Color** – The trail text color.

**FontWeight** – The trail text weight. Use `FontWeight.Bold`, `FontWeight.Semibold`, `FontWeight.Normal`, or `FontWeight.Lighter`. An unset override uses theme styling.

**Italic**, **Underline**, and **Strikethrough** – Whether trail text uses the corresponding style. Each defaults to `false`. These settings don't set the active item's corresponding Boolean styles.

### Active-item style

These properties always apply to the last record in **Items**, not to whichever record the user selected most recently.

| Property | Description |
| --- | --- |
| **ActiveItemColor** | Text color for the active item. Unset by default; the control uses the trail color or theme/palette styling. |
| **ActiveItemSize** | Text size for the active item. Unset by default; a missing or nonpositive override falls back to **Size**. |
| **ActiveItemFontWeight** | Font weight for the active item. Default is `FontWeight.Semibold`. Use the same `FontWeight` enum values as **FontWeight**. |
| **ActiveItemItalic** | Whether the active item is italic. Default is `false`. |
| **ActiveItemUnderline** | Whether the active item is underlined. Default is `false`. |
| **ActiveItemStrikethrough** | Whether the active item has a strikethrough. Default is `false`. |

The active item's Boolean styles are independent: blank is treated as `false`, not as inheritance from **Italic**, **Underline**, or **Strikethrough**. Items in the overflow menu use the normal trail typography.

## Accessibility

**AccessibleLabel** – The accessible name of the breadcrumb navigation region. Set a meaningful label, such as `"Product navigation"`. If the label is empty, the control uses its localized default.

**ContentLanguage** – The language of the control's content.

**Tooltip** – Explanatory text for the control, also available when its items receive keyboard focus.

The last item exposes the current-page state and remains activatable with the keyboard. Icons are decorative; use meaningful text labels rather than relying on icons alone. Test keyboard navigation, overflow, focus visibility, and text contrast with your app's layout and theme.

## How to use this control

Use a breadcrumb when your app has a hierarchy, such as Home, Products, and Product details. Supply both the trail data and the action to take when a user selects a destination.

### Create a navigation trail

1. Create or open a canvas app with [modern controls enabled](overview-modern-controls.md).
2. Create screens named `HomeScreen`, `ProductsScreen`, and `ProductDetailsScreen`. Add buttons or other navigation so you can reach each screen.
3. On `ProductDetailsScreen`, insert a **Breadcrumb** control and rename it `Breadcrumb1`.
4. Set **Items** to the following formula:

   ```power-fx
   Table(
       {Key: "home", Value: "Home", Icon: "Home"},
       {Key: "products", Value: "Products", Icon: ""},
       {Key: "details", Value: "Product details", Icon: ""}
   )
   ```

5. Set **ItemDisplayText** to `ThisItem.Value`, **ItemIcon** to `ThisItem.Icon`, and **AccessibleLabel** to `"Product navigation"`. The last record, Product details, is the active item.
6. Set **OnSelect** to the following formula. Leave **OnChange** empty so a single activation doesn't navigate twice:

   ```power-fx
   Switch(
       Self.SelectedItem.Key,
       "home", Navigate(HomeScreen),
       "products", Navigate(ProductsScreen),
       "details", Navigate(ProductDetailsScreen)
   )
   ```

7. Add a **Breadcrumb** control to `ProductsScreen` with the same mappings and **OnSelect** formula, but include only the Home and Products records in **Items**. On `HomeScreen`, include only the Home record. Each screen's trail now ends at its own current location.
8. Preview the app from `ProductDetailsScreen` and select **Products**. The app opens `ProductsScreen`, where **Products** is active. Select **Home** to open `HomeScreen`.

The control doesn't build a trail from screen names or navigation history. Maintain the ordered **Items** table for each location. For dynamic hierarchies, generate the table from your app's hierarchy data and update it when the displayed location changes.

### Use your own record columns

Your table doesn't have to use `Value` and `Icon`. If its label column is `Title`, set **ItemDisplayText** to `ThisItem.Title`. If there are no icons, set **ItemIcon** to `""` instead of leaving a reference to a nonexistent column.

Keep a stable app-defined identifier, such as `Key`, for the navigation formula. It distinguishes destinations with the same display text. **SelectedItem** returns the source record, including additional columns; there's no separate **ItemKey** property to configure.

### Check selection and overflow

Temporarily set **OnSelect** to `Notify(Self.SelectedItem.Value)` to inspect selection without navigating. Select **Products** twice: both activations run **OnSelect**, but only a changed selection runs **OnChange**. **Product details** remains active because it's still the last record in **Items**.

Reduce the control's **Width** until the overflow button appears. Open it and select a hidden ancestor; the same **SelectedItem** and event behavior applies. Restore enough width for your layout, and test the overflow menu with the keyboard. Long individual labels can still be truncated.

Set **DisplayMode** to `DisplayMode.View` or `DisplayMode.Disabled` when navigation must not be interactive. Use `Reset(Breadcrumb1)` to restore the selected record to the end of the trail, not to navigate or reconstruct **Items**.

## YAML example

This YAML example uses `ModernBreadcrumb@1.7.1` with the `ActiveItem` typography properties. It doesn't require a data connection or named destination screens because it displays a notification rather than navigating.

```yaml
- Breadcrumb1:
    Control: ModernBreadcrumb@1.7.1
    Properties:
      Items: |-
        =Table(
          {Key: "home", Value: "Home", Icon: "Home"},
          {Key: "products", Value: "Products", Icon: ""},
          {Key: "details", Value: "Product details", Icon: ""}
        )
      ItemDisplayText: =ThisItem.Value
      ItemIcon: =ThisItem.Icon
      DisplayMode: =DisplayMode.Edit
      Size: =14
      FontWeight: =FontWeight.Normal
      ActiveItemFontWeight: =FontWeight.Semibold
      ActiveItemItalic: =false
      ActiveItemUnderline: =false
      ActiveItemStrikethrough: =false
      AccessibleLabel: ="Product navigation"
      OnSelect: =Notify(Self.SelectedItem.Value)
      Width: =480
      Height: =48
      X: =24
      Y: =24
```

Initially, `SelectedItem` and `ActiveItem` both contain the product-details record. Select **Products** to display its label. `SelectedItem` changes, but **Product details** remains the active item. Select **Products** again to see that `OnSelect` still runs even though the selection stays the same.

To navigate instead, use the screen setup and `OnSelect` formula in [Create a navigation trail](#create-a-navigation-trail). Update the destination screen's trail data to represent its current location.

## Limitations

- **Items** defines the entire trail and its order. Selecting an ancestor doesn't remove later records automatically.
- **ActiveItem** and **SelectedItem** are outputs, not writable selection inputs. The hidden compatibility property **Default** doesn't affect selection; don't use it to choose the active item.
- There are no exposed **MaxDisplayedItems**, **OverflowIndex**, or **OverflowPosition** properties. Available width controls which leading records move into the overflow menu.
- There's no exposed per-item URL or disabled mapping. Implement navigation in the behavior formulas and use **DisplayMode** for control-wide interaction.
- The current property names are **SelectedItem**, **Size**, and **ActiveItemColor**, **ActiveItemSize**, **ActiveItemFontWeight**, **ActiveItemItalic**, **ActiveItemUnderline**, and **ActiveItemStrikethrough**. Don't use older `Selected`, `FontSize`, `CurrentItem*`, or `SelectedItem*` typography names for this version.

## See also

- [Modern controls overview](overview-modern-controls.md)
- [Size and location properties](../properties-size-location.md)
