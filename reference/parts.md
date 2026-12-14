# Scene parts

Each entry in `scene` has `part`, `id` and `params`.
It may also have `zone` or `sign` (a click opens it), `visible` (a `[from, to]` window on the 0-1 timeline) and `label` (`{text, at, visible}`).

- "geology" parts move with the rock when it is buried, tilted and folded.
- "world" parts stay fixed, such as the sea or what lies on the land surface today.
- "modifier" parts change other parts.

| Part | Kind | Draws | Params (? = optional) |
|---|---|---|---|
| `layerBlock` | geology | Stacked rock layers in a cut-away block | layers: list of { id: text, name: text, thickness: number > 0, colour: #rrggbb, texture: "massive" or "pillow" or "tuff" or "sediment" or "sulfide", zone?: text } |
| `cutFace` | geology | The cut faces of a layerBlock, textured per layer | block: text, faces: list of "front" or "right" |
| `seaSurface` | world | The sea surface above the block | opacity: 0-1 |
| `seaFloor` | world | The sea floor, with depth colour | roughness: number >= 0 |
| `heatSource` | geology | A glowing intrusion or magma chamber | center: [x, y, z], radius: number > 0, glow: [from, to] in 0-1 |
| `fault` | geology | A fault plane with an offset over a time window | a: [x, y, z], b: [x, y, z], depth: number > 0, offset: number, offsetWindow: [from, to] in 0-1 |
| `fluidFlow` | geology | Particles moving along paths, coloured from cold to hot | paths: list of list of [x, y, z], count: whole number 1-5000, speed: number >= 0, hot: #rrggbb, cold: #rrggbb |
| `vent` | geology | Chimneys with black or white smoker plumes | position: [x, y, z], chimneys: whole number 1-12, height: number > 0, plume: "black" or "white", collapse?: [from, to] in 0-1 |
| `bodyShell` | geology | Nested closed shapes (lens, mound, pipe, cone) with zone colours | shape: "lens" or "mound" or "pipe" or "cone", center: [x, y, z], size: [x, y, z], shells: list of { zone: text, scale: number > 0, up to 1, colour: #rrggbb } |
| `pipe` | geology | A pipe-shaped network of veins, such as a stockwork | top: [x, y, z], bottom: [x, y, z], radius: number > 0, veins: whole number 1-2000, colour: #rrggbb |
| `ice` | world | An ice sheet that moves across the block over a time window | thickness: number > 0, direction: [x, z], window: [from, to] in 0-1 |
| `tillTrain` | world | A fan of till with boulders, spread downstream by the ice | source: [x, z], direction: [x, z], length: number > 0, spread: number > 0, boulders: whole number 1-5000, iceArrow?: true or false |
| `gossan` | world | A rusty weathered cap where sulfide reaches the surface | center: [x, z], radius: number > 0, colour: #rrggbb, window?: [from, to] in 0-1 |
| `surveyOverlay` | world | An anomaly map on the surface, with an optional profile above it | kind: "em" or "gravity" or "till-geochem" or "soil-geochem", center: [x, z], radius: number > 0, amplitude: number > 0, profile: true or false, label: text, others?: list of { center: [x, z], size: [x, z], amplitude: number > 0, label?: text }, window?: [from, to] in 0-1 |
| `drillHole` | world | A drill hole with logged intervals | collar: [x, z], dipDeg: number > 0, up to 90, azimuthDeg: 0 to 360, length: number > 0, intervals: list of { from: number >= 0, to: number > 0, zone: text, colour?: #rrggbb }, window?: [from, to] in 0-1 |
| `growth` | modifier | Grows another part over a time window | target: text, window: [from, to] in 0-1, mode: "scale-y" or "scale-xyz" or "reveal-down" |
| `deform` | modifier | Buries, tilts and folds all rock over a time window | tiltDeg: -90 to 90, axis: "x" or "z", foldAmp: number >= 0, foldWavelength: number > 0, window: [from, to] in 0-1, cover?: { beds: list of { id: text, name: text, thickness: number > 0, colour: #rrggbb, texture: "massive" or "pillow" or "tuff" or "sediment" }, window?: [from, to] in 0-1 } |
| `erosionCut` | modifier | Removes all rock above a level over a time window | fromY: number, toY: number, window: [from, to] in 0-1 |
