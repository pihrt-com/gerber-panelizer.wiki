# Workflow from import to a finished panel

## 1. Prepare manufacturing data

Export Gerber layers and Excellon drilling from the CAD/CAM system. For Fusion/EAGLE jobs, the application uses the Gerber and drill folders and ignores BOM, pick-and-place, and other assembly files. The profile layer must contain the real contours and cutouts.

## 2. Import

**Import files** accepts ZIP, RAR, individual Gerber, and Excellon files. The same formats can be dropped onto the panel. When a recognised Gerber file has no identifiable manufacturing layer, the application asks the operator to assign one. Open **Details** after import and review every warning.

## 3. Manufacturing side

Select **Top**, **Bottom**, or **Both** to choose copper and related layers. Bottom data is mirrored only when Mirror X or Mirror Y is configured in Settings. Always verify text, connectors, and asymmetric holes.

## 4. Manual placement

Imported boards appear in staging to the right of the machine. Drag them into the panel. Left-drag from empty space to draw a selection rectangle; intersecting boards are highlighted and dragging any selected board moves the complete group. Ctrl adds or removes individual boards. The Undo and Redo buttons, or Ctrl+Z and Ctrl+Y, walk through up to 100 manual moves; a group drag is one step, and a new move after Undo discards the old Redo branch. Importing, panelizing, changing the work area, deleting, or duplicating a board clears move history. Right-click displays the board name and layers, and Delete removes the selection. Board dragging and history commands are disabled during Wegstr machining, a tool-change wait, or manual machine movement.

## 5. Automatic panelization

**Panelize** replaces manual positions with an automatic layout using the configured safety margin and board spacing. Rotation allows 90-degree turns. Boards that do not fit remain visible in staging.

## 6. Inspection

Layer filters change only the preview. Check the profile, drilling, copper, Bottom orientation, spacing, and complete containment in the work area. The wheel zooms, middle-button or Space-drag pans, and Home fits the entire workspace.

## 7. Save a project

**Save project** stores source paths, selected boards, positions, and transforms. Move the project together with its source manufacturing data because the project uses relative paths.

## 8. Produce output

Choose the [export appropriate for the target system](EN-Exports). Before production, inspect the result in the destination CAM or controller and perform a dry run above the material.
