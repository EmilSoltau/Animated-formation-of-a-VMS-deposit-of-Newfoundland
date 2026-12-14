# Topic file

`topics/<id>/topic.json`, checked against `reference/topic.schema.json`.
Main fields:

- `id`, `title`, `oneLine` (what it is in one sentence), `summary`.
- `scene`: list of kit parts with parameters and zone or sign tags.
  An entry may have a `label`: `{text, at, visible}`.
  It puts a text label at the world point `at`, shown while the part shows.
  `visible` is an optional `[from, to]` window that limits it further.
  It replaces the label a part makes on its own root (for example a survey map label), so an author can move it.
  The point is fixed in the world: it does not follow the `deform` tilt or fold.
  The legend is a button on the 3D view that lists everything in the block at the current stage, with its colour.
  A click on a row lights that thing up and explains it in the selected card.
  Zones, signs and rock layers use their own names from the topic.
  Other parts (magma, fluid, fault, chimneys, sea, ice, drill hole) use general words, unless the topic's `legend` list replaces them.
- `chapters`: list of `{id, title, from, to}` on the 0-1 timeline.
- `stages`: list of `{at, from, title, text, camera, sources}`.
  `at` is the finished state of the stage.
  Next, Prev, stage links, deep links and reduced-motion play all land on `at`.
  `from` is optional and lies before `at`.
  While the timeline plays or is scrubbed, the caption shows from `from`.
  So a process that runs from `from` to `at` plays under its own caption.
  Pausing between `from` and `at` and then reloading the page lands on `at`, the finished state, because the address keeps only the stage id.
- `zones`: list of `{id, name, description, looks, formed, matters, minerals, elements, sources}`.
  `looks` (what it looks like), `formed` (how it forms) and `matters` (why it matters) are optional longer texts for the card.
- `legend`: optional list of `{item, name, note, looks, formed, matters, sources}`, for legend rows that are not a zone or a sign.
  `item` is a part id, `<block id>/<layer id>`, `<fault id>/fault`, or `/cover/<bed id>`.
  `name` is optional and replaces the general name.
- `minerals`: list of `{id, name, formula, colour, zones, sources}`.
- `elements`: list of `{symbol, role, zones, sources}`, where role is ore, by-product, pathfinder or alteration.
- `signs`: list of `{id, name, whatYouSee, howFound, why, matters, madeAtStage, shownAtStage, zones, sources}`.
  `matters` (why it matters) and `shownAtStage` (the stage that shows how it is found) are optional.
- `types`: sub-types of the phenomenon, with a pin colour each.
- `map`: extent and coastline data to use.
- `occurrences`: list of `{name, type, metals, status, lat, lon, note, sources}`.
- `limits`: list of simplifications, required, at least one.
- `sources`: list of `{id, cite, short, url or path, checked}`.
  `short` is optional, an author-year form such as "Piercey and Hinchey 2012".
  The stage panel shows short links with the full citation as a tooltip.
  Without `short`, the page makes one from `cite`.
  The Limits tab lists the full citations.

Rules the validator enforces:

- Every stage, zone, mineral, element, sign and occurrence lists at least one source id that exists in `sources`.
- Every sign has a `why` and a `madeAtStage` that exists.
- At least one limit.
- A stage `from` is not after its `at`, and it is after the `at` of the stage before.
  The first stage has no `from`.
- At most 8 bodyShell parts, 4 shells per body and 12 layers, the limits of the section faces.
- Every zone is drawn by a scene part (its tag, or a layer, shell or drill interval).
  Every sign is tagged on a part that shows at or after its `madeAtStage`.
  So every zone and sign can be clicked in 3D.
- Ids are lowercase letters, digits and dashes.
- Placeholder sources from the demo topic (example.org or example.com URLs, a cite that starts with "Test source") are rejected.
- No em dash anywhere in the text.

A source is `checked: true` only when someone has read the part that supports the claim.
