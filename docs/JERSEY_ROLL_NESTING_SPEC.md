# Jersey roll nesting requirements

## Confirmed user settings

- Fabric width: freely editable in the CorelDRAW plugin UI; 1500 mm (150 cm) may be used only as the initial value.
- Fabric length: freely editable in the CorelDRAW plugin UI; no fixed length is chosen in advance.
- Units shown to the user should support cm and mm; internal geometry and server payload use mm.
- The user is arranging jersey pattern pieces on a fabric roll, not cutting a rigid CNC sheet.
- Pattern orientation must be preserved: do not rotate pattern pieces during nesting.

## Required behavior

1. Keep fabric width editable in the plugin UI. 1500 mm is only an initial value, not a hard-coded limit.
2. Provide a manually editable roll length in the plugin UI; do not require the user to decide its value in advance.
3. Nesting must respect both the width and the length entered by the user.
4. Keep every pattern at its original orientation. Rotation must be disabled (0° only); do not rotate pieces automatically to make them fit.
5. A part that cannot fit within the defined roll area must be reported as unplaced; do not silently rotate it or create additional roll sheets in manual-length mode.
6. Show the usable roll rectangle and the occupied length in the preview.
7. Report used length, unused length, placed/unplaced quantity, and utilization.
8. Persist width, length, units, spacing, and edge offset. Do not persist an enabled rotation setting because rotation is not allowed for this workflow.
9. Preserve the original CorelDRAW objects; applying the result should continue to use the existing Corel integration.

## Existing implementation notes

The current Corel client builds an SVG rectangular bin from sheet width and height, sends it to `POST /api/v1/jobs`, and currently sets bin mode to `auto`. The existing UI labels dimensions in millimeters and persists them in `%LOCALAPPDATA%\CorelDeepnest\settings.json`.

## Implementation plan

- Add or adapt the fabric-roll settings so width and manual length can both be edited directly in CorelDRAW.
- Initialize width to 1500 mm, but allow the user to change it freely.
- Require a user-entered length when starting a manual-length nesting job.
- Disable all automatic rotation in both the Corel client and the nesting engine/server request; verify server semantics so no fallback rotation can occur.
- Verify the server's bin mode semantics before changing `auto` to a fixed single-bin mode; do not assume that changing the client-side UI alone enforces a single roll length.
- Add validation and a clear message when parts remain outside the manual roll area.
- Update preview and result summary to show actual used roll length.
- Add tests for boundary fit, too-long parts, multiple parts exceeding the roll length, and preservation of original pattern orientation.

## Important fabric constraints

Jersey print artwork can be directional. For this workflow, all pieces must retain their original orientation and must not be rotated by the nesting process. If a piece cannot fit without rotation, report it as unplaced rather than rotating it.
