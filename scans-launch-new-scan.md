# Feature: Launch New Scan

## Purpose

Allow users to launch a new security scan by selecting a scan type and configuring it with minimal, tool-appropriate settings.

---

## User Story

As a user,
I want to choose a scan type and configure it with guided, tool-specific options,
So that I can run the right kind of security check against my asset without needing deep tool expertise.

---

## Functional Requirements

### Step 1 — Scan Type

- Display a "Scan type" heading.
- Allow the user to navigate back to the previous page via a Back control.
- Display a grid of available scan type cards.
- Display, per scan type card: underlying tool label, icon, name, and description.
- Support the following scan types: Website Security Check (Nuclei), Application Attack Test (ZAP), Review My Code (Semgrep), Project Scan (Trivy FS), Container Scan (Trivy Image), Configuration Check (Trivy Config), Secret Finder (Trivy Secret).
- Allow the user to select exactly one scan type.
- Visually indicate the selected scan type.
- Allow the user to proceed to configuration via a Launch New Scan button.

### Step 2 — Configuration

- Display a "Configuration" heading.
- Allow the user to choose the target asset via a Choose Asset dropdown.
- Allow the user to set the Maximum Scan Duration via preset options (5 minutes, 30 minutes, 2 hours) or a Custom value.
- Display tool-specific configuration options based on the selected scan type:
  - For tools with predefined templates (e.g. Nuclei): display a Scan Template section with selectable template cards (e.g. Quick Health Check, DNS Configuration, Website Security Check, Known Vulnerabilities), each showing a category tag, name, and a "Checks/Great for" bullet list. Mark one template as "Recommended" when applicable.
  - For tools with selectable scan modes (e.g. ZAP): display a Mode section with selectable mode cards (e.g. Active, Baseline), each showing an icon, name, description, and a bulleted list of what the mode checks for.
- Allow the user to select exactly one template or mode, depending on the tool.
- Display a "What this tool does" panel describing the selected tool/mode's behavior, a bulleted list of what it checks for, and a "Good for" bulleted list of recommended use cases.
- Update the "What this tool does" panel content based on the selected template or mode.
- Allow the user to launch the scan with the chosen configuration.

---

## UI Components

### Scan Type step
- Back link
- Launch New Scan button (plus icon)
- "Scan type" heading
- Scan type card grid
  - Tool label (top-right of card)
  - Icon
  - Name
  - Description
  - Selected-state border highlight

### Configuration step
- "Configuration" heading
- Choose Asset dropdown
- Maximum Scan Duration control (5 minutes / 30 minutes / 2 hours / Custom)
- Scan Template section *(template-based tools)*
  - Template cards (category tag, "Recommended" badge, icon, name, "Checks"/"Great for" list)
- Mode section *(mode-based tools)*
  - Mode cards (icon, name, description, "It checks for things like" list)
- "What this tool does" panel
  - Description text
  - Bulleted checks list
  - "Good for" bulleted list

---

## Actions

User can:

- Go back to the previous page
- Select a scan type
- Proceed to configuration
- Choose the target asset
- Set the maximum scan duration
- Select a scan template or mode (depending on tool)
- Review what the selected tool/mode does before launching
- Launch the scan

---

## Empty State

Not applicable — this is a guided, multi-step creation flow with no list content.

---

## Success Criteria

A user can select a scan type, configure it, and launch a scan in under 30 seconds without needing to understand the underlying security tool.

---

## Future Enhancements

- Save a configuration as a reusable preset
- Multi-asset scan launch
- Advanced/custom parameter overrides per tool
