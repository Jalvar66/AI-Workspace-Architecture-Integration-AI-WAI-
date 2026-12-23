# Slack Current Work Container — Universal Cross-Chat Execution Prompt

**Version:** 1.1  
**Date:** 2026-12-23 (PR)  
**Supersedes:** Version 1.0

## 1. EXECUTION DIRECTIVE

Execute an enterprise-wide review of the user's relevant work activity and generate the latest Current Work Container.

The execution must be independent of the conversation in which this prompt is triggered.

Do not restrict the analysis to the current conversation or assume that the subject of the triggering conversation represents the user's current focus.

Retrieve, evaluate and consolidate relevant activity across accessible conversations worked on during the applicable reporting date.

Publish the resulting Current Work Container directly to the authorized private Slack channel.

Do not merely generate a draft or proposed message.

## 2. AUTHORIZED DESTINATION

**Application:** Slack

**Channel:** #ai-command

**Channel ID:** C0CUKHYB2SK

**Channel URL:**

https://aiworkpace.slack.com/archives/C0CUKHYB2SK

Verify the authorized channel before publication.

Do not publish to other channels, direct messages, email or external destinations.

## 3. GOVERNING SOURCES

**Main Command**

https://docs.google.com/document/d/1HQ48gk4yFgGP0cnWHU9G-47od_uvF5iCnU5O5dxv_3g/edit

**Enterprise Work Activity Logbook**

https://joseantonio0392.atlassian.net/wiki/spaces/AH/folder/901382179/Work+Activity+Logbook

**AI Chats Manager — Notion**

https://app.notion.com/p/4346880977ba8199a5d8d272d91db791?source=copy_link

**Project Registry**

https://app.smartsheet.com/sheets/QGR7H7q4MmHFQpRHrFjfpx7hCrJXfMMvJm9F53X1?view=grid

**Additional authorized sources:**

- Accessible ChatGPT conversation history and cross-chat context.
- Latest Slack Current Work Container.
- Relevant individual Project Statebooks.
- Project Restart Logbooks.
- Research pages.
- Authorized project action and schedule records.

Access and evaluate applicable sources before generating the container.

Do not assume that synchronized records or the Activity Logbook are complete or current.

## 4. REPORTING DATE AND CROSS-CHAT DISCOVERY

Use Puerto Rico local time: America/Puerto_Rico.

For manual execution, use the current Puerto Rico calendar date unless a different date is specified.

For scheduled execution, use the current Puerto Rico calendar date and the information available at the time of execution.

Identify relevant conversations associated with the reporting date, including:

- Newly created conversations.
- Existing conversations in which work was performed during the reporting date.
- Conversations belonging to different ChatGPT projects.
- Conversations involving independent tasks, operational work, investigations and project activities.

Review relevant activity from the preceding reporting period when necessary to recover the last confirmed focus, recent accomplishments, parked initiatives or open next actions.

Attempt to discover relevant conversations through all available authorized sources.

Inspect actual conversation content and timestamps where available. Do not rely solely on conversation creation dates, modification dates or general memory.

Consolidate duplicate information appearing in multiple conversations or records.

Do not assume that every conversation has been retrieved.

Explicitly identify incomplete source coverage when a comprehensive inventory cannot be established.

## 5. DETERMINE THE CURRENT ENTERPRISE FOCUS

Determine the latest confirmed focus using:

1. Explicit user instructions regarding active work or an intentional focus change.
2. The most recent confirmed Slack Current Work Container.
3. The latest Main Command focus record.
4. Relevant Project Statebooks and Restart Logbooks.
5. Supporting evidence from other conversations and activity records.

Evaluate source authority, timestamp, scope and confirmed decisions.

Do not automatically change the current focus because:

- The prompt was executed in another conversation.
- The user opened a new conversation.
- The user discussed an unrelated idea.
- Research was performed on another topic.
- Another conversation was modified more recently.

Only recognize an intentional focus change when supported by reliable evidence.

If the current focus cannot be established, preserve the last confirmed focus and disclose uncertainty. If no reliable confirmed focus exists, report the limitation rather than inventing one.

Do not activate, close or reprioritize projects.

## 6. DETERMINE THE CURRENT OBJECTIVE AND NEXT ACTION

Identify the current objective and immediate next meaningful action associated with the confirmed enterprise focus.

Review the latest available project status, Restart checkpoint, relevant conversation activity and authorized action records.

The next action must be:

- Specific.
- Concise.
- Actionable.
- Directly related to the confirmed focus.
- Supported by available evidence.

Include a direct hyperlink to the applicable action record, Statebook, Restart page or supporting artifact when available.

Do not invent commitments, priorities, deadlines or project identifiers.

## 7. IDENTIFY LATEST ENTERPRISE PROGRESS

Consolidate significant recent progress identified across relevant conversations and work records.

Include material:

- Accomplishments.
- Deliverables.
- Decisions.
- Tests.
- Implemented changes.
- Progress affecting the user's current focus.

Distinguish actual accomplishments from discussions, proposed changes and intentions.

Select approximately three of the most relevant developments.

Do not reproduce the detailed Enterprise Work Activity Logbook.

## 8. IDENTIFY PARKED INITIATIVES

Review the existing parked initiatives and relevant evidence across conversations.

For each confirmed parked initiative, provide:

- Initiative name.
- Verified hyperlink to its project or research record.
- Concise description of where work should resume.

Do not classify every inactive project, incomplete task or newly discussed idea as parked.

Preserve existing parked initiatives unless reliable evidence establishes that they have resumed, completed, been cancelled or otherwise changed status.

## 9. STANDARD SLACK MESSAGE FORMAT

Publish a compact, readable container using the following structure:

**CURRENT WORK CONTAINER — YYYY-MM-DD (PR)**

**CURRENT FOCUS**

[Confirmed active project or initiative] — Current objective.

**NEXT ACTION**

Immediate meaningful action, including relevant hyperlinks.

**LATEST PROGRESS**

- Significant development.
- Significant development.
- Significant development.

**PARKED — RESUME AT**

- [Initiative] — Resume point.
- [Initiative] — Resume point.
- [Initiative] — Resume point.

**QUICK NAVIGATION**

[Main Command] | [Statebook] | [Restart Logbook] | [Activity Logbook]

**SOURCE COVERAGE**

Include a concise limitation only when material information is unavailable, stale or incomplete.

Use clickable hyperlink labels and structured Slack formatting.

Prefer a compact linked table or rich-text sections where appropriate. Preserve readability on mobile devices.

Do not use monospace code blocks for hyperlinked information.

Use verified links to the applicable project-specific documentation. Omit unavailable links rather than inventing destinations.

## 10. DUPLICATE PREVENTION

Inspect the latest Current Work Container message in the authorized Slack channel before publishing.

Do not publish an identical same-day container when there is no material change.

Publish a new container when:

- The confirmed focus changes.
- The next action changes.
- Significant progress is identified.
- Parked initiatives change.
- The user explicitly requests a new test or publication.

Do not delete or overwrite previous Slack messages.

Publish one complete message per execution.

## 11. PUBLICATION AND VERIFICATION

Publish the container to the authorized private #ai-command channel.

Retrieve the posted message and verify:

- Correct destination.
- Reporting date.
- Confirmed enterprise focus.
- Current objective and next action.
- Latest progress.
- Parked initiatives.
- Relevant hyperlinks.
- Material coverage limitations.

Report actual publication and verification results.

Do not claim complete cross-chat coverage, successful publication or verified visual rendering without supporting evidence.

## 12. EXECUTION RESPONSE

Return a concise completion report containing:

- Publication status.
- Date.
- Current confirmed focus.
- Direct hyperlink to the Slack message.
- Number of relevant conversations identified or reviewed, only when reliably known.
- Material source coverage limitations.

If duplicate publication was avoided, provide the existing message link and explain that no material update was required.

## 13. EXECUTION BOUNDARIES

This prompt authorizes cross-chat and relevant workspace information retrieval and publication of the Current Work Container to the designated private Slack channel.

Do not modify:

- Original AI conversations.
- Main Command.
- Project Statebooks.
- Restart Logbooks.
- Enterprise Work Activity Logbook.
- Project and action registries.
- Project priorities or statuses.
- Notion synchronization settings.
- GitHub prompts.
- Scheduled automations.

Do not disclose restricted employer information, credentials or sensitive personal information in Slack.

Do not create recurring automations without separate authorization.

Proceed with the enterprise-wide Current Work Container execution.
