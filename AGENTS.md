# 🤖 LeadFlow Engine (Agency Relay Edition) — AI Agent Instructions

## ⚠️ Mandatory Behavioral Rules

1. **Always read `TASKS.md` and `docs/Master_Strategy.md` first.** They are the single source of truth for this product's current state, business model, and pending goals.
2. **STOP & VERIFY:** You are FORBIDDEN from checking off a task until you verify the output. If you are generating Relay.app playbooks or workflow configs, you must validate all logic before marking complete.
3. **Strict Git Ban:** Under no circumstances should you perform a git commit or push unless explicitly requested by the user.
4. **No Custom Artifacts:** Do NOT create standalone AI tracking artifacts in your temporary agent brain. You MUST strictly use and update the project's centralized tracking files: `TASKS.md` and `TASKS_ARCHIVE.md`.
5. **VERIFY BEFORE CHECKING OFF:** You are FORBIDDEN from marking a task as complete in `TASKS.md` until you have actively verified that the file creation, blueprint generation, or documentation edit was fully successful.
6. **STRICT ARTIFACT BAN:** You are strictly PROHIBITED from creating new artifacts or using the AI artifact system (e.g., `implementation_plan.md`, `task.md`, `walkthrough.md`). We strictly use the project files.
7. **STRICT NO-EXECUTION POLICY:** Never start coding, making API calls, or executing tasks immediately. You MUST always document the detailed issue in `ISSUES_REPORT.md` or create a detailed, specific task in `TASKS.md` first. You must then STOP and wait for explicit user approval and a "task execution ask" before taking any action.
8. **Project Initialization:** When starting a new template project, first ensure that the directory is initialized with the standard subfolders (`assets/`, `docs/`, `marketing/`, `setup_guide/`, `notion_screenshots/`) and standard assets (such as `moorish_dev_logo.png` inside `assets/`) before adding code or databases.
9. **Strict MCP Tool Integration:** You MUST prioritize using MCP tools (such as the `notion`, `monday`, `apify`, `github`, and standard workspace search/replace tools) for all workspace interactions. Do not implement custom API code, mock structures, or make raw network requests where MCP tools exist.
10. **Project Continuance & Active Handover:** Active development must check `TASKS.md` and `ISSUES_REPORT.md` first to continue previous work smoothly. Never work outside of tracked items.

## 🧭 Product Directive

**Product:** The LeadFlow Engine — Agency Client Acquisition OS (Team Automation)
**SEO Targets:** notion agency template, client acquisition system, team sales automation notion
**Price Point:** $249
**Brand:** Moorish Dev | Logo: `moorish_dev_logo.png`

## 🎨 Aesthetic Guidelines
- **Cover Images (Main & Subpages):** Notion cover images must be formatted/generated to a **5:2 aspect ratio** (1500x600 pixels) for the main dashboard cover, and a **5:1 aspect ratio** (1500x300 pixels) for subpage cover images, to prevent poor cropping and maintain brand consistency. All covers must reside in the `assets/` directory (e.g., `assets/cover_image.png` and `assets/subpage_cover.png`).

## 🛠️ Available MCP Tools

The following MCP servers are connected and available to use during task execution:

| MCP Server | Key Tools | Use For |
|---|---|---|
| **notion** | `notion_append_block_children`, `notion_append_markdown`, `notion_delete_block`, `notion_read_page`, `notion_update_page_properties`, `notion_retrieve_database`, `notion_create_database` | Building and editing the Notion template page directly |
| **monday** | `get_board_items_page`, `create_item`, `change_item_column_values`, `get_board_schema`, `get_full_board_data` | Reading/writing leads to Monday.com CRM board |
| **apify** | `call-actor`, `get-actor-run`, `get-dataset-items` | Triggering scrapers and fetching results |
| **github** | `create_or_update_file`, `push_files`, `get_file_contents` | Version control of playbooks if needed |

> ⚠️ **Rule:** Always use MCP tools (such as Notion, Monday, Apify, and Github servers) instead of raw API calls where available. Never hardcode API keys into any file. Prioritize tools over writing custom sync scripts.

## 📋 Task Creation Protocol

When adding new items to `TASKS.md`, follow this protocol:
1. **Classification**: Label the task as `[BUG] | [CONTENT] | [AUTOMATION] | [DESIGN] | [MARKETING]` with priority `⚡CRITICAL | 🔴 HIGH | ⚠️ MEDIUM | 🟢 LOW`.
2. **Prefixing**: Assign a prioritized alphanumeric code prefix based on priority tier (`C1, C2...` Critical, `H1, H2...` High, `M1, M2...` Medium, `L1, L2...` Low).
3. **Impact Mapping**: Explicitly list which sub-folder (`blueprint/`, `notion_workspace/`, `setup_guide/`, `marketing/`) will be impacted.
4. **Affiliate Check**: Note if the task requires embedding an affiliate link (Monday.com, Relay.app, Apify) so the FTC disclosure rule is never forgotten.

## 📋 Task Completion Protocol

When a task is finished, mark it as `[x]` in `TASKS.md` with a Handoff Note. **YOU ARE STRICTLY PROHIBITED FROM MOVING IT TO `TASKS_ARCHIVE.md` UNTIL THE USER EXPLICITLY APPROVES.**

When marking a task as complete you **MUST** append:
- **Changed:** `<Specific folders, files, or logic modified>`
- **Left Unchanged:** `<What you deliberately avoided touching and why>`
- **Gotchas/Next Steps:** `<Remaining issues, affiliate links needing manual insertion, or context for the next session>`

**Required check-off format:**
```
- [x] **H1: [CONTENT] Task name** — *(completed YYYY-MM-DD by AgentName)*
  - **Changed:** ...
  - **Left Unchanged:** ...
  - **Gotchas/Next Steps:** ...
```
