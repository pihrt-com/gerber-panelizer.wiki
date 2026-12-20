# Safety and troubleshooting

## Before every production run

- Check panel dimensions, Bottom orientation, work origin, and axis directions.
- Verify clamping, free spindle travel, safe Z, and tool diameter and length.
- Compare depths with material thickness and the spoilboard.
- Use the simulator first, then perform a dry run above the material and a shallow test cut.
- Keep a physical emergency stop accessible and never leave the machine unattended.

## Common problems

| Symptom | Action |
| --- | --- |
| A decimal value is not saved | Version 0.3.9 accepts `1,2` and `1.2`; also check the allowed range and the required negative sign for cutting depths. |
| A layer is missing | Open import Details and assign an unrecognised Gerber to the correct manufacturing layer. |
| Export is blocked | Move the complete board inside the work area; crossing its edge is not allowed. |
| Bottom is reversed | Check the Bottom selection and Off/Mirror X/Mirror Y policy. |
| Wegstr stops during drilling | Read the tool-change message, install the requested drill, and press Start / Continue again. |
| Start is unavailable after moving a board | Panel changes deliberately discard old prepared operations; choose Prepare again. |
| The controller does not respond | Use STOP, check the port and power, and reconnect only after the controller has stabilised. |

## Diagnostic log

The portable application writes `gerber-panelizer.log` beside the EXE when that folder is writable. An installed copy normally uses `%LOCALAPPDATA%\GerberPanelizer\logs`. The log rotates at 2 MB and can contain local paths, so review it before sharing.
