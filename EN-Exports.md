# Export formats and their purpose

## Export ZIP

The general production ZIP contains one safely merged Gerber file for each selected layer and one merged Excellon drill file. Use it with CAM software or a manufacturing service that accepts standard Gerber and Excellon. Export remaps apertures, macros, and drill tools and applies every board position, rotation, and mirror transform.

## Export TrackMaker

The TrackMaker ZIP is a flat archive of standard files with conventional extensions such as `.gtl`, `.gbl`, `.gko`, and `.drl`. It is intended for importing the complete panel into TrackMaker PRO without selecting layers from nested folders one by one. It is not a proprietary TrackMaker format; the destination still imports standard Gerber and Excellon.

## Export Wegstr

The Wegstr ZIP contains text G-code programs in manufacturing order:

1. `01-copper-isolation.txt` – copper isolation and optional profile marking at isolation depth.
2. `02-drill.txt` – drilling grouped by diameter; tool changes are required between diameter groups.
3. `03-board-outline.txt` – optional separate outline cutting compensated by half the cutter diameter.

Programs use millimetres, absolute coordinates, a top-left origin, and negative Y according to the Wegstr samples. Inspect them in the controller, verify tools, depths, and operation order, and perform a dry run before machining.

## Direct Wegstr control

Direct control creates equivalent current-panel operations in memory and sends them to the simulator or a physical controller without an intermediate ZIP. Use it only after completing the [direct-control checklist](EN-Direct-Wegstr-control).

## Printing

Printing renders the panel through the standard Windows print system. It is intended for inspection or a paper template, not as machine output. Check scale against a known distance and disable additional printer-driver scaling.

## Choosing an output

| Target | Recommended output |
| --- | --- |
| General CAM, manufacturing service, or production archive | Export ZIP |
| TrackMaker PRO / MIPEC import of standard layers | Export TrackMaker |
| Manual program loading into Wegstr | Export Wegstr |
| Wegstr controlled by this application | Direct Wegstr control |
| Paper layout inspection | Print |
