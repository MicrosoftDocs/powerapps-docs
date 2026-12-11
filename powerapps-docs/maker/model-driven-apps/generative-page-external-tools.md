---
title: Create and edit generative pages with AI code generation tools
description: Learn how to use AI code generation tools like GitHub Copilot CLI to create and edit generative pages for model-driven apps in Power Apps.
author: jasongre
ms.author: jasongre
ms.reviewer: matp
ms.date: 12/10/2026
ms.topic: how-to
ms.service: powerapps
ms.subservice: mda-maker
search.audienceType:
- maker
- developer
ms.collection:
- bap-ai-copilot
applies_to:
- PowerApps
---
# Create and edit generative pages with AI code generation tools

This article describes how to use AI code generation tools, such as GitHub Copilot CLI, to create and edit generative pages for model-driven apps in Power Apps. By using this approach, you can integrate advanced code generation capabilities directly into your development workflow to create new generative pages or iterate on existing ones by using natural language instructions. Pages can use Microsoft Dataverse tables, Power Platform connectors (preview), and Dataverse custom APIs (preview).

> [!TIP]
> This approach is the recommended path for building generative pages. It works worldwide on public clouds and lets you build multiple pages with supporting Dataverse tables, Power Platform connector data sources (preview), or Dataverse custom APIs (preview) in a single run.

> [!IMPORTANT]
> For best results, use a general-purpose coding model or an advanced reasoning model. Lightweight models optimized primarily for speed, cost efficiency, or simple repetitive tasks aren't recommended because the skill performs multistep planning, tool use, code generation, and validation.

Using AI code generation tools with generative pages complements the UI-based experience in Power Apps ([make.powerapps.com](https://make.powerapps.com)). This code-first approach fits any maker or developer who prefers working with local development tools and CLI-based workflows.

> [!NOTE]
> To plan, build, or edit an entire model-driven app instead of individual generative pages, use the model app-builder skill. For more information, see [Build and edit model-driven apps with AI code generation tools](model-driven-app-external-tools.md).

## What you can do with code generation tools

- *Create one or more generative pages* in a single run from plain-language requirements
- *Create the supporting Microsoft Dataverse tables* your pages need, or reuse existing ones, including sample data for new tables
- (Preview) *Connect to data outside of Dataverse* by using Power Platform connectors
- (Preview) *Call server-side business logic* by using Dataverse custom APIs
- *Place artifacts into a new or existing app and solution*, including creating an app or solution on the fly
- *Update existing generative pages* by requesting changes or enhancements through your AI tool
- *Deploy directly* to your Power Apps environment using PAC CLI commands
- *Work locally* with your preferred IDE and development tools, with `npm install` and IntelliSense support for the generated code

### How it works

1. You describe what you want to build in natural language, for example, "Create a generative page dashboard showing top accounts by revenue."
2. A planner agent analyzes your request and proposes a plan. The plan might include one or more pages, the Dataverse tables, connector-backed data sources, or custom APIs the pages need, and the app and solution where the artifacts live. The planner then delegates to specialized agents to build what the plan describes. For example, a table builder and a page builder.
3. You review and adjust the plan before building. You can change the number of pages, swap or add data sources, target a different app, or place the artifacts in a different solution.
4. The agents generate production-ready TypeScript and React code for your page or pages, along with supporting files for local development.
5. The tool deploys the artifacts to your environment using [generative page PAC CLI commands](/power-platform/developer/cli/reference/model), and optionally runs a verify-in-browser step that exercises the page with generated tests.
6. Your generative page appears in your model-driven app.

## Prerequisites

Before you start, ensure you have the required software and permissions described here.

### Software requirements

| Component | Minimum version | More information |
|-----------|-----------------|------------------|
| Node.js | 18.0 or later | [Download Node.js](https://nodejs.org/) |
| Power Platform CLI (PAC CLI) | Latest | [Install PAC CLI](/power-platform/developer/cli/introduction?tabs=windows#install-microsoft-power-platform-cli) |
| GitHub Copilot CLI, Claude Code, or other code generation tool | Latest | [GitHub Copilot CLI](https://github.com/features/copilot/cli/) or [Claude Code](https://claude.ai/code) |

### Additional requirements

- A Power Platform environment with a model-driven app to deploy pages.
- An *authenticated PAC CLI session* connected to your target environment.
   - Go to [Authenticate Power Platform CLI](/power-platform/developer/cli/reference/auth) for more details on getting connected.
- For connector-backed pages (preview), an existing authenticated [Power Platform connection](../canvas-apps/add-manage-connections.md) for each connector you want to use. The agent can create a connection reference if needed.
- For pages that call a Dataverse custom API (preview), an existing supported custom API in the target environment. To implement server-side logic and expose it to a generative page, [create a Dataverse plug-in](../../developer/data-platform/tutorial-write-plug-in.md), and then [create a custom API using the Plug-in Registration Tool](../../developer/data-platform/create-custom-api-prt.md) and associate it with the plug-in type. For configuration details, see [Create and use custom APIs](../../developer/data-platform/custom-api.md).
- To export generative page telemetry to Azure Application Insights (preview), an administrator must [set up Application Insights data export for the environment](/power-platform/admin/set-up-export-application-insights) in the Power Platform admin center. The environment must meet the requirements for Application Insights data export.

> [!IMPORTANT]
> Connector support, Custom API support, and Application Insights telemetry for generative pages are preview features. Preview features aren't meant for production use and might have restricted functionality. Custom APIs run in the context of the signed-in user and are subject to Dataverse security.

> [!NOTE]
> This capability is available worldwide in public clouds.

### Install the plugin

Run the installer to set up all Power Platform plugins in either PowerShell or a Windows command window.

```powershell
iwr https://raw.githubusercontent.com/microsoft/power-platform-skills/main/scripts/install.js -OutFile install.js; node install.js; del install.js
```

```dos
curl -fsSL https://raw.githubusercontent.com/microsoft/power-platform-skills/main/scripts/install.js | node
```

The installer automatically:

- Detects available tools (GitHub Copilot CLI, Claude Code)
- Registers the plugin marketplace and installs all plugins  
- Enables auto-update so plugins stay current

After installation, restart your AI tool if needed.

### Install only the generative page plugin

To install only the generative page plugin for GitHub Copilot CLI or Claude Code:

1. Add the Power Platform Skills marketplace plugin: `/plugin marketplace add microsoft/power-platform-skills`
2. Install the Power Apps plugin: `/plugin install model-apps@power-platform-skills`

> [!NOTE]
> For Claude Code, you can install the plugin with different scopes, such as global, local, or user. Depending on the scope, you need to be in the correct directory for Claude Code to use the plugin. Go to [Extend Claude with skills](https://code.claude.com/docs/en/skills#share-skills).

Once installed, you can use the plugin by either:

- Running the `/genpage` command explicitly.
- Describing the page you want to create. The tool automatically detects and uses the plugin.

> [!TIP]
> Turn on auto-update to automatically receive updates to the marketplace and skills. Use the `/plugin` command, navigate to **Marketplaces**, choose the marketplace, and turn on auto-update.

### Using other AI code generation tools

For other AI code generation tools, ensure your tool has access to the generative page resources from the [Power Platform skills](https://github.com/microsoft/power-platform-skills/tree/main/plugins/model-apps) GitHub repository. The model-apps plugin folder includes component documentation, sample code, PAC CLI command reference, and workflow instructions necessary to create code adhering to generative page requirements, including how to create pages that support multiple languages and regions. Consult the repository [readme](https://github.com/microsoft/power-platform-skills/blob/main/plugins/model-apps/README.md) for information about accessing and using these resources with your preferred tool.

## Skills overview

The Power Apps plugin provides this skill for working with generative pages.

| Skill | Command | Description | 
|-------|-------------|---------| 
| Generative pages |  `/genpage` | Create code for generative pages (for creation or editing scenarios) |

This skill enables you to describe what you want to build and have the AI tool generate complete TypeScript and React code for your generative page, then deploy it directly to your Power Apps environment.

## Create a new generative page

Follow this workflow when building a new page or set of pages from scratch.

1. *Start a conversation with your AI tool.* Describe what you want to create. Be as specific or as open-ended as you want — the more vague the request, the more the agent fills in itself. You can also attach an image or other materials to guide visuals, theming, and layout. For example:
   - "Create a generative page dashboard showing our top 10 accounts by revenue using the Account table"
   - "Build two pages for managing my volunteer signups — one to browse open shifts and one to confirm a signup — using sample data"
   - "Make a generative page for displaying incident reports on a map using the Incident table"
   - "Create a page that shows documents from the Project files SharePoint list."
   - "Create an order review page with an Approve button that calls the `ApproveOrder` custom API."

1. **Choose create or edit if asked.** If the planner agent isn't sure whether you want a new page or to update an existing one, it asks. To follow this workflow, choose to create a new page. For editing, go to [Edit an existing generative page](#edit-an-existing-generative-page).

1. *Answer questions about what to build.* The planner might ask what kind of page you want, offer a few examples, and accept a custom description, such as what data to use, layout, what information to display, interactions, and so on. Be specific about business needs and data requirements, identify mobile requirements early, and mention any UI components or layout preferences. The planner might also ask clarifying questions such as whether to use Dataverse tables, Power Platform connectors, custom APIs, or hard-coded sample data, and whether to add the page to an existing app or create a new app.

1. *Review and adjust the plan.* The planner presents a plan that includes the page or pages it intends to build, the Dataverse tables, connector-backed data sources, or custom APIs to use, the app to host the page (new or existing), and the solution where the artifacts live. Iterate with the agent to adjust anything you want changed - for example, the number of pages, which tables or custom APIs are used, the target app, or the target solution. Confirm the plan when it matches your intent.

1. *Let the agents build and deploy.* The specialized agents generate the page or pages, supporting tables, connector or custom API bindings, and code, then deploy to your environment.

1. *Optionally verify in browser.* After the build, the agent might offer to run a verify-in-browser step that runs automatically generated Playwright tests against the page to confirm it loads and functions correctly. Use this to catch obvious issues before testing manually.

1. **Test and iterate.** Open your model-driven app in Power Apps and navigate to the new page. If you need to make changes, return to your AI tool and describe the updates in natural language.

> [!NOTE]
> You can change the name or position of the generative page in the sitemap at any time from the model-driven app designer.

### Use connector data (preview)

Connector support lets a generative page use data outside of Dataverse through the Power Platform connector ecosystem. All Power Platform connectors are supported.

To use connector data, describe the service and data that you want the page to use in your prompt. For example, ask the agent to create a page that displays documents from a SharePoint list. During planning, the agent:

1. Lists the connections and connection references available in the selected environment.
1. Asks you to select a connection. If the connection doesn't have a connection reference, the agent creates one.
1. Asks you to select the connector data, such as a dataset and table or a connector operation.
1. Adds the connector binding to the page and includes it when the page is deployed.

Review the connector data source in the plan before you approve the build. Test the generated page with the identities and permissions that your users will use.

### Use a custom API (preview)

Use a Dataverse custom API action or function when your page needs to explicitly run server-side business logic, such as approving an order, recalculating a price, or validating a transaction.

To use a custom API, describe the operation and when the page should call it in your prompt. For example, ask the agent to add an Approve button that calls the `ApproveOrder` custom API for the current order. During planning, the agent:

1. Lists the supported custom APIs available in the selected environment.
1. Asks you to select the custom API that the page should call.
1. Uses the custom API's request and response properties when it generates the page.
1. Adds the custom API binding to the page and includes it when the page is deployed.

Review the custom API and its inputs in the plan before you approve the build. Test the generated page with the identities and permissions that your users use.

### Monitor a generative page with Application Insights (preview)

Power Apps can automatically export operational telemetry for generative pages to Azure Application Insights. This capability works the same way for pages created with AI code generation tools and pages created in Power Apps (make.powerapps.com).

An administrator must first configure Application Insights data export for the environment in the Power Platform admin center. After the export is configured, Power Apps automatically reports supported operational telemetry from published generative pages. For these automatically collected signals, your prompt and generated page code don't need to initialize the Application Insights JavaScript SDK, include a connection string, or add telemetry calls.

Automatically exported telemetry includes:

- Completed page loads in the `pageViews` table.
- Unhandled page-rendering errors and promise rejections in the `exceptions` table.
- Supported `dataApi` operations in the `dependencies` table.
- Navigation attempts from a generative page in the `pageViews` table. These events don't confirm that the destination finished loading.

Both automatically collected telemetry and custom telemetry for generative pages are preview features.

For setup instructions, go to [Export data to Application Insights](/power-platform/admin/set-up-export-application-insights). For the model-driven app telemetry schema and query guidance, go to [Telemetry events for model-driven apps](/power-platform/admin/telemetry-events-model-driven-apps).

#### Add custom telemetry to a generative page (preview)

Use custom telemetry to measure business actions that aren't covered by automatically collected telemetry, such as completing a task, applying a filter, or finishing an approval. Describe what you want to measure and when to record it in your authoring prompt. Custom telemetry uses the environment's configured Application Insights export and is added only when you explicitly request it or add instrumentation to the page's code.

For example:

> Add telemetry to the Approve button. After the approval operation succeeds, record an event named ApprovalCompleted with outcome success and source approval-button. Don't include record contents, names, email addresses, or reviewer comments.

For setup, the complete walkthrough, code examples, queries, privacy guidance, and API details, see [Add custom telemetry to generative pages (preview)](../../developer/model-driven-apps/generative-page/custom-telemetry.md).

## Edit an existing generative page

Use this workflow to update a page that already exists in your environment.

1. Retrieve the existing page. In your AI code generation tool, request to retrieve the existing generative page by providing the page ID (GUID) or the page name in the sitemap and the app it's in. For example, "I want to update the Pet Adoption generative page from the Demo app."

1. Describe your updates. Tell the AI tool what changes you want to make. For example:
   - "Add a filter to show only active records"
   - "Change the layout to display cards in a grid instead of a list"
   - "Add a chart showing adoption trends over time"
   - "Update the form to include the new custom field for pet temperament"

1. Review, publish, test, and iterate. The AI tool generates updated TypeScript code based on your requested changes. Follow the same review, publish, and test process described in the "Create a new generative page" section. Continue iterating with natural language instructions until the page meets your requirements.

## Local development files

When the AI tool generates a page, it also writes two supporting files to your local workspace to make reviewing and iterating on the code easier:

- **`package.json`** &mdash; declares the runtime and development dependencies the generated page compiles against. Run `npm install` after generation to install these dependencies.
- **`genpage.d.ts`** &mdash; ambient TypeScript declarations for objects that aren't installed via npm, such as `dataApi` and `pageInput`.

With both files in place and `npm install` complete, your editor's IntelliSense, such as in VS Code, works against the generated code, so you can review or hand-edit the page without seeing red squiggles for unresolved types.

## Set up a page to accept input parameters

Generative pages can accept the input parameters `recordId`, `entityName`, and `data`, enabling them to receive contextual data when navigated to from other pages or code. When you instruct the AI tool to configure input parameters, it generates the appropriate initialization code so the page reads and uses those values when it loads.

Describe the parameters you want in your prompt:

- "Set up the page to accept an Account recordId and entityName. When the page loads, use these parameters to fetch and display the corresponding account details."
- "Configure this page to accept a data parameter containing a custom filter object. Use it to filter the displayed records when the page loads."

To navigate to the page and pass these parameters, see [Navigate to and from a generative page using Client API](../../developer/model-driven-apps/clientapi/navigate-to-generative-page-examples.md).

## Localization

When you create a generative page by using the Power Apps skill, localization is handled automatically. The agent detects all languages enabled in your environment and generates code so that the page works with all of those languages. The page respects each user's preferred language and regional formatting preferences for dates, numbers, and currency.

If you want to target a different set of languages than those enabled in your environment, you can ask the agent to adjust, for example:

> "Update this page to support English, French, and Spanish only."

> [!NOTE]
> The sitemap entry for a generative page isn't localized by default. To localize sitemap entries, update them separately in the app designer.

For more information, go to the [localization instructions](https://github.com/microsoft/power-platform-skills/blob/main/plugins/model-apps/references/genpage-rules-reference.md#localization) in the Power Platform Skills repository.

## Troubleshooting

### Page fails to load in Power Apps

If you navigate to your generative page and observe an error message or blank screen:

1. Open browser developer tools (F12 in most browsers).
2. Select the **Console** tab.
3. Copy the complete error message, including the stack trace.
4. Return to your AI code generation tool and paste the error with context:

   "I'm getting this error when opening the page: [paste error here]. Please fix the issue."

   The AI tool analyzes the error, identifies the root cause, and generates a fix.
5. Review the fix and ask the tool to republish the page.

### Reverting to a working version

If recent changes broke your page or made issues worse, you can ask the AI tool to roll back to a previous working version:

"The recent changes broke the page. Please revert to the last working version."

The AI tool then:

1. Identifies the changes that were made
1. Restores the previous working code
1. Redeploys the stable version

## Best practices

- Start simple. Begin with a basic version of your page and iterate to add complexity.
- Test frequently. Deploy and test your page after each significant change.
- Be specific. Provide detailed requirements to get better initial results.
- Use existing patterns. Reference similar pages or UI patterns when describing your requirements.
- Validate generated code. Always review the generated code to ensure it meets your organization's standards and compliance requirements.

> [!IMPORTANT]
> While AI code generation tools make a best-effort attempt to generate complete, production-ready code with accessibility and security best practices, you're ultimately responsible for validating the code. Ensure the generated code meets your organization's standards, policies, and compliance requirements.

## Limitations

The limitations for generative pages created with AI code generation tools are the same as those for generative pages created in the Power Apps maker portal:

- Supported data sources are Dataverse tables and (preview) Power Platform connectors.
- Custom API actions and functions are supported in preview. Custom APIs that use the **EntityCollection** binding type or **Entity** parameters aren't supported.
- Collaboration isn't supported—ensure only one maker is working on a generative page at a time.
- Only these data types are supported: Choice, Currency, Customer, Date and Time, Date Only, Decimal Number, Floating Point Number, Image, Lookup, Multiline Text, Status, Status Reason, Text, Whole Number, Yes/No, Unique Identifier.

## Related content

- [Generate a page using natural language with model-driven apps](/power-apps/maker/model-driven-apps/generative-pages)
- [Navigate to and from a generative page using Client API](../../developer/model-driven-apps/clientapi/navigate-to-generative-page-examples.md)
- [dataApi object methods for generative pages](/power-apps/developer/model-driven-apps/generative-page/data-api/)
- [Power Platform CLI reference](/power-platform/developer/cli/reference/index)
