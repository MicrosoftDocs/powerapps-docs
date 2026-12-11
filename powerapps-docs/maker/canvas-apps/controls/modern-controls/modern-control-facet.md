---
title: Facet modern control in canvas apps (preview) - Power Apps
description: Configure Facet filters, search, and counts, and understand SharePoint, Dataverse, and other data-source limits in Power Apps canvas apps.
author: yogeshgupta698
ms.topic: reference
ms.custom: canvas
ms.date: 12/09/2026
ms.subservice: canvas-maker
ms.author: yogupt
ms.reviewer: joshuapa
ai-usage: ai-generated
search.audienceType:
  - maker
---

# Facet modern control in canvas apps (preview)

Use the **Facet** modern control to filter a table through a set of fields and display matching records in a separate results control. Local tables can feed a gallery or Data Grid. Query-backed outputs require the modern Data Grid, as described in [Connect to a data source](#connect-to-a-data-source).

[!INCLUDE [preview-note](~/../shared-content/shared/preview-includes/preview-note.md)]

> [!IMPORTANT]
> A connector's support for delegation doesn't mean Facet supports that connector's delegated queries. The current query-backed Facet path supports native Dataverse sources only, where Facet delegation is available. For SharePoint, SQL Server, and other connected sources, use a bounded local collection only when your app can work with that subset. See [Data sources and delegation](#data-sources-and-delegation).

## Description

Bind **Items** to a table or collection, and use **Fields** to add up to five supported columns. Each field provides a filter appropriate to its data type. Bind a results control to **FilteredItems** to display matching records.

Filters combine with **AND** across fields and **OR** within one field's selected options. Results update when users change an accepted selection; there's no separate apply step. The control doesn't change the source records.

## General

| Property | Description |
| --- | --- |
| **Items** | The table of records to filter. Provides the schema used to configure child fields. |
| **Heading** | The heading above the filters. Defaults to localized text for "Filters". |
| **ShowClearButton** | Whether to show **Clear all**. The default is `true`. Clearing removes current filters without changing their authored defaults. |
| **Visible** | Whether the control appears. Hiding it doesn't clear its filters. |

## Behavior and outputs

| Property | Description |
| --- | --- |
| **FilteredItems** | The matching records, with the same schema as **Items**. Preserves record order and duplicates. With no active filters, returns all supplied records. |
| **OnChange** | Actions to run after a user operation updates the accepted filters and output. Resets, changes to defaults, option searches, and expanding or collapsing an option list don't originate this event. |
| **DisplayMode** | `DisplayMode.Edit` allows filter changes. `DisplayMode.View` prevents selection and range changes but allows option search and expansion. `DisplayMode.Disabled` prevents interaction. Both preserve the accepted filters. |

Bind the results control directly to `Facet1.FilteredItems`. You don't need an **OnChange** formula to copy records to another collection.

Use `Reset(Facet1)` to restore all child fields' default selections. Use `Reset(AmountField)` to restore only the defaults of a child named `AmountField`. Reset differs from **Clear all**, which removes selections instead of restoring defaults.

## Configure fields

Select the Facet control, open **Fields**, and add the columns users need to filter. The source column's metadata determines each child field's type. The parent arranges the fields; don't position or resize them independently.

| Source column type | Filter | Defaults | Outputs |
| --- | --- | --- | --- |
| Scalar Choice, including Dataverse Choice. | Multiple checkboxes with typed option values. | **DefaultSelectedItems**. | **SelectedItems**. |
| Single-choice record with one `Value` column. | Multiple checkboxes with text or typed Choice values. | **DefaultSelectedItems**. | **SelectedItems**. |
| Multiple-choice table with one `Value` column. | Checkboxes; a source record matches any selected member. | **DefaultSelectedItems**. | **SelectedItems**. |
| Boolean, including Boolean-backed Choice. | Checkboxes for true and false. | **DefaultSelectedItems**. | **SelectedItems**. |
| Number, decimal, or currency. | Minimum and maximum inputs. | **DefaultMin**, **DefaultMax**. | **Min**, **Max**. |
| Date or DateTime. | Start and end date inputs, with optional time entry. | **DefaultStartDate**, **DefaultEndDate**. | **StartDate**, **EndDate**. |

These types describe eligible fields, not delegation support for every source. Plain text columns aren't Choice fields. A supported choice record or table has exactly one column named `Value`, containing text or typed Choice values. A lookup such as `{Id: 1, Value: "Red"}`, a person column, or an arbitrary record or table isn't a Choice field.

For SharePoint data loaded into a local collection, Yes/No, Number, Currency, and Date and Time columns can use the corresponding Boolean, number, and date editors. Single- and multiple-choice columns qualify only when their Power Fx schema retains the supported `Value` shape. SharePoint text, Lookup, Person, and Group columns aren't added as Choice filters. Unsupported columns can still appear in the results control.

### Shared field properties

Each field exposes the following properties.

| Property | Description |
| --- | --- |
| **Label** | The field heading. |
| **IsFiltered** | Whether the field has a selected option or at least one range endpoint. This property doesn't indicate whether the filter reduces the current results. |
| **Visible** | Whether the field's user interface appears. A hidden field's active filter still affects **FilteredItems**. |
| **AccessibleLabel**, **Tooltip**, **ContentLanguage** | The field's accessible label, explanatory text, and content language. |

Studio generates the source-column and type bindings when you select fields. Reconfigure the fields after changing to an incompatible schema rather than editing their internal bindings or relying on automatic type conversion.

### Choice and Boolean fields

**DefaultSelectedItems** and **SelectedItems** use a flat table with a `Value` column.

- For a Boolean field, `Table({Value: false})` selects the false option.
- For a text-valued choice record or multiple-choice field, `Table({Value: "Red"})` selects Red. Don't wrap a multiple-choice selection in another table-valued column.
- For a scalar typed Choice, supply the typed Choice value in `Value`, not its display caption. Preserve the source's Choice metadata.

For local tables, options come from values in the full supplied **Items**, not just the current matches. Text-choice identity is case-sensitive. Blank and whitespace-only text options aren't displayed. Selected options missing from the current input remain available so users can clear them.

Use **TrueLabel** and **FalseLabel** to customize the Boolean option labels. Boolean fields always offer both options. Selecting both options includes true and false values but excludes blanks.

### Search and expand options

Choice fields expose **Searchable**, which defaults to `false`, and **SearchTextPlaceholder**. These properties don't apply to Boolean or range fields.

Set **Searchable** to `true` to search displayed option labels by case-insensitive substring. Searching narrows the visible options, not the matching records. Selections hidden by a search remain active. Clear the search text to see them again.

A blank **SearchTextPlaceholder** uses localized text based on the field label. An explicit `""` suppresses the placeholder. Set **AccessibleLabel** to give the search input a meaningful accessible name.

Lists with seven or more options initially show five, with selected options taking priority. **See more (N)** reveals additional options, including hidden selections. Lists with six or fewer options show all options. **See less** collapses an expanded list. Expanding, collapsing, and searching don't clear selections or fire **OnChange**.

### Option counts and selection summaries

**ShowOptionCounts** defaults to `true` for scalar typed Choice and Boolean fields. It isn't available for record-choice, multiple-choice, number, or date fields.

Each count is the number of records matching that option **and the other fields' filters**. The counted field's own selection is excluded. For example, with an Amount minimum of `3`, the Boolean counts show how many records at or above `3` are true or false, even if only true is selected.

For local inputs, counts describe only the supplied rows, even when the collection originally came from SharePoint or another connected source. They aren't full-list counts unless the entire intended data set is present locally. SharePoint record-choice and multiple-choice fields don't expose **ShowOptionCounts**; eligible Boolean fields can still show counts for the local rows.

For query-backed Dataverse inputs, counts require a complete supported aggregate response. Dataverse's [OData aggregation limit](../../../../developer/data-platform/webapi/query/aggregate-data.md) applies to up to 50,000 input records evaluated by the aggregate query, not 50,000 option groups or displayed grid rows. Facet hides counts when it can't obtain a complete response, including an aggregate-limit error, an incomplete response, or an unsupported query. This condition doesn't by itself mean the row-filtering query failed. Facet doesn't download all matching records to recover missing counts.

Counts can temporarily reflect an earlier completed update. A known zero-count option remains selectable. Setting **ShowOptionCounts** to `false` hides counts; it doesn't enable an unsupported data source or delegated query.

Choice headings can also show **(x of y selected)**. This summary counts selected options, including hidden selections, against the available option catalog. It isn't a matching-record count. Searching doesn't change the catalog total.

### Number and date ranges

Both range endpoints are inclusive. A blank endpoint leaves that side unbounded. Reversed endpoints return no matching records; the control doesn't swap them. An active filter excludes records with a blank value in that field.

Invalid or incomplete range input doesn't replace the last accepted filter. Correct the input or use the field's clear button to remove it. Numeric values that can't retain their significant digits at the supported precision are rejected.

Date fields additionally expose these properties.

| Property | Description |
| --- | --- |
| **DateTimeZone** | Uses `DateTimeZone.Local` by default. Use `DateTimeZone.UTC` for UTC date and time input. Changing this property preserves displayed wall-clock values while rebasing the filter endpoints; it doesn't rewrite source timestamps or default formulas. |
| **Format** | The date display format. Defaults to `DatePickerFormat.LongAbbreviated`. Also supports `DatePickerFormat.Short`, `DatePickerFormat.YearMonth`, or a custom date pattern such as `"yyyy-mm-dd"`. |
| **ShowTime** | Whether to show time entry. The default is `true`. Time entry uses minute precision. When `false`, endpoints use midnight in the selected time zone. |

> [!NOTE]
> An end date with time hidden means midnight at the start of that date, not the end of day. With time shown, an endpoint of 09:30 means 09:30:00, not the end of that minute. Choose bounds that match the records you intend to include.

Select a date before entering a time. Clearing only the time sets that endpoint to midnight; clearing the date removes the endpoint. Hiding time discards the endpoint's time portion. Showing time again doesn't restore it; reset the field to reapply its defaults.

## Size, style, and accessibility

Use **X**, **Y**, **Width**, and **Height** to position and size the parent. Its default dimensions are 320 by 480. Use **BasePaletteColor** to override the theme palette.

Set **AccessibleLabel** to describe the records being filtered, such as `"Filter project requests"`. Use descriptive child labels, and provide a visible indication of the matching results in the results control.

## How to use this control

Use the following walkthrough to filter a small table without a data connection.

### Add fields and display results

1. Create or open a canvas app with [modern controls enabled](overview-modern-controls.md).
1. Insert a **Facet** control and rename it `Facet1`.
1. Set its **Items** property to the following formula:

   ```power-fx
   Table(
       {Title: "Alpha", Amount: 1.25, Enabled: false},
       {Title: "Beta", Amount: 2.5, Enabled: true},
       {Title: "Gamma", Amount: 10.75, Enabled: true}
   )
   ```

1. Open **Fields** and add **Enabled** and **Amount**. Studio selects Boolean and number editors from the columns' types. Use the Fields panel to reorder or remove fields.
1. In the tree view, rename the two children `EnabledField` and `AmountField`. Set **EnabledField.DefaultSelectedItems** to `Table({Value: true})`, **TrueLabel** to `"Yes"`, and **FalseLabel** to `"No"`. Leave the number defaults blank.
1. Add a gallery or [Data Grid](modern-control-data-grid.md). Set its **Items** property to `Facet1.FilteredItems` and configure it to display **Title** and **Amount**. A gallery label can use `ThisItem.Title`.
1. Preview the app. Beta and Gamma appear because the Boolean default selects true. Enter `3` in the Amount minimum input. Only Gamma remains. The Boolean option counts are **Yes: 1** and **No: 0**, because they respect the Amount filter but ignore the Boolean selection.
1. Select **Clear all**. All three records appear. Add a button with **OnSelect** set to `Reset(Facet1)` and select it to restore the Boolean default, showing Beta and Gamma.

For a local table, a label can show the matching-row count with `CountRows(Facet1.FilteredItems)`. Don't assume this scalar formula is supported for a query-backed output.

### Add a Choice filter

To try a text-valued Choice, replace the example's **Items** formula with the following table, then add **Category** through **Fields**:

```power-fx
Table(
    {Title: "Alpha", Amount: 1.25, Enabled: false, Category: {Value: "Hardware"}},
    {Title: "Beta", Amount: 2.5, Enabled: true, Category: {Value: "Software"}},
    {Title: "Gamma", Amount: 10.75, Enabled: true, Category: {Value: "Hardware"}}
)
```

Set the new field's **Searchable** to `true` and **SearchTextPlaceholder** to `"Find a category"`. Select Hardware to combine that choice with the Enabled and Amount filters. Searching for `"soft"` hides Hardware from the option list but doesn't deselect it. Clear the search to reveal the selection.

Set **DefaultSelectedItems** to `Table({Value: "Hardware"})` to make Hardware the field's default. Use **SelectedItems** to read the accepted choices. This record-choice field doesn't expose **ShowOptionCounts**.

### Add a date filter

When your table has a Date or DateTime column, add it through **Fields**. For a date-only display, set **ShowTime** to `false` and **Format** to `DatePickerFormat.Short`. Set **DefaultStartDate** and **DefaultEndDate** only if you want initial bounds.

For example, with **DateTimeZone** set to `DateTimeZone.Local`, `Date(2026, 12, 1)` and `Date(2026, 12, 7)` as the defaults include records from local midnight December 1 through local midnight December 7. They don't include the rest of December 7. Leave the end blank for an open-ended range, or choose an explicit endpoint appropriate to your data.

### Connect to a data source

Choose an input supported by your source and environment, as described in [Data sources and delegation](#data-sources-and-delegation). Set **Items**, configure supported fields, and bind the results control directly to **FilteredItems**. Don't copy the filtered output into another collection in **OnChange** just to display it.

For SharePoint and other sources without direct Facet delegation support, load a bounded set into a collection **before** binding Facet. This changes the input to local records; it doesn't add delegation.

### Use a bounded SharePoint collection

Use this workaround for a small, deliberately limited working set or a sample, not for searching an entire large list.

1. [Connect your app to a SharePoint list](../../connections/connection-sharepoint-online.md). The following example assumes the connected list is named `Requests`; replace it with your list's name.
1. Add a button and set its **OnSelect** property to the following formula:

   ```power-fx
   ClearCollect(
       colFacetRequests,
       FirstN('Requests', 100)
   )
   ```

1. Run the button, then set **Facet1.Items** to `colFacetRequests`. Use **Fields** to configure the supported columns in that collection. Reconfigure existing fields if the source schema changed.
1. Set a gallery or modern Data Grid's **Items** to `Facet1.FilteredItems`. Selections now filter only the records loaded into `colFacetRequests`.
1. Clearly label the results as a sample or loaded subset. For example, a label's **Text** can be `"SharePoint sample: " & CountRows(colFacetRequests) & " loaded records"`.
1. Run the loading button again when you need to replace the local snapshot with a fresh one. `ClearCollect` replaces the collection instead of appending the same records repeatedly.

> [!WARNING]
> `100` is an example working-set size, not a Facet limit or a guarantee of completeness. `FirstN` and `ClearCollect` aren't delegable when retrieving records from a data source. They don't page through a large SharePoint list, and increasing the requested number doesn't bypass the app's nondelegable data row limit. Filters, available options, and local counts describe only the records actually loaded.

If you first restrict the source with a connector-supported delegated filter, verify that the intended result set fits the local retrieval limit before collecting it. The collection step is still bounded. Don't use this workaround when the app must find every matching record in the full source.

## Data sources and delegation

Facet has two different input paths. A **local or materialized table** contains records already loaded into the app. A **query-backed table** retains a supported connected query so the results control can request pages. Supporting one path doesn't imply support for the other.

| Input | Current behavior | Results and counts |
| --- | --- | --- |
| Local table or collection. | Filters the records supplied to **Items**. A collection can contain records copied from a connected source, but it doesn't retain source delegation. | A gallery or Data Grid can display **FilteredItems**. Eligible option counts cover the supplied records only. |
| Native Dataverse table or supported fully delegated Dataverse expression. | Supports the query-backed path where Facet delegation is enabled. Availability is separate from availability of the Facet control. | Bind a modern Data Grid directly to **FilteredItems** for paging. Option counts have separate field and aggregate-query limits. |
| SharePoint list. | Direct delegated Facet filtering isn't supported. Some preview environments can automatically load small lists locally; this isn't delegation or guaranteed large-list support. | Use a bounded local collection when a partial or small working set is appropriate. Facet doesn't provide full-list paging or remote option counts for SharePoint. |
| SQL Server or another connector that supports Power Fx delegation. | General connector delegation doesn't make the source supported by Facet's current query-backed path. Non-Dataverse delegated inputs are rejected when that path is enabled. | A bounded local collection can be used if the connector supplies a usable table and supported field schema. Don't assume remote Facet filtering, paging, or counts are available. |

### SharePoint and other non-Dataverse sources

Behavior can differ across preview environments as Facet delegation becomes available. Without that support, a directly bound source can be materialized and appear to work for a small data set. With the query-backed path enabled, Facet explicitly rejects delegated sources other than native Dataverse, even if they contain few records.

For this reason, a successful test with a small SharePoint list doesn't establish support for direct delegated binding. Use an explicit collection for the supported local-input scenario rather than relying on automatic materialization. Disabling option counts or enabling paging on the grid doesn't remove the source restriction.

The app's [nondelegable data row limit](../../delegation-overview.md#nondelegable-limits) is 500 by default. Local filtering can miss matching records beyond the retrieved subset and can omit Choice options found only in those records. Raising the limit doesn't enable delegation, guarantee a complete list, or make an unsupported query valid. Facet doesn't retrieve rows omitted while a collection was populated.

### Dataverse query-backed results

Where Facet delegation is enabled, set **Items** to a native Dataverse table or a supported fully delegated `Filter`, `Sort`, or `SortByColumns` expression. Bind a **modern Data Grid's Items** directly to `Facet1.FilteredItems` so the grid can retrieve pages. Don't assume that an arbitrary Dataverse view, related-table expansion, reshaped table, or top-limited query is supported.

The query-backed path doesn't support a gallery, `CountRows`, `Collect`, chained Facet controls, or forwarding the output through variables, components, or named formulas. These restrictions don't apply to ordinary local tables. Apply supported filtering and ordering upstream in **Facet1.Items** instead of wrapping **FilteredItems** in downstream formulas. Grid-side search and sorting aren't available for query-backed Facet results.

Field support still depends on the source metadata. Query-backed Choice fields use native Dataverse Choice metadata; local SharePoint-style choice records aren't a substitute for it. Not every column offered by a connector is eligible for a Facet field. Configure fields through **Fields** rather than editing their internal bindings.

## YAML example

The following YAML defines a self-contained Facet with Boolean and number fields. It doesn't require a data connection. The Boolean default selects enabled records, so **FilteredItems** initially contains Beta and Gamma. The number field initially has no range filter.

```yaml
- Facet1:
    Control: ModernFacet@1.2.0
    Properties:
      Items: |-
        =Table(
            {Title: "Alpha", Amount: 1.25, Enabled: false},
            {Title: "Beta", Amount: 2.5, Enabled: true},
            {Title: "Gamma", Amount: 10.75, Enabled: true}
        )
      Heading: ="Filter requests"
      ShowClearButton: =true
      AccessibleLabel: ="Filter project requests"
      Width: =320
      Height: =480
      X: =20
      Y: =20
    Children:
      - EnabledField:
          Control: ModernFacetField@1.6.0
          Variant: Boolean
          Properties:
            FieldName: ="Enabled"
            Label: ="Enabled"
            DefaultSelectedItems: |-
              =Table({Value: true})
            TrueLabel: ="Yes"
            FalseLabel: ="No"
            ShowOptionCounts: =true
      - AmountField:
          Control: ModernFacetField@1.6.0
          Variant: Number
          Properties:
            FieldName: ="Amount"
            Label: ="Amount"
```

Bind a separate results control to `Facet1.FilteredItems`, as described in the walkthrough. The Facet itself displays filters, not the result records.

## Limitations

- Configure no more than five fields per Facet control.
- Direct delegated Facet queries currently support native Dataverse only, where enabled. SharePoint, SQL Server, and other delegated sources require an explicit bounded local collection for the local-input scenario. See [Data sources and delegation](#data-sources-and-delegation).
- Local filtering, available options, and counts cover only the records supplied through **Items**. A collection workaround doesn't guarantee full-source results or bypass the app's data row limit.
- Hiding a field doesn't remove its active filter. Clear the selection if it shouldn't restrict results.
- Fields don't expose independent **OnChange** or **DisplayMode** properties. Use the parent properties.
- Option counts aren't available for record-choice, multiple-choice, number, or date fields. Option counts aren't a total of the fully filtered result.
- Query-backed Dataverse row paging and option counts are separate operations. Counts can be unavailable even when result rows load successfully.
- Numeric endpoints use standard numeric precision, not arbitrary-precision decimal arithmetic.
- Earlier previews used **ShowCount** for field totals. That property was removed; update old formulas. **ShowOptionCounts** has different semantics and isn't a compatible field-total replacement.

## See also

- [Data Grid modern control](modern-control-data-grid.md).
- [Delegation overview](../../delegation-overview.md).
- [Connect to SharePoint](../../connections/connection-sharepoint-online.md).
- [Reset function](/power-platform/power-fx/reference/function-reset).
- [Modern controls overview](overview-modern-controls.md).
