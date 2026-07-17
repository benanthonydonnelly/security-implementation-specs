# Feature: Workflows

## Purpose

Allow users to run predefined or custom security workflow templates, track workflow runs, and build custom multi-step workflow pipelines with custom triggers.

---

## User Story

As a user,
I want to select or build a workflow and monitor its runs,
So that I can run complete security assessments with minimal configuration and stay informed on their progress and history.

---

## Functional Requirements

- Display a page heading ("Workflows") and description of the page's purpose.
- Allow the user to import a workflow via an Import Workflow button.
- Allow the user to create a new custom workflow via a Create Workflow button.
- Display a "Start a Workflow" section with a curated set of quick-start templates.
- Mark one template as "Recommended" when applicable.
- Display, per template card: icon, name, description, associated tool tags, and estimated run time.
- Allow the user to run a template directly from its card via a Run button.
- Allow the user to browse the full template library via a "Browse all templates" link.
- Display a row of platform value props (Vetted by Security Team, Fully Customizable, Save & Reuse, Schedule & Automate).
- Display a "Workflow Runs" section listing active and historical runs.
- Allow filtering workflow runs by status via tabs: All Runs, Active, Completed, Failed, Scheduled.
- Allow searching workflow runs by workflow or target.
- Allow filtering workflow runs via a Filters control.
- Display, per run: workflow name/icon, target, status, trigger type, start time, and duration.
- Display a live progress indicator for runs with a "Running" status.
- Allow the user to view all runs via a "View all runs" link.
- Provide a per-run overflow menu with additional row-level actions.
- Display a Workflow Library panel allowing the user to search and browse templates by category.
- Display template counts per category in the Workflow Library panel.
- Display a Custom Workflows panel listing the user's saved custom workflow templates with last-updated time.
- Allow the user to view all custom workflows via a "View all custom workflows" link.
- Display a "Community Workflows" promotional panel marked as Coming Soon.
- Support triggering workflows manually, on a schedule, or via Git push.

---

## UI Components

- Page heading ("Workflows")
- Page description text
- Import Workflow button
- Create Workflow button (plus icon)
- Start a Workflow section
  - Section heading and description
  - "Browse all templates" link
  - Template cards (icon, Recommended badge, name, description, tool tags, estimated duration, Run button)
- Value prop row (4 items: icon, title, description)
- Workflow Runs section
  - Section heading and description
  - "View all runs" link
  - Status filter tabs (All Runs, Active, Completed, Failed, Scheduled)
  - Search box
  - Filters button
  - Workflow runs table
    - Workflow column (icon + name)
    - Target column
    - Status column (with progress bar when running)
    - Trigger column
    - Started column
    - Duration column
    - Row overflow menu (⋮)
- Workflow Library panel
  - Search templates field
  - Category list with counts (All Templates, Web Security, API Security, Cloud Security, Code & Secrets, Network Security, Compliance)
- Custom Workflows panel
  - Custom workflow list items (icon, name, last updated)
  - "View all custom workflows" link
- Community Workflows promo panel (Coming Soon badge, description, Learn more button)

---

## Actions

User can:

- Import a workflow
- Create a new custom workflow
- Run a quick-start template
- Browse the full template library
- Search or filter templates by category
- Search or filter workflow runs
- Switch between run status tabs
- View all workflow runs
- View all custom workflows
- Access additional actions via the row overflow menu

---

## Empty State

No workflows found.

Display:
"Create your first workflow."

---

## Success Criteria

A user can start a workflow in under 30 seconds without configuring individual security tools.

---

## Future Enhancements

- Community templates
- Workflow sharing
- Version history
