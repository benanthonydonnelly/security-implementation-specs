# Feature: Workflow Builder (Canvas)

## Purpose

Allow users to visually construct custom, multi-step security workflow pipelines by dragging and dropping steps onto a canvas and connecting them in sequence.

---

## User Story

As a user,
I want to build a custom workflow by dragging steps onto a canvas and connecting them,
So that I can define exactly which tools run, in what order, and under what trigger conditions.

---

## Functional Requirements

- Open this view when the user selects Create Workflow from the Workflows page.
- Display an infinite/pannable canvas with a dotted grid background.
- Display a step palette listing available step types the user can drag onto the canvas (e.g. triggers, scan tools, findings/validation steps, notifications).
- Allow the user to drag a step from the palette onto the canvas.
- Allow the user to connect steps in sequence by drawing a line/edge between them.
- Allow the user to reposition steps on the canvas.
- Allow the user to delete a step or a connection.
- Require the workflow to begin with a trigger step (e.g. Manual, Scheduled, Git Push).
- Allow the user to configure each step's settings (e.g. tool selection, target, parameters) via a side panel or modal.
- Allow the user to name the workflow.
- Allow the user to save the workflow as a custom, reusable template.
- Allow the user to run the workflow directly from the canvas.
- Validate that the workflow has at least one trigger and one connected step before allowing save or run.
- Allow the user to zoom and pan the canvas.
- Allow the user to exit the builder and return to the Workflows page.

---

## UI Components

- Page heading ("Workflows") and description
- Create Workflow button (plus icon), shown disabled/active state while in builder
- Canvas area (dotted grid background, pannable/zoomable)
- Step palette (draggable step types, grouped by category: Triggers, Scans, Assessments, Notifications)
- Step node (icon, label, configure/delete controls)
- Connector/edge between step nodes
- Step configuration panel (opens on step selection)
- Workflow name field
- Save Workflow button
- Run button
- Zoom controls

---

## Actions

User can:

- Drag a step from the palette onto the canvas
- Connect two steps
- Move a step on the canvas
- Delete a step or connection
- Configure a step's settings
- Name the workflow
- Save the workflow as a custom template
- Run the workflow
- Zoom/pan the canvas
- Exit the builder

---

## Empty State

Canvas is empty.

Display:
"Drag a trigger onto the canvas to get started."

---

## Success Criteria

A user can build and save a working custom workflow — with a trigger and at least one connected step — in under 2 minutes.

---

## Future Enhancements

- Conditional branching between steps
- Reusable step groups/sub-workflows
- Real-time collaboration on the canvas
- Workflow simulation/dry-run before saving
