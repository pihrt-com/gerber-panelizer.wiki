# Direct Wegstr control

## Safe workflow

1. Finish the panel and verify that every board is completely inside the work area.
2. Check safe Z, depths, feeds, spindle speed, tools, calibration, and enabled operations in Settings.
3. Open **Direct Wegstr control**, keep the simulator selected, and choose **Prepare**.
4. Review the operation list, packet count, estimated duration, and every warning.
5. In the simulator, verify isolation, drilling, optional outline order, tool pauses, STOP, and the coordinate return.
6. Before physical connection, verify the emergency stop, clamping, free travel, work origin, and installed tool.
7. Open the selected COM port only after accepting the safety notice.

## Manual motion and coordinates

Arrow buttons or keys move X/Y, while `+` and `-` move Z. Speed 1% sends one stepping packet; 2–100% continues while held. Rapid changes manual positioning to 100% and does not change production feeds. Editing or zeroing a displayed coordinate changes the work reference and does not move the machine. Decimal coordinates accept a comma or point.

## Surface probing

Probing visits only raster cells crossed by a prepared cutting path. The first contact establishes the height reference. Review the point count and correction range, then enable compensation for the corresponding isolation program. Preparing again or changing the panel or work origin invalidates the map.

## Starting and changing tools

Select an operation and press Start. At a later `TnM06`, the machine pauses and a modal message identifies the requested tool, including a drill description when available. Change the tool, close the message, and press **Start / Continue** again. STOP remains available and prevents further motion after the current packet acknowledgement.

## Controller checks

The application sends one seven-byte packet at a time and waits for a ready response. Spindle overload, release/emergency state, timeout, active probe, or an unexpected response causes a safety stop. These checks do not replace a physical emergency stop or operator supervision.
