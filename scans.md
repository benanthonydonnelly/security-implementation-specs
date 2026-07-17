# Feature: Scans

## Purpose

Allow users to view active and historical security scan results and inspect the details, findings, and reports of any individual scan.

---

## User Story

As a user,
I want to view past and in-progress scans and drill into their results,
So that I can understand what was tested, what was found, and download evidence for reporting.

---

## Functional Requirements

- Display a page heading ("Previous Scans") and description of the page's purpose.
- Allow the user to launch a new scan via a Launch New Scan button.
- Allow the user to import a scan via an Import Scan button.
- Allow the user to search scans by keyword.
- Allow the user to filter scans by date.
- Allow the user to filter scans by Scanner.
- Allow the user to filter scans by Status.
- Allow additional filtering via a Filters control.
- Display a table of scans with the ability to select one or more rows via checkboxes.
- Display, per scan: Time, Target, Asset, Scanner, Status, and Profile.
- Allow sorting the table by Time.
- Display Status as a color-coded label (e.g. Completed, Timeout, Failed).
- Display Profile details as tags (e.g. scanner name, profile name, duration).
- Provide a per-row overflow menu with additional row-level actions.
- Allow the user to open a scan detail panel by selecting a row.
- Display the detail panel as a resizable bottom panel, adjustable via a drag handle.
- Allow the user to close the detail panel.
- Display, in the detail panel header: target, status, scan date/time, scanner, profile, and duration.
- Allow the user to download a report from the detail panel in SARIF, JSON, or PDF format.
- Display Scan Details in the panel: Scan ID, Scanner, Profile, Authorization, Phase, Started time, Completed time, Last update time, and Duration.
- Display a Findings Summary description of the scan's overall results in the panel.
- Display a list of Findings in the panel, each with a severity label, finding name, source tool, and affected URL.
- Allow the user to expand an "Advanced" section in the panel for more technical/detailed information.

---

## UI Components

- Page heading ("Previous Scans")
- Page description text
- Import Scan button
- Launch New Scan button (plus icon)
- Search scans field
- Date filter
- Scanner filter (dropdown)
- Status filter (dropdown)
- Filters button
- Scans table
  - Row selection checkbox column
  - Time column (sortable)
  - Target column
  - Asset column
  - Scanner column (tag)
  - Status column (color-coded label)
  - Profile column (tags: scanner, profile, duration)
  - Row overflow menu (⋮)
- Scan detail panel (resizable bottom sheet)
  - Resize handle
  - Close control
  - Asset icon
  - Target heading
  - Status tag
  - Date/scanner/profile/duration tags
  - Download Report button (SARIF, JSON, PDF)
  - Scan Details section (Scan ID, Scanner, Profile, Authorization, Phase, Started, Completed, Last update, Duration)
  - Findings Summary text block
  - Findings list (icon, name, source tool + affected URL, severity tag)
  - Advanced (expandable section)

---

## Actions

User can:

- Search, filter, and sort scans
- Select one or more scans
- Launch a new scan
- Import a scan
- Open a scan's detail panel
- Resize the detail panel
- Download a scan report (SARIF, JSON, or PDF)
- Expand advanced details for a scan
- Close the detail panel
- Access additional actions via the row overflow menu

---

## Empty State

No scans found.

Display:
"Launch your first scan."

---

## Success Criteria

A user can locate a past scan and review its findings and summary in under 15 seconds.

---

## Future Enhancements

- Bulk actions on selected scans (delete, export, rescan)
- Compare results across two scans
- Scheduled report delivery
