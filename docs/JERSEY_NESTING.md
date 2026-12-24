# Jersey roll nesting

## Supported workflow

The plugin nests selected vector garment objects on a configurable rectangular
fabric roll using OpenNest (`nfp_nest`). The engine uses the actual SVG contour
tree, including concave polygons and holes.

- Fabric width and length are entered in centimeters.
- The initial width is 150 cm, but it is only a default.
- Pattern spacing and edge margins are entered in centimeters.
- Pattern rotation is permanently fixed at 0 degrees.
- Patterns are never mirrored or scaled.
- Apply duplicates the original selected CorelDRAW objects and translates copies
  only. Original objects are not changed.
- Finite roll mode prevents multiple roll sheets from being opened.
- Parts that do not fit remain listed as unplaced.

## Server contract

Jersey jobs use `input.format: "svg"`, `units: "mm"`, and
`input.bin.mode: "finite"`. The public request should set `config.rotations`
to `1` or `[0]`; the built-in adapter always passes a fixed 0-degree
orientation to OpenNest and normalizes placement angles to zero.

## CorelDRAW

The addon currently supports CorelDRAW Graphics Suite 2025 (VSTA). Corel
applications use `.NET Framework 4.8`. The current source layout is:

- `VstaMacro.cs`: VSTA entry, WinForms interface, HTTP job lifecycle
- `Contracts/CorelGateway.cs`: selection SVG export and placement application
- `Runtime`: temporary runtime loaded by the stable VSTA loader
- `src/geometry/engines/opennest.mjs`: C++ OpenNest adapter
- `native/opennest`: vendored NFP/genetic-algorithm engine

## Build prerequisites

- Windows 10 or 11
- Node.js 20 or newer
- Visual Studio 2022 Build Tools or Visual Studio 2022
- Desktop development with C++
- .NET Framework 4.8 targeting pack
- Visual Studio Tools for Applications enabled in CorelDRAW

CorelDRAW is not required to build or run the Node tests. It is required for
manual runtime testing of the VSTA addon.
