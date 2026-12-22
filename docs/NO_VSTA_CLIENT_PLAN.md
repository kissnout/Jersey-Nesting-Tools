# No-VSTA Client Architecture Plan

Status: proposal for the Jersey Nesting Tools integration. This document does not claim that the replacement client has been implemented.

## Why this change

The current Corel integration under `corel_addon/` is a VSTA/.NET add-on. It depends on a Corel-created `.CGSaddon` template and the VSTA feature being available in the CorelDRAW installation.

The goal is to let development and first user testing continue without requiring VSTA.

## Important CorelDRAW JavaScript limitation

CorelDRAW supports JavaScript scripts for document/object automation. However, the official CorelDRAW SDK documentation says JavaScript scripts do not provide their own UI and cannot add toolbars, dialog boxes, or other UI items. Therefore, a JavaScript script alone is not a replacement for the current VSTA nesting form.

References:
- https://community.coreldraw.com/sdk/w/guide/347/5-1---working-with-javascript-js-scripts
- https://community.coreldraw.com/sdk/w/guide/190/3-2---which-automation-environments-are-supported
- https://community.coreldraw.com/sdk/w/articles/217/controlling-coreldraw-or-corel-designer-applications-from-other-processes

## Proposed stages

### Stage 1 — Standalone local nesting UI (no VSTA)

Build a local web UI served by the existing Node.js application.

User workflow:
1. In CorelDRAW, export the pattern pieces as SVG.
2. Open the local Jersey Nesting Tools page in a browser.
3. Import the SVG files and set each pattern quantity.
4. Set fabric width and length in the UI (mm or cm).
5. Set spacing and edge margin.
6. Run nesting and inspect the preview/statistics.
7. Download the resulting layout as SVG.
8. Open/import that SVG in CorelDRAW.

This stage does not directly read the current CorelDRAW selection or automatically move original Corel objects. It is a practical no-VSTA route for validating nesting and layout.

### Stage 2 — Optional direct CorelDRAW bridge

After Stage 1 is stable, investigate a separate Windows desktop bridge that controls CorelDRAW through its supported external automation/COM object model. Keep that bridge outside the nesting engine and outside the HTTP job API.

This route must be verified against the user's installed CorelDRAW version before implementation. Do not assume JavaScript scripts can create the UI or that every Corel installation exposes the same automation interfaces.

### Stage 3 — Distribution

Package the local UI and nesting service as a Windows application so end users do not need to install Node.js or run terminal commands. This is separate from Corel's VSTA add-on packaging.

## Non-negotiable nesting requirements

- Fabric roll width is user-configurable; 150 cm may be a default only.
- Fabric roll length is user-configurable; do not hard-code a fixed length.
- Support mm and cm in the UI; use millimeters internally.
- Pattern rotation must be disabled: every placement must preserve the source orientation (0 degrees only).
- If a pattern cannot fit without rotation, report it as unplaced. Never rotate it to force a fit.
- Preserve pattern identity and quantity in the result.
- Keep original input files unchanged; produce a separate output layout.

## Boundaries

- The nesting engine and HTTP API remain independent of CorelDRAW.
- The standalone UI is a client of the existing HTTP API; it must not duplicate nesting logic.
- The no-VSTA Stage 1 uses SVG file exchange and must clearly communicate this limitation.
- Do not delete or rewrite `corel_addon/` until the standalone workflow is working and tested.
- Do not describe the standalone UI as a native CorelDRAW plugin. It is a companion application until a direct bridge is implemented.

## Acceptance checks for Stage 1

- User can import one or more SVG pattern files.
- User can enter custom roll width and length.
- User can enter spacing and edge margin.
- User can set quantity per pattern.
- Preview and result report placed/unplaced counts, used length, and utilization.
- A test with a piece that only fits after rotation confirms it remains unplaced.
- Output SVG opens in CorelDRAW and preserves each piece's original orientation.
