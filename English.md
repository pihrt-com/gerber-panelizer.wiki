# Gerber Panelizer – English documentation

Gerber Panelizer is a Windows 10/11 x64 application that processes PCB manufacturing data locally without uploading files to a cloud service. It imports ZIP, RAR, individual Gerber, and Excellon files, renders their layers, arranges multiple boards, and creates several types of manufacturing output.

## Quick start

1. Open **Settings** with the gear button, select the language, and configure the machine work area.
2. Check the safety margin, board spacing, and Bottom mirror policy.
3. Use **Import files** or drop a manufacturing ZIP, RAR, Gerber, or Excellon file onto the workspace.
4. Select Top, Bottom, or both-side production.
5. Move boards from staging manually or select **Panelize**.
6. Toggle the layer filters and inspect outlines, drills, orientation, and the complete placement of every board.
7. Choose the production ZIP, TrackMaker ZIP, Wegstr ZIP, print, or direct Wegstr control according to the target workflow.

## Important principles

- Export and printing use only complete boards inside the machine work area. A board crossing its edge blocks export.
- Selecting Bottom does not mirror data by itself. Mirroring occurs only when Mirror X or Mirror Y is configured.
- The Wegstr simulator is the default. Confirming a physical port does not replace an emergency stop or operator supervision.
- Decimal fields accept both a comma and a point, for example `0,1` and `0.1`.

Continue with the [detailed workflow](EN-Workflow), [Settings reference](EN-Settings), or [export guide](EN-Exports).
