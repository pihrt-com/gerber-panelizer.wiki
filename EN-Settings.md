# Settings reference

Every decimal field accepts a decimal comma or decimal point. A value is applied after leaving the field or pressing Enter. The `−` and `+` buttons to the right of every numeric field change it by a step suited to that setting and do not exceed its permitted range. The window can be resized from its edges or maximized, and the work-area width and height editors leave room for both typed values and buttons. The values below are application defaults, not universal values for every machine, tool, or material.

## General settings

| Field | Purpose | Default |
| --- | --- | --- |
| Language | Complete interface language | Czech |
| Work-area presets | Named X × Y dimensions for different machines | 200 × 130 mm |
| Board spacing | Free space between automatically arranged boards | 3 mm |
| Safety margin | Panelization inset from the work-area edge | 5 mm |
| Automatic rotation | Allows a 90-degree board rotation | Enabled |
| Bottom mirror policy | Off, Mirror X, or Mirror Y around the board centre | Off |

The active work-area preset is used consistently for preview, panelization, printing, and every export. The safety margin does not replace checking real clamps and axis travel.

## Wegstr profile

| Field | Purpose | Default |
| --- | --- | --- |
| Safe Z | Rapid-travel height above work zero | 2 mm |
| Material thickness | Board-material reference | 1.5 mm |
| Isolation depth | Negative copper-isolation depth | -0.08 mm |
| Tool-centre offset | Distance from the isolation tool centre to the unified copper geometry | 0.1 mm |
| Outline depth | Negative separate outline-cut depth | -1.7 mm |
| Outline tool diameter | Used to compensate a closed profile | 1 mm |
| Drilling depth | Negative drill target depth | -1.8 mm |
| Milling feed | Isolation and outline feed | 170 mm/min |
| Plunge feed | Vertical cutting feed | 170 mm/min |
| Spindle speed | RPM command | 12000 RPM |
| Milling tool number | Tool number for isolation and outline | 1 |
| Include drilling | Creates a drilling operation | Enabled |
| Include outline | Creates a separate outline program | Disabled |
| Include outline in copper | Marks closed profiles at isolation depth | Enabled |

Separate outline cutting is disabled by default because the application does not generate holding tabs or multiple cutting passes.

## Direct control and surface probing

| Field | Purpose | Default |
| --- | --- | --- |
| X/Y/Z calibration | Controller steps per 10 mm | 2500 / 2500 / 2500 |
| Machine speed | Multiplier applied to generated packet speed | 100% |
| Probe raster | Cell spacing under machining paths | 1 mm |
| Probe safe Z | Probe travel height | 1 mm |
| Z backlash | Compensation steps after correction direction changes | 4 |

Do not change calibration without measuring real motion. A panel or work-coordinate change requires a new surface measurement.

## Colours and portable settings

Drill, Top, Bottom, outline, silkscreen, and machine-position colours affect display only. **Export settings** writes a JSON profile and **Import settings** restores it on another computer. Verify dimensions, mirroring, calibration, and every depth before using an imported profile.
