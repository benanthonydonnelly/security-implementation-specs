# Feature: Assets

## Purpose

Allow users to view, manage, and inspect all assets registered within a project, so they know what is being assessed and can track each asset's security activity.

---

## User Story

As a user,
I want to view and manage all assets in my project,
So that I can see what is being tested and understand each asset's security posture.

---

## Functional Requirements

- Display a page heading showing the active project name and "Assets" (e.g. "Personal Site - Assets").
- Display a short description of the page's purpose.
- Display a table of all assets within the active project.
- Allow the user to select one or more assets via checkboxes.
- Display asset Name, Value, Type, and Created date columns.
- Allow sorting the table by Created date.
- Display the asset Type as a labeled tag (e.g. URL, Repository, Container Image).
- Allow filtering the asset list via a Filters control.
- Allow creating a new asset via a Create Asset button.
- Support creating assets of type: URL, Repository, and Container Image.
- Provide a per-row overflow menu with additional row-level actions.
- Allow the user to open an asset detail panel by selecting a row.
- Display asset detail panel with: asset icon, asset value/name, status label (e.g. Completed), Asset ID, and completion date.
- Display an Activity summary in the detail panel showing Scan count and Findings count.
- Display a Health Summary description of the asset's overall security posture in the detail panel.
- Display a list of Recent Findings in the detail panel, each with a severity label, finding name, source tool, and affected URL.
- Allow the user to view the full report for the asset via a "View Full Report" button.
- Allow the user to expand an "Advanced" section in the detail panel for additional details.
- Allow the user to close the asset detail panel.

---

## UI Components

- Page heading ("[Project Name] - Assets")
- Page description text
- Create Asset button (plus icon)
- Filters button
- Asset table
  - Row selection checkbox column
  - Name column
  - Value column
  - Type column (tag)
  - Created column (sortable)
  - Row overflow menu (⋮)
- Asset detail panel (side sheet / drawer)
  - Close control
  - Asset icon
  - Asset value/name heading
  - Status tag (e.g. Completed)
  - View Full Report button
  - Asset ID field
  - Completed date field
  - Activity section
    - Scans count card
    - Findings count card
  - Health Summary text block
  - Recent Findings list
    - Finding icon
    - Finding name
    - Source tool + affected URL
    - Severity tag
  - Advanced (expandable section)

---

## Actions

User can:

- Select one or more assets
- Filter the asset list
- Sort by Created date
- Create a new asset (URL, Repository, or Container Image)
- Open an asset's detail panel
- View an asset's full report
- Expand advanced details for an asset
- Close the detail panel
- Access additional actions via the row overflow menu

---

## Empty State

No assets found.

Display:
"Create your first asset."

---

## Success Criteria

A user can view all assets in a project and open an individual asset's detail panel, including its recent findings and health summary, in under 10 seconds.

---

## Future Enhancements

- Bulk actions on selected assets (delete, tag, rescan)
- Additional asset types
- Asset tagging/labeling
- Export asset list
