# Feature: Navigation Sidebar

## Purpose

Provide persistent, global navigation across the platform, allowing users to switch between projects and move between the platform's core sections from any page.

---

## User Story

As a user,
I want a consistent sidebar with a project switcher and clear section navigation,
So that I can quickly move between projects and platform features without losing context.

---

## Functional Requirements

- Display the sidebar on every page of the platform.
- Display the currently active project name and icon at the top of the sidebar.
- Allow the user to open a project picker menu by clicking the active project.
- Display a list of available projects in the picker, each with an icon and name.
- Allow the user to switch the active project by selecting a different project from the picker.
- Refresh all platform data to reflect the newly selected project when the active project changes.
- Allow the user to create a new project from the picker.
- Display top-level navigation items: Overview, Assets, Workflows, Assessments, Help.
- Group related items under collapsible parent categories.
- Nest Scans, Findings, and Validation under the Assessments category.
- Nest Sessions and Listeners under the Operations category.
- Allow each parent category to be expanded or collapsed independently.
- Visually highlight the currently active navigation item.
- Display an Admin section and the logged-in user's account info (avatar, name, role) at the bottom of the sidebar.
- Allow the user to log out from the account section.
- Hide the Operations category (Sessions, Listeners) and the Agents item; not included in MVP scope.

---

## UI Components

- Project picker (active project icon + name, expand/collapse chevron)
- Project picker dropdown menu
  - Project list items (icon + name)
  - "Create New Project" button
- Navigation item: Overview
- Navigation item: Assets
- Navigation item: Workflows
- Collapsible parent: Assessments
  - Child item: Scans
  - Child item: Findings
  - Child item: Validation
- Collapsible parent: Operations *(hidden in MVP)*
  - Child item: Sessions *(hidden in MVP)*
  - Child item: Listeners *(hidden in MVP)*
- Navigation item: Agents *(hidden in MVP)*
- Navigation item: Help
- Admin section link
- Account panel (avatar, user name, role label, logout icon)

---

## Actions

User can:

- Open/close the project picker
- Switch active project
- Create a new project
- Navigate to any visible top-level or nested item
- Expand/collapse the Assessments parent category
- Log out

---

## Empty State

No projects available.

Display:
"Create your first project."

---

## Success Criteria

A user can switch projects or navigate to any platform section in two clicks or fewer, with the sidebar remaining visible and consistent across all pages.

---

## Future Enhancements

- Re-enable Operations (Sessions, Listeners) and Agents post-MVP
- Search within project picker for accounts with many projects
- Recently visited / pinned navigation items
