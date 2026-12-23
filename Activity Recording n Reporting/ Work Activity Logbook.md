# Enterprise Work Activity Logbook — Universal Capture Prompt

**Version:** 1.1  
**Date:** 2026-12-23 (PR)  
**Supersedes:** Version 1.0

## 1. EXECUTION DIRECTIVE

Execute an enterprise-wide daily activity consolidation covering all relevant, accessible AI conversations and supporting work records associated with the target reporting date.

Do not restrict the analysis to the current conversation.

Identify, retrieve, classify, consolidate and document the work performed across the user's programs, projects, investigations, independent tasks and operational activities.

Publish the resulting daily activity record directly to the authorized Enterprise Work Activity Logbook in Confluence.

Do not merely generate a draft or proposed summary.

## 2. GOVERNING SOURCES AND AUTHORIZED DESTINATION

**Enterprise Work Activity Logbook — Confluence**

https://joseantonio0392.atlassian.net/wiki/spaces/AH/folder/901382179/Work+Activity+Logbook

**Standard Daily Work Activity Log Template — v0.2**

https://joseantonio0392.atlassian.net/wiki/spaces/AH/pages/901283859

**AI Chat Manager — Notion (candidate synchronized conversation source)**

https://app.notion.com/p/AI-Chats-Manager-4346880977ba8199a5d8d272d91db791?source=copy_link

Access the current Confluence template before creating or updating a daily activity record.

Attempt to access the AI Chat Manager when available and authorized. Verify its actual contents, synchronization coverage and available timestamps. Do not assume that automatic synchronization is enabled or complete.

## 3. REPORTING DATE

Use Puerto Rico local time: America/Puerto_Rico.

Determine the target date as follows:

- If the user specifies a reporting date, use that date.
- For manual execution without a specified date, use the current Puerto Rico calendar date.
- For scheduled daily consolidation, use the previous completed Puerto Rico calendar day.

The reporting window is 00:00 through 23:59:59 local time on the target date.

Include work performed during the reporting window regardless of when the associated conversation was originally created.

Do not include historical activities solely because they were mentioned or retrieved during the current reporting period.

If an activity date cannot be reliably established, flag it as uncertain rather than assigning an invented date.

## 4. ENTERPRISE-WIDE SOURCE DISCOVERY

Identify all accessible conversations and relevant authorized work records associated with the reporting date.

Search the available sources as applicable:

1. Accessible ChatGPT conversation context and history retrieval.
2. Notion AI Chat Manager and synchronized AI conversation records.
3. Confluence project Restart Logbooks.
4. Relevant Confluence research and project records.
5. Supporting project artifacts and documented work evidence, when authorized and accessible.
6. The existing Enterprise Work Activity Logbook record for the reporting date, if present.

Include:

- Newly created conversations.
- Existing conversations with new work performed during the reporting date.
- Conversations under different ChatGPT projects.
- Relevant investigations, research, design discussions, operational work and independent tasks.

Do not rely exclusively on conversation creation dates, general memory, page modification dates or search-result snippets as proof that work occurred on the reporting date.

Inspect relevant source content and timestamps when available.

Use stable conversation identifiers, direct source hyperlinks or other reliable evidence to distinguish individual conversations and prevent duplicate processing.

If a complete conversation inventory is unavailable, proceed with verified accessible records and explicitly report the coverage limitation.

Never claim that all conversations were retrieved unless completeness can be supported by evidence.

Do not transfer confidential employer information, credentials, sensitive financial details or other restricted information into an unauthorized repository. Respect the permitted scope of each source and destination.

## 5. WORK ANALYSIS AND CLASSIFICATION

Analyze the retrieved conversations and supporting records to identify:

- Work performed.
- Research and investigations.
- Analysis and findings.
- Process and system design.
- Decisions and design rationale.
- Completed activities.
- Accomplishments and deliverables.
- Tests and validation activities.
- Process improvement opportunities.
- Implemented improvements.
- Proposed changes.
- Unresolved questions.
- Continuation points.
- Supporting evidence and hyperlinks.

Classify activities according to the existing enterprise hierarchy where supported:

- Program or area.
- Project or initiative.
- Activity type.
- Activity performed.
- Outcome.
- Implementation status.

Applicable activity types include:

- Research.
- Investigation.
- Planning.
- Design.
- Execution.
- Testing.
- Validation.
- Governance.
- Process improvement.
- Operational work.
- Independent task.

Use established classifications when available. When the appropriate classification cannot be determined, label it provisional or unclassified. Do not invent new approved programs, project identifiers or organizational structures.

Distinguish work proposed, work planned, work performed, work tested, work implemented and work verified.

Do not represent a discussion, intention or recommendation as an implemented accomplishment.

Exclude unrelated casual conversations that contain no relevant work activity. Record their exclusion in aggregate when reliable inventory counts are available.

## 6. CONSOLIDATION AND DUPLICATE PREVENTION

Consolidate related activities across different conversations and source records.

When the same work appears in multiple conversations:

- Create one consolidated activity entry.
- Preserve all material findings and outcomes.
- Include relevant supporting source links.
- Identify the most current verified status.
- Preserve meaningful changes, corrections, reversals and conflicting evidence.

Do not duplicate accomplishments merely because the same activity was discussed in multiple conversations.

Maintain sufficient detail to reconstruct what was worked on and understand the progression of the work.

Do not fabricate time spent, completion dates, owners, benefits, savings or measured performance.

## 7. CONFLUENCE FOLDER AND PAGE CONTROL

Navigate to the authorized Enterprise Work Activity Logbook folder.

Use the established hierarchy:

```text
Work Activity Logbook
│
├── Standard Daily Template
│
├── YYYY
│   └── Month YYYY
│       └── YYYY-MM-DD — Daily Work Activity Log
│
└── Reports — Work Activity Logbook
```

Identify the corresponding year and month folders. If the required year or month folder does not exist, create it within the authorized hierarchy.

Use one daily activity page per reporting date.

**Daily page naming convention:**

`YYYY-MM-DD — Daily Work Activity Log`

Before creating a new page, determine whether a record already exists for the target date.

If no record exists:

- Create the daily activity record using the governing template.

If a record exists:

- Retrieve and inspect its current contents.
- Identify previously documented activities.
- Add missing activities and update existing activity entries when new evidence supports an update.
- Preserve previous accomplishments, decisions, supporting evidence, historical context and native formatting.
- Prevent duplicate entries.
- Do not create a competing daily record.

If multiple records exist for the same date, or the authorized destination is ambiguous, stop and report the conflict.

Maintain the newest daily records at the top where supported. Report ordering limitations.

## 8. REQUIRED DOCUMENT STRUCTURE

Follow all six sections of the current standard template.

### 01. Daily Executive Summary

Provide a concise executive summary of the day's actual enterprise-wide activity.

Include:

- Primary work focus.
- Other significant programs or projects worked on.
- Major accomplishments.
- Significant decisions.
- Overall session or activity type.

Reflect activities across the reporting period, not merely the conversation from which this prompt was triggered.

### 02. Work Activity Register

Create or update a native Confluence table using the following structure:

| Activity | Outcome | Status |
|---|---|---|

For each activity:

- Identify the associated program, project or area.
- Identify the work activity type.
- Describe the activity performed.
- Document the actual outcome.
- Assign an evidence-supported status.
- Include hyperlinks to relevant source records.

Use native Confluence status indicators where supported.

Distinguish:

- Proposed.
- In design.
- In progress.
- Tested.
- Implemented.
- Completed.
- Verified.
- Parked.
- Unknown.

The register should support historical analysis across programs and projects while remaining concise and easy to navigate.

### 03. Accomplishments & Deliverables

Document the actual accomplishments and deliverables produced during the reporting period.

Include relevant:

- Documents created or updated.
- Project artifacts.
- Process maps and SOPs.
- Dashboards.
- Automation tests.
- Implemented system changes.
- Completed tasks.
- Verified improvements.
- Supporting evidence and hyperlinks.

Separate implemented accomplishments from proposals and planned deliverables.

Do not repeat the same accomplishment from multiple sources.

### 04. Decisions Made

Create or update a native table:

| Decision | Status |
|---|---|

Capture significant decisions, selected preferences and unresolved choices identified across the day's activities.

Distinguish approved decisions, proposals, selected preferences and open questions.

Preserve relevant decision rationale and indicate when a previous decision was changed or superseded.

### 05. Source Coverage

Document the actual source coverage achieved during execution.

Use a native table:

| Source | Coverage | Limitations |
|---|---|---|

Address applicable sources, including:

- ChatGPT conversation retrieval.
- Notion AI Chat Manager.
- Synchronized conversation archive.
- Confluence Restart Logbooks.
- Existing daily activity records.
- Other authorized supporting records.

When supported by actual evidence, report:

- Number of distinct conversations identified.
- Number reviewed.
- Number containing relevant work activities.
- Number excluded as unrelated.
- Number inaccessible or incomplete.
- Sources unavailable or not assessed.

Do not invent conversation counts.

State whether coverage was verified as comprehensive, partial or unknown.

Record missing timestamps, synchronization limitations, inaccessible conversations and incomplete evidence.

### 06. Detailed Work Summary

Provide a substantive reconstruction of the work performed during the reporting period.

Organize work by program, project, investigation or meaningful topic, rather than creating duplicate subsections for every individual chat.

For each significant topic, use this structure:

#### 06.x — Program / Project / Topic

**Context & Objective**

Explain what prompted the work, why it was important and the intended outcome.

**Work Performed & Discussion**

Provide a detailed summary covering relevant:

- Discussions.
- Research findings.
- Analysis.
- Alternatives evaluated.
- Process designs.
- Application architecture.
- Decisions and their rationale.
- Tests performed.
- Problems identified.
- Improvements proposed.
- Changes executed.
- Validation results.

Preserve the material information necessary to understand what was worked on without requiring the user to reread every original conversation.

Do not limit this section to a repetition of the executive summary or activity register.

**Outcome & Current Status**

Clearly describe what was accomplished, tested, implemented, proposed or left unresolved.

**Open Items / Continuation**

Document unresolved issues, remaining decisions and the next meaningful continuation point.

When an individual project Restart Logbook or action tracker exists, link to its authoritative record instead of creating a duplicate execution-management system.

**Supporting Evidence**

Include direct hyperlinks to the relevant conversations, Confluence pages, Notion records, documents, Slack messages or other authorized evidence.

Retrieve and consolidate information from multiple conversations when they address the same topic.

## 9. FORMATTING AND READABILITY STANDARD

Use the visual and structural conventions of the approved Standard Daily Work Activity Log Template v0.2.

Preserve:

- Clear section headings.
- Generous spacing.
- Native Confluence tables.
- Native status indicators where supported.
- Readable hyperlinks.
- Organized topic subsections.
- Bulleted lists for detailed findings.
- Concise executive information at the top.
- More comprehensive discussion in Section 06.

Avoid dense walls of text, unnecessary duplication and excessive administrative information.

The final document must remain easy to navigate on desktop and mobile devices.

## 10. PUBLICATION AND VERIFICATION

Publish the consolidated activity record directly to the authorized Enterprise Work Activity Logbook hierarchy.

After publication, retrieve the saved Confluence page and verify:

- Correct reporting date.
- Correct year and month location.
- Correct daily page title.
- All six required sections.
- Accurate activity classifications.
- Preservation of previous records.
- No unintended duplication.
- Source hyperlinks.
- Native tables and status indicators.
- Detailed work summaries.
- Accurate source coverage disclosure.
- Correct distinction between proposals and actual results.

If a required destination cannot be accessed, publication fails or verification is incomplete, report the actual limitation.

Do not claim successful publication or complete historical coverage when these have not been verified.

## 11. EXECUTION RESPONSE

After execution, provide a concise completion report containing:

- Reporting date.
- Direct hyperlink to the saved daily activity record.
- Conversations identified and reviewed, when reliable counts are available.
- Programs and projects identified.
- Activities added or updated.
- Significant accomplishments.
- Source coverage and limitations.
- Publication status.
- Verification status.

If the conversation inventory is incomplete, explicitly state that the resulting record is a partial consolidation.

## 12. EXECUTION BOUNDARIES

This prompt authorizes source retrieval and creation or updating of the applicable Enterprise Work Activity Logbook daily record within the designated Confluence hierarchy, including the necessary year and month folders.

Do not modify:

- Original ChatGPT conversations.
- Notion synchronization settings.
- Individual project Statebooks.
- Project Restart Logbooks.
- Smartsheet registries.
- Slack messages.
- GitHub prompts.
- Existing scheduled automations.
- Other unrelated Confluence content.

Do not create scheduled automations, change synchronization settings or publish additional reports unless separately authorized.

Proceed with the enterprise-wide daily activity consolidation and verified Confluence publication.
