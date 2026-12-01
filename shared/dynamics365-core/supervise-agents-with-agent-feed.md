[!INCLUDE [preview-banner](~/../shared-content/shared/preview-includes/preview-banner.md)]

> [!IMPORTANT]
>
> Starting May 01, 2026, agent feed will support those agents only that use the Power Apps MCP server to create tasks. Make sure that your agents are properly onboarded to the [Power Apps MCP server](/power-apps/maker/model-driven-apps/power-apps-mcp-server) by this date to continue using the agent feed. If your agents don't use the Power Apps MCP server, the agent feed won't appear in your model-driven app.

Agent feed enables human-agent collaboration in apps by surfacing agent-generated, actionable tasks that users can review, validate, and complete. By using agent feed, apps act as a collaboration surface where users supervise and interact with agent work through a unified, task-based feed.

## Prerequisite

The agent feed shows when at least one agent uses the [Power Apps MCP server](/power-apps/maker/model-driven-apps/power-apps-mcp-server) and is supervised in the app. Learn how to [Add agents to an app](/power-apps/maker/model-driven-apps/add-agents-to-app).

> [!IMPORTANT]
>
> - This is a preview feature.
> - Preview features aren't meant for production use and might have restricted functionality. These features are subject to [supplemental terms of use](https://go.microsoft.com/fwlink/?linkid=2216214), and are available before an official release so that customers can get early access and provide feedback.
> - This feature is being gradually rolled out across regions and might not be available yet in your region.
> - This feature is only available in English language and replaces older Microsoft Copilot Studio activity-based agent feed version.

> [!NOTE]
> Currently, all users who have access to the Agent Task table can see agent feed items in apps. To prevent unintended exposure, don't configure agents to log tasks targeted at specific users.

## Use agent feed to supervise agents

The enhanced agent feed is powered by the autonomous  agents using [Power Apps MCP server](/power-apps/maker/model-driven-apps/power-apps-mcp-server). Power Apps MCP server tools enable following two core human‑agent collaboration patterns:
1. Autonomous Dataverse record creation and updates with human‑in‑the‑loop approval and review.
1. Agent requests for human assistance and logging tasks for human review.
In agent‑enabled apps, user focus shifts from doing the work to supervising and prioritizing agent‑driven work. Agents help with automations and organize work, ensuring business experts remain involved in decision-making and critical actions.

To allow users to view an agent's activity in the app, the agent must connect to [Power Apps MCP server](/power-apps/maker/model-driven-apps/power-apps-mcp-server). The agent feed appears at the top of the site map in an app.
   :::image type="content" source="/power-apps/user/media/agent-supervision/agent-feed-sitemap.png" alt-text="Agent feed sitemap" lightbox="/power-apps/user/media/agent-supervision/agent-feed-sitemap.png":::

You can view the feed in the side pane or expand it to full screen.
   :::image type="content" source="/power-apps/user/media/agent-supervision/agent-feed-expand.png" alt-text="Agent feed expand" lightbox="/power-apps/user/media/agent-supervision/agent-feed-expand.png":::

The feed shows a list of agent tasks. Each item can include:

- Title of the task
- Description of the tasks with optional steps
- The agent's name and icon
- A timestamp of when the task was logged
- Links to one or more related Dataverse records or external resources
   :::image type="content" source="/power-apps/user/media/agent-supervision/agent-feed-card-map.png" alt-text="Agent feed card map" lightbox="/power-apps/user/media/agent-supervision/agent-feed-card-map.png":::

Activity is grouped into two sections:

- **Needs Attention**: Shows tasks that are waiting for your input or need your attention. These tasks are logged by using the `request_assistance` or `invoke_data_entry` MCP tools.
- **Completed**: Displays all other agent feed tasks, including tasks the user completed and tasks the agent completed that are logged for review by using the `log_for_review` MCP tool.

By default, each section loads 20 agent tasks and lazy loading is enabled as you scroll. The sections are sorted chronologically by the last modification date of each action.

You can filter the feed by agents. 
 :::image type="content" source="/power-apps/user/media/agent-supervision/agent-feed-filters.png" alt-text="Agent feed filters" lightbox="/power-apps/user/media/agent-supervision/agent-feed-filters.png":::

View the agent feed in a side pane to support multitasking or expand it to full screen for focused review.

Select an agent feed item to expand or collapse its details. You can keep multiple items expanded at the same time to compare related agent activity. Expanding an item doesn't open its related record.

## Take action on agent activity

Take these actions on tasks under the **needs attention** tab in agent feed:

- **Complete**: Move a task from the **needs attention** section to **Completed** after completing the task the agent couldn't finish. This action is available for the agent tasks logged by using the **request_assistance** mcp tool.

   :::image type="content" source="/power-apps/user/media/agent-supervision/agent-feed-mark-complete.png" alt-text="Agent feed mark as complete button":::

- **Accept and complete**: Move a data entry task from the **Needs attention** section to **Completed** after reviewing and accepting the data entry suggestions from **invoke_data_entry** mcp tool. The **Accept and complete** button is available inside the agent pane associated with the agent feed task.

   :::image type="content" source="/power-apps/user/media/agent-supervision/agent-feed-accept-complete.png" alt-text="Agent feed accept and complete button" lightbox="/power-apps/user/media/agent-supervision/agent-feed-accept-complete.png":::

- **Dismiss**: Remove a data entry task logged via  **invoke_data_entry** mcp tool from the **Needs attention** section if it's no longer relevant. The **Dismiss** button is available inside the agent pane associated with the agent feed task.
  
   :::image type="content" source="/power-apps/user/media/agent-supervision/agent-feed-dismiss.png" alt-text="Agent feed dismiss button" lightbox="/power-apps/user/media/agent-supervision/agent-feed-dismiss.png":::

> [!NOTE]
> You can perform all actions either from the main screen in the feed or from the details page of a specific action.

- **`log_for_review` tasks**: Tasks logged by using the `log_for_review` MCP tool don't have any actions for users. They're informational tasks completed autonomously by an agent and can be found in the **Completed** tab.

 :::image type="content" source="/power-apps/user/media/agent-supervision/agent-feed-request-review.png" alt-text="Agent feed request review tasks":::

## Open records and resources from an agent feed item

Agent feed tasks generated through the `request_assistance` or `log_for_review` MCP tools can include links to one or more related Dataverse records or external resources. Expand the item to review its details, and then select a related-record button or resource link to open it. Related content opens only when you select its dedicated control.

## Insights panel 
The default insights panel complements the agent feed by giving users a clear, aggregated view of how their agents and users collaborate over time. While the agent feed surfaces individual tasks and actions in the moment, the Insights chart provides a historical, high‑level representation of those interactions. This representation helps organizations understand the true patterns of human–agent collaboration, whether users step in to provide missing context, guide agents through a complex workflow, complete tasks directly, or monitor agent activity. By visualizing these trends over time, organizations gain transparency into how their agentic workflows actually operate in practice, strengthening trust, identifying friction points, and revealing opportunities to improve system reliability and user experience.

 :::image type="content" source="/power-apps/user/media/agent-supervision/agent-feed-insights.png" alt-text="Agent feed Insights" lightbox="/power-apps/user/media/agent-supervision/agent-feed-insights.png":::

The insights chart presents aggregated activity across the last 7, 14, or 30 days. It gives customers a time‑based snapshot of collaboration between agents and users. Activity is categorized into two groups:
- Tasks completed by agents
- Tasks completed by users
These at‑a‑glance aggregations offer a concise understanding of collaboration volume and balance over time. They help teams quickly assess how work is distributed across human and agent participants.

