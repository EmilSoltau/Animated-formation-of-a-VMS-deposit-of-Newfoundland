---
name: geo-lab
description: Use when the user asks to show, depict, draw, visualise or animate a geological phenomenon, rock process or ore deposit type, asks "how does X form", or asks what a prospector looks for when searching for a deposit type (for example "show me what a VMS of Newfoundland looks like", "animate how a porphyry copper deposit forms"). Builds or rebuilds an offline interactive 3D teaching page.
---

# geo-lab

geo-lab turns one geological phenomenon into one offline HTML page.
The page is built from `topics/<id>/topic.json` by `tool/geo-lab.mjs`.
The work that matters is the science and the pictures, not the code.
So every claim comes from a source that was read, and two separate reviews check the text and the screenshots before the user sees the page.

## Where things are

`<root>` is the folder that holds this file.

- Topic format: `<root>/reference/topic-format.md`, with the schema in `reference/topic.schema.json`.
- Scene parts and their params: `<root>/reference/parts.md`.
- A topic that uses every part and option: `<root>/reference/demo-topic.json`.
- A finished topic: `<root>/topics/vms-newfoundland/topic.json` and its `sources.md`.

## Commands

The tool needs only Node.js 22.12 or newer.
Write `node "<root>/tool/geo-lab.mjs"` in place of `geo-lab` below.

| What | Command |
|---|---|
| Check a topic file | `geo-lab validate --topic <id>` |
| Make the page | `geo-lab build --topic <id> --out <file>.html` |
| Make the page, test it and save pictures | `geo-lab check --topic <id> --out <file>.html` (pictures in `<file>-shots/`) |
| Get the browser that `check` needs, once | `geo-lab setup` |
| Make a coastline for the map | `geo-lab clip-coast --name <name> --extent <west,south,east,north>` |
| Windows path of a file (on WSL) | `wslpath -w <file>` |

Write the page to the user's working folder, not into `<root>`.

## Step 1: does the topic exist?

List `topics/*/topic.json` and read each `id`, `title` and `oneLine`.
Match the user's request against all three, not only the id.
For example, "a VMS of Newfoundland" matches `vms-newfoundland` by its title.
If one matches what the user asked for:

1. Make the page with `build`.
2. Return the path of the page.
   On WSL (`uname -r` contains `microsoft`), give the Windows path from `wslpath -w`.
3. Stop here.
   Do not redo the research, and do not change the topic, unless the user asks for a change.

If the user asks to change an existing topic, follow the steps below from the one that fits.

## Steps for a new topic

Make a todo for each step.

### Step 2: research, before any scene work

- Choose an id: lowercase letters, digits and dashes, for example `porphyry-chile`.
- Use open, reliable sources: geological surveys (USGS, GSC, state and provincial surveys), theses, open papers and field guides.
- Look for local PDFs in the user's Zotero folder.
  Read its path from `$GEO_LAB_ZOTERO`; if that is not set, ask the user.
  It is read-only: never write, move or rename anything there.
- Record a Zotero source by its citation and DOI (or URL), never by an absolute personal path.
  This holds for `topic.json` and `sources.md`.
  If a path helps, give it relative to the Zotero folder.
- Databases without a licence (for example MODS): cite single records only.
  Never copy them in bulk.
- Write `topics/<id>/sources.md` as you read.
  For each source: the full citation, the URL or path, the read status (full, part or not read), and each claim it supports with page numbers and where the claim is used (stage, zone, sign).
  Follow the shape of `topics/vms-newfoundland/sources.md`.
- Mark a source `checked: true` in `topic.json` only if you read the part that supports the claim.
  A source you did not read stays `checked: false`, or is left out.
- List the source figures you draw from in a "Figures" section of `sources.md`: source, figure number, page and what it shows.
  The picture review needs them.
- Only figures under an open licence may be saved, in `topics/<id>/figures/`.
  Note the licence of each one next to it in the Figures section.
  For any other figure, give the source and page only.

### Step 3: write topic.json

- Copy `reference/demo-topic.json` to `topics/<id>/topic.json` and change `id`.
  The demo uses every part and every option, so you start from a scene that works.
- Delete the demo sources (`src1`, `src2`) and add your own.
  The validator rejects placeholder sources (an example.org or example.com URL, or a cite that starts with "Test source").
- Fill in stages, zones, minerals, elements, signs, types, occurrences, limits and sources.
- Every stage, zone, mineral, element, sign and occurrence lists at least one source id.
- Every sign has `whatYouSee`, `howFound`, `why` and a `madeAtStage`.
  Also give it `matters` (why it matters to a prospector) and `shownAtStage` (the stage that shows how it is found).
- Give each source a `short` form, such as "Piercey and Hinchey 2012".
- At least one limit: say what the model simplifies.
- Map: if no file in `data/coast/` covers the area, make one with `clip-coast`.

Writing rules for all text:

- English, plain language, short sentences, common words.
- Your own words.
  Never copy sentences from a source.
- No em dash anywhere.
  Use "-".
  The validator rejects it.
- Write a hypothesis as a hypothesis ("is thought to", "one model says").
- Do not make an example stronger than the source.
  For example, say a deposit was found "by float" only if the source says that float came from that body.

### Step 4: build the scene

- Pick parts from `reference/parts.md` and set their params.
- Each stage shows one idea.
  The thing its caption names must be visible and framed by the stage camera.
- Timing: `at` is the finished state of a stage.
  When a process runs over a window (burial, tilt, erosion, ice), give the stage `from` at the start of that window and `at` at its end.
  Then the process plays under its own caption.
  `from` must lie after the `at` of the stage before.
- Give each sign its own stage in the last chapter, in the order a prospector would use them.
  Say what it shows, why it matters, what it can not tell, and why the next step follows.
  Set `window` on `surveyOverlay`, `drillHole` and `gossan` so each one happens in view.
  Put the survey over its real cause, and let it go (`visible`) before the next survey starts.
  If a survey has a well-known false target, show it with `others`.
- Use `deform` `cover.window` to show burial as its own step before the tilt.
  Give one bed in `cover.beds` per kind of cover, so the reader sees how the burial happens.
- Use `tillTrain` `iceArrow: true` so the ice direction still reads after the ice has gone.
- Give things that sit side by side colours that are easy to tell apart: alteration versus cap, fault versus exhalite, a stockwork interval versus the copper core (drill interval `colour`).
- A scene `label` moves or adds a text label at a world point.
  The point is fixed in the world: it does not follow the `deform` tilt or fold.
  So place it where the thing sits after the tilt, or limit it with `visible` to the stages before the tilt.
- The page has a Legend button that lists what is in the block at each stage.
  It is made from the scene, so it needs no extra work.
  Zones, signs and layers use their names from the topic.
  Other parts use general words, such as "Magma (heat source)" or "Moving fluid".
  The topic must replace those with its own text in the `legend` list: one entry per row, with `item`, `note` and `sources`.
  `validate` lists the valid `item` ids when one is wrong.
- Give every zone and every legend item `looks` (what you would see), `formed` (how it forms) and `matters` (why it matters).
  Write two to four short sentences each.
  Leave out `looks` or `formed` only where it makes no sense, such as for the sea.
  Say it when the block draws the thing at a false size or depth.
  These texts are claims too: each must be in a source, with its page in `sources.md`.
- Tag the part that shows each zone and sign (`zone` and `sign` on the scene entry, or a layer, shell or drill interval `zone`).
  The validator checks that every zone is on some part, and that every sign is on a part that shows at or after its `madeAtStage`.
  When a part has both a zone and a sign, a click selects the zone before the sign's `madeAtStage` and the sign from then on.
  The sign card then lists its zones as buttons, so the zone stays one click away.
  A sign on a survey overlay is picked by a click inside the anomaly's `radius`; a gossan or boulder there wins, except at the peak (inside half the radius).
- Limits: at most 8 bodyShell parts, 4 shells per body and 12 layers per layerBlock.
- If no part fits what you need to show, use the closest one and say so in `limits`.

### Step 5: validate

Run `validate` until it prints `OK`.

### Step 6: science review (separate agent, before the user sees anything)

The author never reviews their own topic.
Start a fresh general-purpose subagent with the Agent tool.
Give it the paths of `topic.json` and `sources.md`, and the source files or URLs.
Do not give it your opinion of the topic.
Ask it to:

- check every claim in the topic against the source and page given in `sources.md`, page by page;
- list each claim that is wrong, not in the source, or stated more strongly than the source (a hypothesis written as fact, an example that the source does not support);
- list each source marked `checked: true` that does not support what cites it.

Fix everything it lists, in `topic.json` and in `sources.md`.
If you disagree with a point, check the source again and write down why.

### Step 7: build and browser check

Run `check`.
If it says that it needs a browser, tell the user it downloads Chromium (about 150 MB), then run `setup` once.
It makes the page, opens it from disk, and reports console errors and network requests.
It saves a picture of every stage, with the legend closed and open (`legend-*.png`).
It also clicks every zone and sign in the 3D view, and lists those that can not be reached at any stage.
Fix each `PROBLEM` line.
Then open every picture yourself with the Read tool.

### Step 8: picture review (separate agent)

The author never reviews their own pictures.
Start a fresh general-purpose subagent with the Agent tool.
Give it the screenshot folder, `topic.json` and the source figures.
Ask it to check each stage screenshot for:

- zone order: does it match the source figures (for example, copper core at the base, zinc and lead above and outside)?
- is the thing each caption names visible and framed, or is it hidden, cut off or too small?
- are colours of different things distinct (alteration versus cap, fault versus exhalite)?
- play-mode timing: does each process animate under its own caption, not under the stage before?
  If not, fix the stage `from`.
- labels: do any overlap or point at the wrong thing?
- legend (`legend-*.png`): does every thing in the picture have a row, with a true name and a matching colour?

Fix what it finds.
Then run steps 5 and 7 again, and look at the new screenshots yourself.
Run the science review (step 6) again only if the fixes changed any claim in the text.

### Step 9: show the user

Return:

- the path of the page (the Windows path on WSL);
- the folder with the pictures;
- the limits of the model;
- the sources not read (`checked: false`), and any claim the reviews could not settle.

Ask the user if the page is right.
If they want changes, go back to the step that fits.

## Red flags: stop and fix

- You started the scene before `sources.md` had claims with page numbers.
- A source is `checked: true` but you did not open it.
- You are about to show the user the page before the science review ran.
- You judged the screenshots only from the test result, without looking at them.
- The science or picture review ran in your own context, not in a separate subagent.
- A caption names something the screenshot does not show.
- Text says "is" where the source says "may be" or "is thought to be".
