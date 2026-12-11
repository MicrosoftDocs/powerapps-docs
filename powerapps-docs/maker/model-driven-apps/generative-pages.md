---
title: Generate a page using natural language with model-driven apps in Power Apps
description: Learn how to use natural language to create an AI-generative page in a model-driven app.
author: jasongre
ms.subservice: mda-maker
ms.author: jasongre
ms.reviewer: matp
ms.date: 12/10/2026
ms.topic: how-to
applies_to:
  - PowerApps
search.audienceType:
  - maker
ms.collection:
  - bap-ai-copilot
---

# Generate a page using natural language

Use natural language to build a *generative page* that's created by using AI. Generative pages are an AI-driven experience designed to simplify, accelerate, and improve your app design process in model-driven apps. By interacting with the app agent, you create fully functional pages in your model-driven apps by describing what you need in natural language and specifying which Microsoft Dataverse tables, Power Platform connectors (preview), or Dataverse custom APIs (preview) to reference. You can even attach an image of what you'd like the page to look like.

After you describe the page, the system then processes your requirements and specifications and intelligently generates React code that covers both the front-end user experience by selecting the right components and determining the best layout, and the corresponding business logic. Through an interactive, conversational experience, you can refine the page design in real time, adjusting elements, layout, and functionality to perfectly match your vision.

## Choose how to build your generative page

Generative pages support two authoring experiences. Both produce the same kind of page. The difference is where you author and which AI model powers the generation.

### Recommended: AI code generation tools

Use AI code generation tools like GitHub Copilot CLI to create and edit generative pages from your local development environment. This approach is recommended because of the following benefits:

- **Access to the latest AI models.** Because the AI is provided by the tool you install, you always have access to the newest and most capable frontier models.
- **Available worldwide on public clouds** – not limited to specific regions.
- **Code-first workflow.** Work with TypeScript and React directly in your preferred IDE, with `npm install` and IntelliSense support for the generated code.
- **Build more in a single run.** One natural-language request can produce multiple pages, create the supporting Dataverse tables, and place everything in the right app and solution.

More information: [Create and edit generative pages with AI code generation tools](generative-page-external-tools.md)

### In-browser authoring in Power Apps

Create generative pages directly in the browser at [make.powerapps.com](https://make.powerapps.com) using a conversational UI experience. This experience is best for makers who prefer to stay in the Power Apps designer and don't need a local development setup. It's available in the United States, Great Britain, Australia, and Singapore.

Currently in preview, you can connect your GitHub account to access additional advanced AI models directly in the generative page designer. Using these models consumes GitHub AI Credits. See [Connect a GitHub account to use additional AI models (preview)](#connect-a-github-account-to-use-additional-ai-models-preview).

The rest of this article describes the in-browser experience.

## Prerequisites

- The Power Platform environment must be located in one of the following regions: United States, Great Britain, Australia, or Singapore.
- If your page uses a Power Platform connector (preview), [create and authenticate a connection](../canvas-apps/add-manage-connections.md). Then open **Solutions** > **Default Solution** and [create a connection reference](../data-platform/create-connection-reference.md) that uses the connection.
- If your page uses a Dataverse custom API (preview), [create a Dataverse plug-in](../../developer/data-platform/tutorial-write-plug-in.md). Then [create a custom API using the Plug-in Registration Tool](../../developer/data-platform/create-custom-api-prt.md) and associate it with the plug-in type. For configuration details, see [Create and use custom APIs](../../developer/data-platform/custom-api.md).
- To export generative page telemetry to Azure Application Insights (preview), an administrator must [set up Application Insights data export for the environment](/power-platform/admin/set-up-export-application-insights) in the Power Platform admin center. The environment must meet the requirements for Application Insights data export.

> [!IMPORTANT]
> Connector support, Custom API support, and Application Insights telemetry for generative pages are preview features. Preview features aren't meant for production use and might have restricted functionality. Custom APIs run in the context of the signed-in user and are subject to Dataverse security.

## Connect a GitHub account to use additional AI models (preview)

[!INCLUDE [cc-beta-prerelease-disclaimer](../../includes/cc-beta-prerelease-disclaimer.md)]

You can connect your GitHub account to access additional advanced AI models when creating and refining generative pages directly in the Power Apps designer. Using these models consumes GitHub AI Credits. This capability is in preview.

[!INCLUDE [cc-beta-prerelease-disclaimer](../../../shared/preview-includes/preview-note-pp.md)]

Before connecting your account, review the following information in the **Connect GitHub account** dialog:

> [!IMPORTANT]
> This feature uses your GitHub account, and GitHub will bill the account for this usage. Your prompts and application context will be sent to GitHub to be processed and stored under the GitHub terms applicable to your or your organization's GitHub account and either the [GitHub General Privacy Statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement) or [GitHub DPA](https://github.com/customer-terms/github-data-protection-agreement).

Select **Proceed** to continue connecting your account.

For information about credit usage and billing, see [GitHub Copilot billing](https://docs.github.com/en/copilot/reference/copilot-billing).

## Create a generative page in model-driven apps

1. Sign in to [Power Apps](https://make.powerapps.com).
1. Open a model-driven app for editing.
1. In the app designer, select **Add page** > **Generative page**.

   A dialog opens. To create a new page, select **Describe a page**. A full-page generative page experience opens.

   > [!NOTE]
   > The same dialog also lists existing generative pages in your environment that you can add to this app. By default the list is filtered to **Published** pages; switch the filter to **All** if you don't see the page you're looking for.
1. In the text box, type a description of the type of page you want to create. Include functional requirements and optionally any UX specifications. For example, you could enter *Build a page showing Account records as a gallery of cards using a modern look and feel. Include name, entityimage on the top, and website, email, phone number. Make the gallery scrollable by using data from the Account table*. If you want the page to support multiple languages, follow the guidance in [Localize a generative page](#localize-a-generative-page).

   > [!TIP]
   > Not sure where to start? The [Intelligent Apps Catalog](https://github.com/microsoft/apps-agents-workshop/tree/main/Inteligent%20Apps%20Templates/Intelligent%20Apps%20Catalog) includes a Prompt Catalog with pre-built prompt templates and reference images for common page patterns (galleries, Kanban boards, dashboards, and more) that you can use as a starting point.
1. Add data sources, custom APIs, and images as appropriate:
   - To use Dataverse data, select **Add data** > **Add table**. You can link up to six Dataverse tables. In the following screenshot, the account table is added.
   - To use data from a Power Platform connector (preview), select **Add data** > **Connectors**, select the prepared connection reference, and choose the connector data that the page should use. In your prompt, describe how you want the page to use the selected data.
   - To run server-side business logic implemented with a Dataverse plug-in, select **Add** > **Custom API** (preview), and then select the prepared custom API that you want the page to call. In your prompt, describe when the page should call the custom API, which values it should provide, and how it should use the response. For example, *Add an Approve button. When selected, call the ApproveOrder custom API for the current order and pass the reviewer's comment. Then show the returned status.*
   :::image type="content" source="media/generative-page/add-table-generative-page.png" alt-text="Add a table to the generative page" lightbox="media/generative-page/add-table-generative-page.png":::

1. Optionally upload one or more images to guide the UI of your generated page by selecting **Add data** > **Attach image**. This can be a rough napkin sketch or a higher resolution image. The image can represent the structure or layout of the entire page you want to create or it can be visuals for a certain section or component you want to mimic.

   > [!NOTE]
   > If you want the generated page to display a particular image, instead of attaching the image to the prompt, you can (1) include the image in a referenced Datatable table and have the agent retrieve the image from there, (2) host the image publicly and give the agent the URL, or (3) add the image as a web resource and give the agent the URL for the web resource.

1. Optionally enable or disable the **Include images** (preview) tool to allow the agent to utilize images from a curated, safe library of 25,000 stock images to support use cases like default/placeholder images, decorative backgrounds, static content blocks, and richer empty or error states.
   :::image type="content" source="media/generative-page/generative-page-include-image-tool.png" alt-text="Include image tool to add an image from a library of stock images":::
1. Optionally choose the AI model you want to use to generate the page.
    :::image type="content" source="media/generative-page/choose-model-generative-page.png" alt-text="Choose the AI model you want to use to generate your page" lightbox="media/generative-page/choose-model-generative-page.png":::

   > [!NOTE]
   > Connecting your GitHub account to access additional advanced models in the designer is a preview capability. Using these models consumes GitHub AI Credits. Before connecting, review the billing, terms, and privacy information in [Connect a GitHub account to use additional AI models (preview)](#connect-a-github-account-to-use-additional-ai-models-preview).

   > [!TIP]
   > For access to newer AI models through a local development workflow, use GitHub Copilot CLI or other supported external AI code generation tools with the `model-apps` plugin. This remains the recommended authoring approach. See [Create and edit generative pages with AI code generation tools](generative-page-external-tools.md).

1. When you're finished describing the page, select **Generate page**.

The agent begins a multistep build process that you can observe in real time:
- **Thought streaming**: The agent first outlines its interpretation of your prompt, listing requirements, assumptions, and an execution plan.
- **Code generation**: Next, it writes the underlying code for your page based on the plan.
- **Transpilation**: The generated code is then transpiled to ensure compatibility and proper rendering.
- **Final rendering**: Finally, the completed user experience is displayed.

If the user experience isn't displayed at the end of this process, you can view it by selecting the **Preview** tab.

:::image type="content" source="media/generative-page/generated-page-user-exp.png" alt-text="A generated page user experience":::

## View the generated code, iterate, and publish

After generating your page, you have several options to refine and finalize it:

1. **View and edit the generated code**
    Select the **Code** tab to view the code generated by the app agent.
    :::image type="content" source="media/generative-page/generative-page-view-code-iterate.png" alt-text="View generative page code and iterate on the design":::

    You can refine the output in two ways:

    -  Iteratively chat with the app agent to fix errors, adjust layout, or add functionality.
    -  Manually edit the code by selecting **Edit** on the Code tab. After making some edits, you can select **Save** to commit your changes as a new iteration, or **Cancel** to discard your changes.

   [Learn about the dataApi object methods used for data operations](../../developer/model-driven-apps/generative-page/data-api/index.md)

1. **Compare iterations**
    After completing two or more iterations with the agent, you can select **Compare** on the Code tab to view a code diff between the current and previous iteration.

   > [!NOTE]
   > This capability is currently only available starting with the second iteration in the current session.

1. **Attach a screenshot for quick reference**
    In the chat experience, select **Attach** > **Add screenshot** to include a screenshot of the current preview with your next interaction with the app agent. A screenshot is useful for helping to adjust the visuals of the page. You can alternatively attach other images to help refine the visuals of the entire page or a particular piece of the page.

1.  **Check for accessibility issues (new)**
    After each iteration of code generation, the **Accessibility assistant** at the bottom of the screen scans the generated code assessing it with respect to accessibility. You can see a high level status update directly on screen and can choose to open the detailed results in a panel. Select **Auto fix** to pass any violations directly to the agent for it to try to automatically resolve.

1. **Save and publish**
    In the command bar, select **Save** to avoid losing progress on your page.
    When you're satisfied with your page, select **Save and Publish** to publish all pending changes for the app, including any generative pages.

> [!IMPORTANT]
> While the agent makes a best-effort attempt to generate complete, production-ready code, including considerations for accessibility and security best practices, you're ultimately responsible for validating the code. Ensure the generated code meets your organization's standards and compliance requirements.

## Common tasks with generative pages

This section covers common scenarios and tasks when working with generative pages in your model-driven apps.

### Run server-side business logic with a custom API (preview)

Use a Dataverse custom API when your page needs to explicitly run server-side business logic, such as approving an order, recalculating a price, or validating a transaction. A custom API commonly uses a Dataverse plug-in to implement the operation.

This capability is different from a plug-in that runs automatically when a Dataverse row is created, updated, or deleted. Those plug-ins already run when a generative page performs the corresponding data operation and don't need to be added to the page. Add a custom API when the page needs to invoke a named operation at a specific time.

To use a custom API:

1. In the generative page designer, select **Add** > **Custom API**.
1. Select a custom API from the current environment. Generative pages support global and table-bound actions and functions.
1. In your prompt, describe what should trigger the operation, which input values to pass, and how the page should use the response. For example:

   ```
   Add an Approve button to the order details. When the user selects it, call `ApproveOrder` for the current order, pass the text from the reviewer comment field, and display the returned order status.
   ```

When a generative page is embedded on a model-driven app form, you can ask the agent to use the current record as the input for a table-bound custom API.

For information about creating custom APIs and implementing their logic with plug-ins, go to [Create and use custom APIs](../../developer/data-platform/custom-api.md).

### Monitor a generative page with Application Insights (preview)

When you configure Application Insights data export for the environment in the Power Platform admin center, Power Apps automatically exports supported operational telemetry for published generative pages. For these automatically collected signals, you don't need to add telemetry code, install the Application Insights JavaScript SDK, or provide a connection string to the page.

The following telemetry is collected automatically:

| Activity | Application Insights table | Details |
|---|---|---|
| Page load | `pageViews` | Records completed generative page loads with the page ID, page name, app, host type, load duration, and navigation origin. |
| Unhandled error | `exceptions` | Records unhandled page-rendering errors and unhandled promise rejections attributed to the generative page. |
| Data API operation | `dependencies` | Records the duration and result of supported `dataApi` operations, including create, update, delete, retrieve, and query operations. |
| Navigation | `pageViews` | Records navigation attempts from a generative page, including source and target information. A navigation event doesn't confirm that the destination finished loading. |

Both automatically collected telemetry and custom telemetry for generative pages are preview features.

For information about configuring the export, see [Export data to Application Insights](/power-platform/admin/set-up-export-application-insights). To learn how model-driven app telemetry is represented and queried, see [Telemetry events for model-driven apps](/power-platform/admin/telemetry-events-model-driven-apps).

#### Add custom telemetry to a generative page (preview)

Use custom telemetry to measure business actions that aren't covered by automatically collected telemetry, such as completing a task, applying a filter, or finishing an approval. Describe what you want to measure and when to record it in your authoring prompt. Custom telemetry uses the environment's configured Application Insights export and is added only when you explicitly request it or add instrumentation to the page's code.

For example:

> Add telemetry to the Approve button. After the approval operation succeeds, record an event named ApprovalCompleted with outcome success and source approval-button. Don't include record contents, names, email addresses, or reviewer comments.

For setup, the complete walkthrough, code examples, queries, privacy guidance, and API details, see [Add custom telemetry to generative pages (preview)](../../developer/model-driven-apps/generative-page/custom-telemetry.md).

### Set up a page to accept input parameters

Generative pages can accept the input parameters `recordId`, `entityName`, and `data` enabling them to receive contextual data when navigated to. To configure a page to accept parameters, describe what the page should accept in your prompt and the agent wires up the initialization code automatically. For example:

```
Set up the page to accept an account recordId. When the page loads, use these to fetch and display the corresponding account details.
```

```
Configure this page to accept a data parameter containing a custom filter object. Use it to filter the displayed records when the page loads.
```

### Embed a generative page in a form

You can add a generative page to a model-driven app form so that it appears within a section or tab. First, create and publish a generative page designed for the form and [set it up to accept the `recordId` input parameter](#set-up-a-page-to-accept-input-parameters).

To add the page to a form:

1. Open the form in the form designer.
1. In the left pane, select **Components**, and then expand **Display**.
1. Select **Generative page**.
1. Select the generative page that you want to embed.
1. Optionally, provide values for any additional static inputs that the page accepts.
1. Save and publish the form.

When a user opens a record, the form automatically passes the current record ID to the generative page as the `recordId` input. You don't need to configure a static value for `recordId`.

### Go to a generative page

You can navigate to a generative page programmatically using `Xrm.Navigation.navigateTo`, passing input parameters if the target page is set up to receive them. For examples and full API details, see [Navigate to and from a generative page using Client API](../../developer/model-driven-apps/clientapi/navigate-to-generative-page-examples.md).

### Use specific images in a page

Use one of these three approaches to use specific images in your generative pages.

#### Store images in a Dataverse table

Include the image in a Dataverse table that's referenced by your generative page, and instruct the agent to retrieve the image from there. When creating your page, tell the agent how to get the right image from your table. 

```
Build a product catalog page showing products from the Product table. Display the product image from the ProductImage column, along with the name, description, and price.
```

#### Host images externally and reference by URL

Host your images on an external server or content delivery network (CDN) and provide the agent with the URL to the image:

```
Display the company logo using this URL: https://example.com/images/logo.png at the top of the page.
```

#### Add images as web resources

Upload the image as a web resource in your solution and reference it by its web resource URL:

1. Add the image as a web resource in your solution.
1. Note the web resource name (for example, `new_/images/banner.png`).
1. Reference it in your prompt or code using the web resource URL format described here:

```
Use the banner image from web resource new_/images/banner.png as the page header background.
```

## Adding generative pages to solutions

Generative pages are solution-aware and can be added to a solution (via an app) to facilitate moving between environments. To add a generative page to a solution, do the following:

> [!IMPORTANT]
> If your generative page was created during the preview phase, you must load the generative page in the model app designer to initiate a one-time migration to the new solution-aware data model. When the page loads in the designer, you observe an "Upgrading your page" progress message. Don't close the window until migration completes.

1. Add the app containing your generative pages to a solution
    - In Power Apps, select **Solutions** on the left navigation pane, and open the desired solution.
    - Select **Add existing > App > Model-driven app**.
    - Select the app that contains the generative pages.
2. **Export the solution** (as managed or unmanaged)
    - Ensure the app sitemap is included in the solution. If not, it should be requested during dependency checks.
    - Generative pages (shown as **UX Agent Project** rows) are also requested based on their dependency on the sitemap.

> [!NOTE]
>
> Check these items if no generative pages are requested during dependency checks:
>
> - Pages created during preview will only appear if they've been migrated. Load them in the designer to trigger migration.
> - If the sitemap is included in the solution and your generative pages have been migrated, try making a minor change to the sitemap, such as reordering or renaming a page, republishing the app, and then trying the export again.

After export, you can import the app and generative pages into another environment. When opened in the designer in the target environment, only the first prompt and published code are available. The full agent conversation doesn't transfer with the page.

## Localize a generative page

To localize a generative page, ensure your prompt covers the follow items:

- Specify your languages. Tell the agent which languages you want the page to support, ideally language name and LCID.  
- Request translated text. Ask the agent to create a translation dictionary for all user-visible labels and text in the page for each language.
- Enable RTL support. If your environment includes an RTL language like Arabic or Hebrew, ask the agent to implement the appropriate right-to-left layout support.
- Use regional formatting. Ask the agent to format dates, numbers, and currency using each user's preferences from their Dataverse user settings, rather than using hardcoded formats or locale codes.

For detailed implementation guidance and code patterns, go to the [localization instructions](https://github.com/microsoft/power-platform-skills/blob/main/plugins/model-apps/references/genpage-rules-reference.md#localization) in the Power Platform Skills repository.

> [!NOTE]
> The sitemap entry for a generative page isn't localized by default. Sitemap localization needs to be handled separately in the app designer.

## Limitations

These are the current limitations of generative pages:

- You can link up to six Dataverse tables to a single page.
- Supported data sources are Dataverse tables and (preview) Power Platform connectors.
- Custom API actions and functions are supported in preview. Custom APIs that use the **EntityCollection** binding type or **Entity** parameters aren't supported.
- Your prompt can have a maximum of 50,000 characters.
- When you create generative pages through in Power Apps (make.powerapps.com), only US English is a supported prompting language.
- Collaboration isn't supported. Ensure only one maker is working on a generative page at a time to avoid unintended conflicts.
- Only these data types are supported:
    - Choice
    - Currency
    - Customer
    - Date and Time
    - Date Only
    - Decimal Number
    - Floating Point Number
    - Image
    - Lookup
    - Multiline Text
    - Status
    - Status Reason
    - Text
    - Whole Number
    - Yes/No
    - Unique Identifier

## Frequently asked questions

### Can I start designing my app in Plan Designer and then use generative pages?

Yes, while there's currently no direct integration between plans and generative pages, you can use plans to define your tables and apps, and then switch to the model-driven app designer to create any desired generative pages.

### Are there any additional fees or credits needed to use generative pages?

No, the maker experience for generative pages (and plans) don't require any additional AI or message credits.

### What kind of images work best for guiding the UI generation?

It depends on your goal. If you know exactly how you want the final page to look, clear and detailed sketches or wireframes (whether hand-drawn or digital) are most effective. If you only have a general concept and want the agent to fill in the details, quick whiteboard sketches or even napkin drawings can work well.

### Can I use generative pages with canvas apps or other app types?

No, generative pages are currently only supported in model-driven apps.

### Is there a way to reuse or clone a generative page across environments?

Yes, generative pages are solution-aware elements that can be moved across environments.  Only the last published version of the code and the first prompt are maintained with the solution; the full revision history remains on the original environment.

### Can I edit the generated code manually?

Yes. You can manually edit the generated code by selecting **Edit** on the **Code** tab. Your changes are saved as a new iteration. Select **Cancel** to cancel your edits if you choose not to keep them.

### Is the code generated by generative pages guaranteed to be production-ready and compliant with my organization's standards?

No. While the agent makes a best-effort attempt to produce high-quality, production-ready code with accessibility and security best practices in mind, it's your responsibility to validate the output. Always review the generated code to ensure it aligns with your organization's standards, policies, and compliance requirements.

### How do I give feedback on the feature?

The best way to give feedback on generative pages is to use the thumbs up/down buttons in the chat experience that are available after each iteration. We also strongly encourage you to select **Yes** on **Share relevant content samples and additional log files** so that we can debug or attempt to recreate any issues you encountered with the feature.

### What if I don't see generative pages enabled in my environment?

Confirm that your environment is in one of the supported regions for the Power Apps maker studio experience: United States, Great Britain, Australia, or Singapore. If your region isn't listed, you can still create and edit generative pages using AI code generation tools, which are available worldwide on public clouds. More information: [Create and edit generative pages with AI code generation tools](generative-page-external-tools.md)

## Related articles

- [Create and edit generative pages with AI code generation tools](generative-page-external-tools.md)
- [FAQ about generative pages in model-driven apps](../common/faq-generative-pages-model-driven.md)
- [Intelligent Apps Catalog (prompt templates for generative pages)](https://github.com/microsoft/apps-agents-workshop/tree/main/Inteligent%20Apps%20Templates/Intelligent%20Apps%20Catalog)
- [Legal terms](https://go.microsoft.com/fwlink/?linkid=2173149)
