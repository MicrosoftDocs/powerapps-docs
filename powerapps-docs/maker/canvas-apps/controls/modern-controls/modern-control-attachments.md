---
title: Attachments modern control in canvas apps - Power Apps
description: Add, save, email, and automate file attachments in canvas apps with the generally available modern Attachments control, inside or outside a form.
author: yogeshgupta698
ms.topic: reference
ms.custom: canvas
ms.date: 11/30/2026
ms.subservice: canvas-maker
ms.author: yogupt
ms.reviewer: joshuapa
ai-usage: ai-generated
search.audienceType:
  - maker
reviewer: joshuapartlow
---

# Attachments modern control in canvas apps

The modern **Attachments** control is generally available. It lets users add, download, and remove files associated with a record, or select files for use outside a form. Use it to collect supporting documents for a request, attach receipts to an expense, send email attachments, or pass a file to a Power Automate flow.

## Modern and classic attachments

Unlike the [classic Attachments control](../control-attachments.md), the modern control can work outside a form. You can pass its **Attachments** output directly to **Patch**. Inside a form, use **SubmitForm** to save the record and its attachments.

The modern control provides:

- A file picker and a web drag-and-drop area for adding files.
- File-count, file-size, and file-type restrictions for new attachments.
- Indicators that distinguish saved files, unsaved additions, and files marked for removal.
- File-type icons and styling that follows the app's modern theme.
- Per-file events for responding to additions and removals.

> [!IMPORTANT]
> Adding a file to the control stages it in the app. It doesn't save or send the file. Save record attachment changes with **Patch** or **SubmitForm**, or pass newly selected files to a connector or flow as shown in the examples.

## Key properties

Use these properties to bind the control and configure file selection.

| Property | Description |
| --- | --- |
| **Items** | The files to display. Bind to a record's attachment table for SharePoint or Dataverse attachments. For a standalone upload to a Dataverse file column, see [Dataverse file column](#dataverse-file-column). |
| **MaxAttachments** | The maximum number of attachments the control accepts. This limit is separate from the size limit for each file. |
| **MaxAttachmentSize** | The maximum size of each new attachment, in MB. The data source can also enforce its own limits. |
| **AcceptedFileTypes** | A single-column table of accepted file extensions, such as `[".pdf", ".docx"]`. It doesn't invalidate existing saved attachments. |
| **DisplayMode** | **Edit** allows additions and removals. **View** hides the drop area and upload actions and displays existing files for download. **Disabled** prevents interaction. |
| **DropZoneVisibility** | Controls when the drop zone appears. The default is `DropZoneVisibility.Auto`. See [Drop zone behavior](#drop-zone-behavior) for the four modes. |
| **ShowFooter** | Shows the attachment count, unsaved count, and **Attach file** action in the footer. The default is `true`. The action is available only in **Edit** mode and is disabled when the attachment limit is reached. |
| **AccessibleLabel** | A screen-reader label that describes the purpose of the attachments, such as `"Supporting documents for this request"`. |
| **BasePaletteColor** | The base color used for the control's palette. |

File-type restrictions guide file selection; they don't replace data-source validation or your organization's file-security policies.

## Drop zone behavior

Set **DropZoneVisibility** to choose how users see the drop zone on the web. These modes apply only when **DisplayMode** is **Edit**. In **View** or **Disabled** mode, the control doesn't show an inline drop zone or an overlay, regardless of this setting.

| Value | Behavior |
| --- | --- |
| `DropZoneVisibility.Hidden` | Never shows the drop zone, including during a file drag. Users can still select **Attach file** when **ShowFooter** is `true`. |
| `DropZoneVisibility.Visible` | Keeps the inline drop zone visible regardless of the available height. |
| `DropZoneVisibility.Auto` | The default. When **ShowFooter** is `true`, shows the inline drop zone if there's also room for at least three standard-height file rows after accounting for the footer and vertical padding. Otherwise, shows an overlay only while files are dragged over the control. When **ShowFooter** is `false`, keeps the inline drop zone visible regardless of the available height. |
| `DropZoneVisibility.Hover` | Shows an overlay only while files are dragged over the control. Moving the pointer over the control without dragging files doesn't show it. |

The overlay covers the control inside its padding without changing the file list or footer layout. It disappears when the files leave the control or when a drop or drag end occurs within it. Drop files onto the drop zone to add them.

The visibility setting doesn't bypass **MaxAttachments**, **MaxAttachmentSize**, or **AcceptedFileTypes**. When the attachment limit is reached, the drop zone can't accept more files.

To show the drop zone only during a file drag, set **DropZoneVisibility** to:

```power-fx
DropZoneVisibility.Hover
```

Keep **ShowFooter** set to `true` to provide the **Attach file** action when the drop zone is hidden. If you set **ShowFooter** to `false` with **Hidden** or **Hover**, users don't have a visible file-picker action when no file drag is in progress. On mobile, use the device's file picker rather than drag and drop.

## Events and outputs

Use events to respond to user actions and outputs to save changes or show status.

| Property | Description |
| --- | --- |
| **Attachments** | The attachment table to save to the record's attachment column. Pass this output directly to **Patch** for attachment columns. For a Dataverse file column, build a single record with **FileName** and **Value** from the selected file, as shown in [Dataverse file column](#dataverse-file-column). To read content references from the output, see [Get file content](#get-file-content). |
| **AttachmentsCount** | The current attachment count, excluding files marked for removal. |
| **IsUploading** | Whether files are being added to the control's in-memory state. This value isn't confirmation that **Patch**, **SubmitForm**, a connector, or a flow has saved or sent the files. |
| **LastAddedFile** | The most recently added attachment record. Read its **Value** field for the file-content reference and **DisplayName** for the file name. |
| **LastRemovedFile** | The most recently removed attachment record. |
| **LastSelectedFile** | The most recently selected attachment record. Read its **Value** field for the file-content reference and **DisplayName** for the file name. |
| **LastError** | The most recent control error, with **Kind**, **Message**, and **Source** fields. |
| **OnAddFile** | Actions to run for each added file. Adding multiple files triggers this event once per file, not once per batch. |
| **OnRemoveFile** | Actions to run when a user removes an attachment. |
| **OnUndoRemoveFile** | Actions to run when a user restores an attachment marked for removal. |
| **OnSelect** | Actions to run when a user selects a file. The control also downloads or opens the file. |
| **OnError** | Actions to run when adding or downloading a file fails, such as when the file exceeds a configured limit. Handle data-source save failures separately. |

### Attachment record fields

Starting with control version 1.5.0, **Attachments** has a stable table schema, and **LastAddedFile**, **LastRemovedFile**, and **LastSelectedFile** have the same record schema. These fields are available in Power Fx even when **Items** is `Blank()` or an empty table.

| Field | Type | Description |
| --- | --- | --- |
| **Id** | Text | The attachment identifier. |
| **DisplayName** | Text | The file name to display or pass to a connector's file-name parameter. |
| **AbsoluteUri** | Hyperlink | The data-source URI for a saved attachment, when available. A newly selected, unsaved file doesn't have a data-source URI. |
| **Value** | Hyperlink | The file-content reference. For newly selected files, pass this value to a connector's binary-content parameter, as shown in the email and flow examples. It isn't a separate **ContentBytes** field on the control. |

The **OnAddFile**, **OnRemoveFile**, **OnUndoRemoveFile**, and **OnSelect** events also expose a scoped **File** record with these fields. For example, set **OnAddFile** to `Notify("Added " & File.DisplayName, NotificationType.Information)` to identify each added file. The **File** parameter is available only inside its event formula.

Use **DisplayName**, not **Name**, when reading the modern control's output. Map **DisplayName** to **Name**, **FileName**, or **name** only when the destination requires that field name.

### Get file content

Read the **Value** field of an attachment record to pass its file content to a connector. For a standalone modern **Attachments** control named `Attachments1` with **Items** set to `Blank()`, use these expressions for newly selected files:

| Output | File-content expression | When to use it |
| --- | --- | --- |
| **Attachments** | `First(Attachments1.Attachments).Value` | Get the first file's content reference after checking that **Attachments** isn't empty. To process every file, iterate over the table as shown in [Send email with attachments](#send-email-with-attachments). |
| **LastAddedFile** | `Attachments1.LastAddedFile.Value` | Get the content reference for the most recently added file. |
| **LastSelectedFile** | `Attachments1.LastSelectedFile.Value` | Get the content reference for the file the user most recently selected in the control. |

Use the matching record's **DisplayName** field for its file name, such as `Attachments1.LastAddedFile.DisplayName`. Wait until **IsUploading** is `false` before processing the staged files. **LastAddedFile** and **LastSelectedFile** are blank until the corresponding action occurs and are cleared when the control resets or **Items** changes.

Inside **OnAddFile**, **OnRemoveFile**, **OnUndoRemoveFile**, or **OnSelect**, use the scoped `File.Value` and `File.DisplayName` to work with that event's file. Process an unsaved file before removing it: removal releases its local content, so don't use **LastRemovedFile.Value** to retrieve a removed unsaved file.

**Value** is a file-content reference, not a raw base64 text output. Pass it directly to the destination's binary-content parameter: **ContentBytes** for Outlook email attachments or **contentBytes** for a Power Apps (V2) flow's **File** input. The [email example](#send-email-with-attachments) and [flow example](#pass-an-attachment-to-a-power-automate-flow) show the required records.

> [!NOTE]
> A saved attachment's **Value** or **AbsoluteUri** can be a data-source URL rather than inline file content. Retrieve its content with the data source's connector, such as SharePoint **Get attachment content**, before sending or copying an existing saved attachment. Don't pass the URL as the file's bytes.

## Examples

The following examples cover Dataverse attachments, a Dataverse file column, SharePoint attachments, email, and Power Automate. They use the modern **Attachments** control version 1.5.0 or later. Before you begin, enable [modern controls and themes](overview-modern-controls.md) in your canvas app.

### Dataverse attachments

Use an edit form to manage multiple attachments on a Dataverse record. This example uses a table named `Projects` and a gallery named `ProjectsGallery`.

1. [Enable attachments on the Dataverse table](../../../data-platform/create-edit-entities-portal.md), add at least one record, and connect the table to your app. When you enable attachments, you can attach notes and files to records. This feature isn't the same as adding a file column.
2. Set the gallery's **Items** property to `Projects`. Add an **Edit form** named `ProjectForm`, set its **DataSource** to `Projects`, and set its **Item** to `ProjectsGallery.Selected`.
3. In the form's properties pane, select **Edit fields** > **Add field**, and add **Attachments**. Keep the generated data card's binding and update formulas.
4. Select the modern **Attachments** control in the data card. Set **MaxAttachments** to `5` and **MaxAttachmentSize** to `10`.
5. Add a **Save** button and set its **OnSelect** property to:

   ```power-fx
   SubmitForm(ProjectForm)
   ```

6. Set the **Save** button's **DisplayMode** to `If(IsBlank(ProjectsGallery.Selected), DisplayMode.Disabled, DisplayMode.Edit)`. Set the form's **OnSuccess** property to `Notify("Project saved.", NotificationType.Success)` and its **OnFailure** property to `Notify(ProjectForm.Error, NotificationType.Error)`.
7. Add a **Cancel** button with **OnSelect** set to `ResetForm(ProjectForm)` to discard unsaved form edits.
8. Run the app, select a project, add files, and select **Save**. Reopen the record to confirm the files were saved. To delete a saved attachment, remove it in the control and save the form again.

For more information, see [Form modern control](modern-control-form.md).

### Dataverse file column

A Dataverse file column stores one file per record. Unlike an attachment column, it accepts a single file record rather than the control's entire **Attachments** table.

This example uploads a file to an existing record without a form. It uses a Dataverse table named `'Project Documents'`, a file column named `'Document File'`, and a gallery named `DocumentsGallery`.

1. [Create a file column](../../../data-platform/types-of-fields.md#file-columns), add a record to the table, and connect the table to your app. Set the gallery's **Items** property to `'Project Documents'`.
2. Insert a modern **Attachments** control named `FileUpload1`. Set **Items** to `Blank()` so the control stages new uploads rather than displaying the saved file.
3. Set **MaxAttachments** to `1` and **MaxAttachmentSize** to `10`. Keep this size limit within the file column's configured maximum.
4. Add a **Save file** button and set its **OnSelect** property to:

   ```power-fx
   If(
       IsBlank(DocumentsGallery.Selected),
       Notify("Select a record before saving.", NotificationType.Warning),
       IsEmpty(FileUpload1.Attachments),
       Notify("Choose a file before saving.", NotificationType.Warning),
       IfError(
           Patch(
               'Project Documents',
               DocumentsGallery.Selected,
               {
                   'Document File': {
                       FileName: First(FileUpload1.Attachments).DisplayName,
                       Value: First(FileUpload1.Attachments).Value
                   }
               }
           ); true,
           Notify("File couldn't be saved. " & FirstError.Message, NotificationType.Error),
           Reset(FileUpload1);
           Notify("File saved.", NotificationType.Success)
       )
   )
   ```

5. Run the app, select a record, choose a file, and select **Save file**. Check the record's **Document File** column to confirm the upload.

The formula maps the selected file's **DisplayName** to **FileName** and its **Value** to the file content. Saving replaces any file already in that column. After a successful save, it clears the staged upload. Clearing the upload control doesn't delete a file already stored in the column.

### SharePoint attachments

Use the control's **Attachments** output to update a SharePoint list item's attachments directly with **Patch**, without an intermediary form.

Connect your app to a SharePoint list with attachments enabled and at least one item. This example uses a list named `Requests` and a gallery named `RequestsGallery` whose **Items** property is `Requests`.

1. Insert the modern **Attachments** control and name it `Attachments1`.
2. Set its **Items** property to the selected record's attachments:

   ```power-fx
   RequestsGallery.Selected.Attachments
   ```

3. Set **MaxAttachments** to `5` and **MaxAttachmentSize** to `10`. These are example limits; choose values appropriate for your data source and business requirements.
4. Add a **Save attachments** button. Set its **OnSelect** property to:

   ```power-fx
   If(
       IsBlank(RequestsGallery.Selected),
       Notify("Select a request before saving.", NotificationType.Warning),
       IfError(
           Patch(
               Requests,
               RequestsGallery.Selected,
               {Attachments: Attachments1.Attachments}
           ); true,
           Notify("Attachments couldn't be saved. " & FirstError.Message, NotificationType.Error),
           Notify("Attachments saved.", NotificationType.Success)
       )
   )
   ```

5. Run the app, select an existing request, and add a file. The file appears as unsaved. Select **Save attachments**, then reopen the record to confirm that the file was saved.
6. Remove a saved file and save again. Reopen the record to confirm that the removal was saved.

Keep the selected record unchanged while the user has unsaved attachment edits. Before letting users navigate to another record, provide a way to save or discard those edits.

For **Patch** error handling, see [IfError, IsError, IsBlankOrError, and Error functions](/power-platform/power-fx/reference/function-iferror).

#### Example YAML

The following control definition uses the SharePoint connection and `RequestsGallery` from this example. It accepts PDF and Word files, limits uploads to five files of 10 MB each, and disables editing when no request is selected. Use the **Save attachments** button and preceding formula to persist changes; this YAML only defines the attachment control.

```yaml
- Attachments1:
    Control: ModernAttachments@1.5.0
    Properties:
      Items: =RequestsGallery.Selected.Attachments
      MaxAttachments: =5
      MaxAttachmentSize: =10
      AcceptedFileTypes: =[".pdf", ".docx"]
      DropZoneVisibility: =DropZoneVisibility.Auto
      ShowFooter: =true
      AccessibleLabel: ="Supporting documents for the selected request"
      DisplayMode: =If(IsBlank(RequestsGallery.Selected), DisplayMode.Disabled, DisplayMode.Edit)
      Width: =Min(Parent.Width, 480)
      Height: =300
      OnError: =Notify(Self.LastError.Message, NotificationType.Error)
```

### Send email with attachments

Use a standalone control to select new files and send them with the [Office 365 Outlook connector](../../connections/connection-office365-outlook.md). You don't need to save the files to SharePoint or Dataverse first.

1. Add an **Office 365 Outlook** connection to your app and sign in with an account that can send email.
2. Insert a modern **Attachments** control named `EmailAttachments`. Set **Items** to `Blank()`, **MaxAttachments** to `3`, and **MaxAttachmentSize** to `5`.
3. Add a **Send email** button. Set its **DisplayMode** to `If(EmailAttachments.IsUploading, DisplayMode.Disabled, DisplayMode.Edit)`.
4. Set the button's **OnSelect** property to the following formula. Replace `reviewer@contoso.com` with your test recipient's email address.

   ```power-fx
   If(
       IsEmpty(EmailAttachments.Attachments),
       Notify("Choose at least one file before sending.", NotificationType.Warning),
       IfError(
           Office365Outlook.SendEmailV2(
               "reviewer@contoso.com",
               "Documents for review",
               "Please review the attached files.",
               {
                   Attachments: ForAll(
                       EmailAttachments.Attachments As Attachment,
                       {
                           Name: Attachment.DisplayName,
                           ContentBytes: Attachment.Value
                       }
                   )
               }
           ); true,
           Notify("Email couldn't be sent. " & FirstError.Message, NotificationType.Error),
           Reset(EmailAttachments);
           Notify("Email sent.", NotificationType.Success)
       )
   )
   ```

5. Run the app, select a small test file, and select **Send email**. Open the received email and its attachment to confirm both the file name and content.

The formula maps each selected file to the **Name** and **ContentBytes** fields required by [Send an email (V2)](/connectors/office365/#send-an-email-v2). It clears the selection only after the connector call succeeds. If the call fails, it reports the error and keeps the selected files.

The example limits aren't service limits. The combined message size, including encoding overhead, must fit the connector and mailbox limits. Your organization's data policies also apply.

### Pass an attachment to a Power Automate flow

This example sends one newly selected file to a flow that creates a file in a SharePoint document library. A document library file is different from a list item attachment.

#### Create the flow

Create a flow named `SaveAttachment` in the same environment as your app. For more information, see [Use the Power Automate pane](../../working-with-flows.md).

1. Use the **Power Apps (V2)** trigger. Add one **File** input. This example assumes it's the first and only input, with the generated parameter name `file`.
2. Add the SharePoint **Create file** action. Select a **Site Address** and **Folder Path** that the flow's connection can write to.
3. For **File Name**, select the file-name dynamic content from the trigger. For **File Content**, select the file-content dynamic content from the trigger. Don't pass the file's URI as text in place of its content.
4. After **Create file**, add **Respond to a Power App or flow**. Add a **Yes/No** output named `saved` and set it to `true`. Keep the default run-after behavior so this response runs only when file creation succeeds.
5. Save the flow. Add it to the app from the **Power Automate** pane. If you change the inputs or response later, refresh the flow in that pane before updating the app's formula.

#### Call the flow from the app

Use a separate standalone control so this example doesn't include attachments already saved to a record.

1. Insert a modern **Attachments** control named `FlowAttachments`. Set **Items** to `Blank()`, **MaxAttachments** to `1`, and **MaxAttachmentSize** to `10`.
2. Add a **Save to SharePoint** button. Set its **DisplayMode** to `If(FlowAttachments.IsUploading, DisplayMode.Disabled, DisplayMode.Edit)`.
3. Set the button's **OnSelect** property to:

   ```power-fx
   If(
       IsEmpty(FlowAttachments.Attachments),
       Notify("Choose a file before starting the flow.", NotificationType.Warning),
       IfError(
           With(
               {
                   result: SaveAttachment.Run(
                       {
                           file: {
                               name: First(FlowAttachments.Attachments).DisplayName,
                               contentBytes: First(FlowAttachments.Attachments).Value
                           }
                       }
                   )
               },
               If(
                   result.saved,
                   Reset(FlowAttachments);
                   Notify("File saved to SharePoint.", NotificationType.Success),
                   Notify("The flow didn't confirm that the file was saved.", NotificationType.Error)
               )
           ),
           Notify("File couldn't be saved. " & FirstError.Message, NotificationType.Error)
       )
   )
   ```

4. Run the app, select a small test file, and select **Save to SharePoint**. Check the flow's run history, then open the file in the document library to confirm its name and content.

The **File** input accepts a record with **name** and **contentBytes** fields. Map the control's **DisplayName** to **name** and **Value** to **contentBytes**. Use the parameter names and argument order shown by your flow's **Run** function if your trigger differs from this example.

The formula clears the selection only after the flow confirms file creation. If the call fails or times out, check the flow's run history and destination before retrying; the file might already have been created. Configure the flow's connections, run-only permissions, and file limits for the app's users.

> [!NOTE]
> The email and flow examples use newly selected files with **Items** set to `Blank()`. For the output expressions and guidance on existing saved attachments, see [Get file content](#get-file-content).

## File limits, removal, and duplicate names

Explain these behaviors to your app's users:

| Action | Result |
| --- | --- |
| Add more files than the available attachment slots. | The control accepts files up to the limit and reports the files it couldn't add. Check the accepted files before saving. |
| Add a file that exceeds the size limit or doesn't match the accepted file types. | The control rejects the file and reports an error. |
| Remove a newly added, unsaved file. | The file is discarded from the staged additions. |
| Remove a saved file. | The file is marked for removal. Save the changes to delete it from the data source. |
| Add a file with the same name as an existing attachment. | The control adds a suffix to avoid a name collision. Don't treat a same-name upload as a replacement of the saved file. |

## Limitations

- Drag and drop is available on the web. On mobile, use the device's file picker.
- Mobile file availability and download behavior depend on the device and client. Validate downloads on your target devices; file-size metadata might not be available for every file.
- Dataverse file columns accept one file per record. Don't pass the entire **Attachments** table to a file column.
- Control limits don't override the data source's file-size restrictions or file-type policies.

## Related information

- [Classic Attachments control](../control-attachments.md).
- [Form modern control](modern-control-form.md).
- [Patch function](/power-platform/power-fx/reference/function-patch).
- [Use the Power Automate pane](../../working-with-flows.md).
- [Office 365 Outlook connector](../../connections/connection-office365-outlook.md).
- [Modern controls overview](overview-modern-controls.md).
