# Jersey roll nesting requirements

## Confirmed user settings

- Fabric width: 1500 mm (150 cm).
- Fabric length mode: Manual.
- Units shown to the user should support cm and mm; internal geometry and server payload use mm.
- The user is arranging jersey pattern pieces on a fabric roll, not cutting a rigid CNC sheet.

## Required behavior

1. Keep fabric width editable. 1500 mm is the initial value, not a hard-coded limit.
2. Provide a manually editable roll length in mm/cm.
3. Nesting must respect both width and manually entered length.
4. A part that cannot fit within the defined roll area must be reported as unplaced; do not silently create additional roll sheets in manual-length mode.
5. Show the usable roll rectangle and the occupied length in the preview.
6. Report used length, unused length, placed/unplaced quantity, and utilization.
7. Persist width, length, units, spacing, edge offset, and rotation settings.
8. Preserve the original CorelDRAW objects; applying the result should continue to use the existing Corel integration.

## Existing implementation notes

The current Corel client builds an SVG rectangular bin from sheet width and height, sends it to `POST /api/v1/jobs`, and currently sets bin mode to `auto`. The existing UI labels dimensions in millimeters and persists them in `%LOCALAPPDATA%\CorelDeepnest\settings.json`.

## Implementation plan

- Add a fabric-roll mode selector with Manual length as the first supported mode.
- Keep the width field editable and initialize it to 1500 mm.
- Add a length field that is required in Manual mode.
- Verify the server's bin mode semantics before changing `auto` to a fixed single-bin mode; do not assume that changing the client-side UI alone enforces a single roll length.
- Add validation and a clear message when parts remain outside the manual roll area.
- Update preview and result summary to show actual used roll length.
- Add tests for boundary fit, too-long parts, and multiple parts exceeding the roll length.

## Important fabric constraints

Jersey print artwork can be directional. Rotation options must remain configurable; do not force 90-degree rotations. A future grain/direction lock should allow 0°/180° only when the user chooses it.
