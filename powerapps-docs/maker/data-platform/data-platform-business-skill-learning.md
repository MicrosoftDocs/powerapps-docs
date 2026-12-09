---
title: "Learn business skills from your system (preview)"
description: Use skill learning to suggest business skills from existing Power Platform business logic, then review and activate skills for Copilot and agents.
ms.date: 12/08/2026
ms.reviewer: matp
ms.topic: how-to
author: prithvi-khosla
ms.subservice: dataverse-maker
ms.author: pkhosla
ms.service: powerapps
ai-usage: ai-assisted
search.audienceType:
  - maker
ms.collection:
  - bap-ai-copilot
---
# Learn business skills from your system (preview)

[!INCLUDE [cc-beta-prerelease-disclaimer](../../includes/cc-beta-prerelease-disclaimer.md)]

Skill learning helps you create business skills from business logic already defined in your Power Platform environment. With **Learn from your system**, AI identifies reusable processes in existing artifacts and suggests natural-language instructions that Copilot and agents can follow. Instead of documenting each process from scratch, you review and refine the suggested skills.

Suggested skills aren't automatically activated. You decide which skills are ready for agents to use.

[!INCLUDE [cc-preview-features-definition](../../../shared/preview-includes/preview-note-pp.md)]

Learning from your system analyzes existing artifacts to identify the steps, rules, and conditions that describe a business process. These artifacts include Power Automate flows, business process flows, Microsoft Dataverse plug-ins, and Dataverse tables and schemas.

Learning can suggest new skills or changes to existing skills. Each suggestion explains why it was proposed and identifies the source artifacts it is based on. Review the suggestion, decide whether to accept it, and refine the content before activation.

For example, a flow might route a refund request for approval when the refund exceeds a policy threshold. A suggested skill can describe that approval rule for an agent handling refund requests. Check that the generated instructions preserve the threshold and required approval before using the skill.

A business skill is guidance, not executable code. It doesn't replace the original flow or plug-in, and the connected agent still needs the tools and permissions required to carry out the process. For more information, see [Business skills overview](data-platform-business-skill-overview.md).

## Prerequisites

Learning from your system is a usage-based billing feature that consumes Copilot Credits. For more information about billing and cost management, see [Usage-based billing and cost management for Copilot Credits](/copilot/plan/usage-based-billing-overview-copilot-credits).

- A Dataverse environment with **Work IQ** enabled by a Power Platform administrator. For more information, see [Manage participation in Business Applications in Work IQ](/power-platform/admin/business-applications-work-iq/manage-participation#environment-features-for-work-iq).
- An active spending policy that includes **Business Apps in Work IQ**, with sufficient Copilot Credits available for learning runs. Ask your Microsoft 365 billing administrator to configure the policy in the Microsoft 365 admin center. For setup instructions, see [Set up usage-based billing for Copilot Credits](/copilot/implement/usage-based-billing-copilot-credits-setup).
- Access to business skills in the environment. For the existing skill ownership and sharing model, see [Security and governance](data-platform-business-skill-overview.md#security-and-governance).
- Existing business logic in supported source artifacts for learning to analyze.
- To test an activated skill, access to Copilot or a connected agent with the tools and data permissions required by the skill. For setup guidance, see [Use business skills](data-platform-business-skills.md#use-business-skills).

## Set up learning

1. Sign in to [Power Apps](https://make.powerapps.com) and select your environment.
1. In the left navigation pane, select **More**, and then select **Business skills**.
1. Select **Set up learning** on the command bar, or select the **Let your system learn** card.
1. In the **Let your system learn** pane, select the **Learn from your system** checkbox.
1. Select **Save**.

Learning from your system runs every two weeks. To start the first run without waiting for the scheduled run, select **Start run** under **Learning on system data**.

After learning starts, the pane shows **Last run** and **Next run** under **Learning runs on system data**.

## Review and accept suggestions

The **Suggestions** section on the **Business skills** page displays cards for suggested skills and changes.

1. On a suggestion card, select **Review skill** for a new skill or **Review changes** for an existing skill.
1. Expand the explanation in the review section at the top of the editor. **Why was this suggested** explains the suggestion and shows the artifacts it is based on.
1. Review its name and description. Make sure they explain the process and when an agent should use it.
1. Compare the instructions and supporting resources with the source artifacts. Check the sequence of actions, decision rules, approval requirements, and Dataverse tables and columns.
1. Select **Accept** for a new skill or **Accept changes** for changes to an existing skill. You must accept or reject the suggestions before saving.
1. After accepting, edit the content as needed to address missing context or incorrect assumptions. Include the tools the agent needs and explain when it should ask a person for input.
1. Select **Save** to keep working without activating your changes, or continue to [activate, test, and share the skill](#activate-test-and-share-a-skill).

Accepting a suggestion doesn't activate it. A newly accepted skill is **Inactive** until you select **Save and activate**. For an existing skill, saved changes don't replace the active version until you activate them.

AI-generated instructions can be incomplete or incorrect. Check them against the process your organization intends agents to follow, not only against the source artifact. An existing automation might contain outdated rules or rely on context that isn't captured in the suggestion.

If you don't want a suggested new skill, select **Reject** and confirm the rejection. Rejecting a suggested new skill deletes it.

## Activate, test, and share a skill

After you finish reviewing the suggestion, review who has access to the skill. Then use the business skill editor to [save and activate the skill](data-platform-business-skills.md#save-and-activate-a-business-skill). Activation makes the skill available to agents that have access to it.

Test the active skill with a representative request in the intended Copilot or agent experience. Verify that the agent retrieves the correct skill, follows its decision rules, and produces the expected result. Include cases that require approval, have missing information, or encounter insufficient permissions. For a repeatable test procedure, see [Test and troubleshoot skill use](data-platform-business-skills.md#test-and-troubleshoot-skill-use).

When you're satisfied with the results, [share the skill](data-platform-business-skills.md#share-a-business-skill) with the appropriate users, groups, or security roles. Sharing the skill doesn't grant access to the underlying business data or provide the agent with missing tools.

## Considerations

- A generated skill is a starting point for review, not a guarantee that an agent can successfully complete the process.
- Review generated instructions and resources for information that shouldn't be shared with the skill's intended audience.

## Troubleshoot learning runs

If a learning run fails, open **Set up learning** and check the message about the last run.

| Message | Action |
|---|---|
| **Billing setup required** | Contact your Microsoft 365 billing administrator to add Business Apps in Work IQ to a spending policy. |
| **Insufficient Copilot Credits available** | Contact your Microsoft 365 billing administrator to increase the credit limit. |

## Related content

- [Business skills overview](data-platform-business-skill-overview.md)
- [Create and use business skills](data-platform-business-skills.md)
