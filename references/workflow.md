> Copyright © 2026 Arya Isnaidi. Licensed under the MIT License — see [LICENSE](../LICENSE).

# Workflow

Eight steps, in order, plus two optional sections that carry no number (Motion, Share video). Read this file in full before step 1. The "Before you start" provider detection in `SKILL.md` runs before step 1 and costs nothing.

## 1. Get the screen in front of you

Judge the screen by how it renders, never by reading the code alone.

- **A codebase:** locate the components behind the screen, start the dev server (or open the HTML) and grab a screenshot. Keep a full-page screenshot of the original at 1440 px wide (`before.png`). Step 7 compares it with the result.
- **A website address:** download the page into a local HTML copy and do every edit there. Read its logo and colors from that local copy. Do not call `limora_preview_website_brand` here: it is a Limora call, it sends the address to Limora, and its price is not recorded. It may run only as a priced processing line in the confirmed plan (step 4).
- **Only an image:** recreate the screen in a single HTML file, matching it as closely as you can. That file becomes your starting point.

When you started from an address or an image, explain in the report that the output is a mock-up in code, ready to pass to the developer of the real site.

## 2. Find the insight

Read what the screen says the product does. Then answer three questions in one line each:

- **Who** uses it, in plain words. "A bakery owner", not "SMBs".
- **When and where** they use it. This is usually where the idea is. Bakers work at 3am, so a bakery dashboard can live at night. A travel app is opened in a queue at the airport.
- **What objects** fill their day. A bakery has a rolling pin, a cargo bike, a bread box and an oven. A design tool has pencils, swatches and a cutting mat.

The objects become the icons. The when and where becomes the banner scene, and the other moments of their day become the rest of the pictures. The idea comes from the product's real life, not from design trends.

## 3. Name what's borrowed, then agree a direction

### 3a. Name what's borrowed

Write down each borrowed part and where it sits on the screen. The usual suspects:

- Icons from a stock icon library, or emoji used as icons.
- A hero or banner made only of a gradient, glow or blurred blobs.
- Empty states with nothing in them but grey text.
- Image areas filled with a gradient, a placeholder or a big emoji: card covers, step illustrations, feature visuals, avatars.
- Stat cards that are all identical, with no picture or hierarchy.
- Colors that have nothing to do with the product (purple and blue on a bakery).
- Copy that could sit on any product ("Supercharge your workflow ✨").
- Neon glows, gradient text and pulsing dots on things that aren't live.

If the screen is already designed and only a few parts are borrowed, say so, keep its style, and only replace those parts.

Then list the **image slots**: every place on the screen where a real picture would do better than what's there. A landing page often has a dozen (icons, hero, three cards, three steps, an empty state, a footer scene); a phone screen may have three. This list is what step 4 plans and step 5 draws, so don't cap it.

### 3b. Collect references (optional, when P6 is connected)

Collect after step 2, once you know what the product is and what kind of screen this is:

- 4 to 8 real products in the same space and of the same kind of screen ("freelancer finance landing page", "bakery operations dashboard").
- 2 or 3 for each section that matters most on this screen (pricing, feature cards, empty states, onboarding steps).

Show them as numbered links with one line each on what it does well (layout, hierarchy, how pictures sit in the page, type), and let the user keep the ones they like. Use the kept ones to ground the directions below and the layout in step 6. Take their *approach*, never their screens, copy, logos or illustrations.

### 3c. Ask about the content (the content ask-gate)

Run this before the directions, for every section whose content or names the user does not know. The full rules live in `references/content-ask-gate.md`.

- **Trigger:** the user says they don't know what goes in a section or what to call its content — the typical case is a vibe coder who knows the product but not the words or pieces for that part of the page — or the agent cannot infer the content from the insight or the existing screen.
- **Ask for the user's own reference first.** A URL, a screenshot or image, a Figma link, or a few lines of text. Read it before recommending anything: it is the anchor for the section. If the reference and component.gallery disagree, the reference wins — say so and record the reference as the source of the pick.
- **Look up the component index, then map.** Open component.gallery's component index and find the one or two components whose pattern fits the section — the reference's pattern when one was given, the section alone when there is none. Examples that are on the live index: questions fit Accordion, customer words fit Quote, a set of choices fits Tabs, a long list fits Pagination, a picture gallery fits Carousel. Do not assume a component exists: a pricing section needs a lookup first. If nothing fits or the mapping is unclear, say so and ask the user which component the section feels like.
- **Fetch the component page** at `https://component.gallery/components/<slug>`, with the slug taken from the index. The page gives the pattern: its structure, the names design systems give it, its markup and its usage guidelines. It does not give the product content that goes inside.
- **Present 3 to 5 recommendations**, numbered, one line each — what the component is called, how it is built, when it is the right choice — shortlisted for this product's insight first. When the user gave a reference, present the recommendation that matches it first, named as "like your reference", with the others as alternatives. Add what this product could put in it as your own suggestion, labelled as yours, not as something the site says. **Always offer "choose your own" and "write it yourself"**: the user may name the content themselves, mix two patterns, describe something else, or write the section's content in their own words — capped at 3,000 characters per section, and never truncated silently (over the limit, ask the user to pick the part for this section).
- **Record the pick as the section's content spec** — the name, the kind of content it holds, the pattern it follows, who made the pick, and where the recommendation came from (the user's own reference, component.gallery, a reference MCP, the insight alone) — before building.
- **Then collect the real content.** A pick of "FAQ" or "customer quotes" is not the questions or the quotes. Take them from the user's reference when one was given, from the product (the existing screen, the codebase, the user's own material), or ask the user for them. If neither has them: build with stand-ins marked `data-assumed` and listed in the report, or leave the section out. Proof — reviews, quotes, customer names, statistics, figures — is never stood in; without the real thing, that section is left out.
- **Skip is not silence.**
  - *Skip:* the user hands the choice over in words ("just pick something", "just do it", or the equivalent in any language). Pick the recommendation that fits the insight best, say which one and why, and tell the user they can correct it now or at the next stop.
  - *Silence:* the user does not answer the question. Make no pick. Restate the open question once at the next stop. If it is still unanswered, build the section from the product's own real content only, or leave it out and report it as undecided.
- **Never invent section content.** No path above ends in content the agent made up and presented as real.

Sections whose content is already known skip this step entirely.

### 3d. Write the directions and stop

Write three or four directions. If you collected references, ground each direction in one or two of them and name which. Each one is a short block:

- **Name:** two words that sound like the product's daily life.
- **Palette:** page color, two or three illustration colors, and one accent for actions.
- **Drawing:** outline weight, shading and shape, in one line.
- **Type:** one heading face and one text face, by style.
- **Banner:** the scene in one sentence, with the side kept empty for the headline.
- **Sample icon:** one object, described.
- **Signature:** a tiny recurring detail that belongs to this business alone (steam curls over anything fresh, a ticket stub for each order).
- **Scroll moment (landing pages and heroes only):** one sentence saying what scrolling does on this page ("scrolling cranes the camera from the shopfront to the watch on the counter"). If the user does not know it, ask for it in the ask-gate (3c) with the pattern menu in `references/design-quality.md`. A page that needs none of the patterns is a quiet page — say so, and do not force a scroll effect onto it.

Make the directions genuinely different in mood. One safe, one crafted, one playful, and one that comes straight from the insight (the night shift).

**The taste layer.** When design-taste-frontend is installed, the direction is set through it, not by taste: write the kind on the plan's first line (software, gaming, tech hardware, product, service, place — `SKILL.md` section 1 of design-taste-frontend), then deal the palette and the type pairing (`start.mjs deal --page <kind> --trade <trade>`, take the first; the client's own colours go through `start.mjs brand`), and deal the hero (`assets/layout/deal.mjs --type <page type>`). Write the deal results on plan line 2. The palette and pairing from the deal are the direction's palette and type; the three or four directions above are moods inside that deal, not replacements for it.

Ask the user to pick a direction, using the question tool if you have one. This stop also shows the content picks from 3c, so the user can correct any of them here. The image plan is not part of this stop: it is written and confirmed in step 4.

Once they pick, find **one real reference** for the drawing style: from the references you collected if one fits, otherwise from the reference tool if one is connected, otherwise describe a well-known product that draws this way. Copy the reference's *approach* (line, shading, color mix, how objects sit on tiles), never its drawings.

Don't skip this stop unless the user already said "just do it" (or the equivalent in any language), or the run is unattended. In that case pick the direction that fits the insight best, say which one and why, and let the user correct it now or at the plan stop. Changing direction after the images exist costs credits.

## 4. Plan the assets

Turn the image slots from step 3a into the asset plan, in the direction the user picked. One line per asset, with five fields:

1. **What it shows** — the object or scene, in plain words, tied to the insight.
2. **Provider** — the primary provider from the registry (P1–P5), named by its code. When Limora is not connected yet, write `P1 (pending connection)`.
3. **Fallback chain** — the next providers in order, from the table in `providers.md`, with the cost of each hop written beside it.
4. **Cost** — credits or money, per the provider's own current terms. Confirm Limora's current prices first (`providers.md`, P1); a `P1 (pending connection)` line is priced as an estimate and marked as one. Unknown cost means the asset is not planned until its cost is known.
5. **Shape** — aspect ratio and size, the same for every image of the same kind (all three cards `4:3`, all steps `1:1`).

Order: icon sheet first, hero second, then card images, step illustrations, empty states, feature visuals, avatars.

**Processing lines.** Under the assets, add one line for every paid call that is not a drawing, each with its cost:

- splitting an icon sheet with `limora_split_icon_set`, when the sheet will be made with `asset_type: "icon_set"`;
- `limora_remove_background`, when icons must float on any background;
- `limora_create_project`, when no Limora project exists for this product;
- `limora_preview_website_brand`, when the user wants it for a website address (say that it sends the address to Limora);
- `limora_generate_video`, only if the user already asked for motion.

A processing tool whose price is not recorded in `providers.md` gets a line only after its current price is confirmed. If it cannot be confirmed, leave the tool out and use the free route named there. Cutting a sheet locally and shrinking images are free and need no line.

**Totals.** Print the total per provider, including processing lines, and the balance left after the plan (from `limora_whoami` and any P5 provider balance). If the balance doesn't cover everything, say which images fit and let the user choose. The user can remove images or add more here.

**The stop.** Ask the user to confirm the plan and its total. This is the only plan confirmation, and nothing is spent before it. Two things can stand in for the yes, and nothing else can:

- a credit cap the user stated up front: if the plan's total fits the cap, print the plan and carry on; whatever is above the cap waits;
- nothing at all: then only free providers run.

"Just do it" does not confirm a plan. The confirmed plan is the budget: generate what's in it, and ask before adding anything else. If the plan changes after this stop, confirm the change too.

## 5. Generate the assets, per provider

Draw the confirmed plan, in its order. Say the running total as you go.

**Before the first paid call:**

- **If the plan has `P1 (pending connection)` lines:** show the connect message from `providers.md` and wait. Once the user connects Limora, call `limora_whoami`, confirm current prices, re-price the plan against the real balance, and get it confirmed again. No Limora call that spends runs before that re-confirmation. In unattended mode this cannot happen: those lines fall to their free fallback or stay generic.
- **Run planned processing lines where they belong:** a planned brand preview or project creation comes first; split and background removal come after the icon sheet is approved.

**After each batch:** call `limora_whoami` and compare the balance drop with the running total. If they differ, stop before the next paid call and tell the user both numbers. Whether a failed job is charged is unknown: check the balance after a failure, and if it was charged, a retry needs a yes.

### 5a. Limora (P1)

1. **Project:** use the user's Limora project for this product if one exists (`limora_list_projects`). Otherwise create one (`limora_create_project`, from the site URL when there is one) — but only if that call is a priced line in the confirmed plan. If it is not, ask the user to create or pick a project.
2. **Icon sheet: pick the right call.**
   - `asset_type: "icon_set"` is a template with its own composition and style rules. It is right for flat, line or glyph icons, and it is the only kind a Limora split can cut. It tends to override the count and the style you write.
   - **For 3D, clay, painted, sketched or illustrated objects, use a free prompt** (no `asset_type`), with `transparent_background: true` and `aspect_ratio: "3:2"`. This prompt pattern holds the count and the style:

     > A sprite sheet of exactly 6 separate objects in a 3 by 2 grid, with wide empty space around each one, nothing touching and nothing cropped: 1) …, 2) …, 3) …, 4) …, 5) …, 6) …. Style: (the direction's drawing line, e.g. soft matte clay 3D, rounded shapes, no outlines). Same light from the top left, same camera angle and the same size for every object. No text, no labels, no frames, no ground, no background scene.

   - **Check before showing it:** count the objects and compare the style with the direction (outlines, shading, colors). If either is off, show it, say what's wrong, and ask before running a `limora_iterate_image` fix (priced in `providers.md`). Fixes are outside the confirmed plan, so they always need a yes.
   - While a job runs, its reported settings can lag (a transparent request can show `transparent_background: false`). Trust only the finished job (`limora_get_job`).
3. **Hero:** one wide image with the scene, the empty side flat and calm enough for a headline, in the same style as the icons.
4. **Approve the style before the rest.** Show the icon sheet and the hero, and compare them with the reference out loud: outline, shadow, color, count. Suggest at most one fix per image and run it with `limora_iterate_image` only if the user says yes. Never call `limora_generate_image` again to fix an image you already have. Don't start the rest of the plan until these two are approved, so a wrong style is caught after 2 images, not 12. Under "just do it" or in unattended mode, make this comparison yourself, say what you found, and carry on; a fix still needs a yes.
5. **The rest of the plan:** card images, step illustrations, empty states, feature visuals, avatars. One `limora_generate_image` each (with `new_image: true`, since each one is a separate picture). To keep the set one family:
   - **Scenes (card covers, other landscapes or rooms): no reference image.** A reference makes the model copy the hero almost as is (the same hut, the same framing) and can bring back the hero's shape instead of the one you asked for. Keep the family through words: repeat the hero's style sentence word for word (medium, light, palette, line), then describe a scene that is clearly different.
   - **Objects (step pictures, empty states, spot illustrations): the approved icon sheet or hero as `reference: { asset_id }` helps,** because a small object can't copy a whole scene. Still repeat the style sentence.
   - Set `aspect_ratio` on every call, the same for every image of the same kind, and check the returned size: if a card came back in the hero's shape, it was copied, so say so.
   - Make each picture show something different from that part of the product's day, never the hero again with small changes. Three trip cards are three different places; three steps are three different moments.
   - Spot pictures that sit on the page (steps, empty states) usually want `transparent_background: true`; covers and scenes that fill a frame don't.
   - Check each one against the hero before moving on: style, shape, and that it isn't the hero again. If one drifts, show it and ask before a `limora_iterate_image` fix: the plan is the budget, and a fix is an addition. In unattended mode, list the drifted images in the report instead of fixing them on your own.
6. **Waiting for images.** A generation takes about 1 to 2 minutes. `limora_generate_image` returns either the finished image or a job; poll a job with `limora_get_job` about every 30 seconds. Start every image of a batch before polling: the queue runs 4 at a time on Starter and 8 on Pro, so a batch of 8 takes about as long as one. Don't script a sleep loop (many hosts block it); keep working on the page between checks, or simply call `limora_get_job` again.
7. **Split the icons.**
   - A sheet made with `asset_type: "icon_set"` and never edited: `limora_split_icon_set`, if it is a line in the confirmed plan. If it is not, cut the sheet locally instead.
   - Anything else (a free-prompt sheet, or any sheet after `limora_iterate_image`, which loses the icon_set type): download the sheet and cut it locally, for free, with a plain script the agent runs explicitly by hand. Cut by transparency or by the sheet's background color, pad each object to a square, write one PNG per object, top row first. Open every file and check it holds exactly one whole object.
   - If the icons will sit on colored tiles, they can stay as drawn. If they need to float on any background and the sheet wasn't transparent, `limora_remove_background` is the tool — but only as a priced line in the confirmed plan. Its price is not recorded in `providers.md`; if it could not be confirmed, keep the icons on colored tiles.
8. **Shrink before shipping.** Limora returns full-size PNGs of 4 to 7 MB each, so a set of 12 weighs 60 MB or more. Shrink them before they go into the app, and keep the originals out of it. Use 512 px max for icons, 1200 for cards and step pictures, 2400 for a full-width hero. Prefer WebP when the tooling for it is installed, optimized PNG otherwise. Name the files after what they show (`orders.webp`, `hero.webp`).

### 5b. Other image providers (P5)

Read the provider's own documentation first: tool names, cost, sizes, aspect ratios, style controls. Then apply the same family rules as 5a step 5: repeat the direction's style sentence word for word, keep one aspect ratio per kind, approve the first two images (the closest thing to an icon sheet and a hero) before drawing the rest, and check each image against them. A provider that cannot hold the style is dropped from the plan and reported as dropped, with the fallback used instead.

### 5c. Icon library (P3)

Resolve icons through the installed design-taste-frontend's `icons.mjs` when it exists (`find`, `fetch`, `scan` last). Otherwise use the project's own icon setup. Never draw a look-alike of a real logo; name the tool in type instead. Record every icon's set, source and licence in the report's credits, with the pins read from the installed skill.

### 5d. Local fallback (P4)

Hand-write the SVG in the project's own code, in the direction's drawing line and palette. Keep it simple and geometric. Label it as a local fallback in the report. Never use it for the hero.

### 5e. When a provider fails

Use the asset's fallback chain, in order.

- **A free hop** (to P3 or P4): take it and say so in the running total ("empty state fell back from Limora to P4: out of credits").
- **A hop that costs money** (to P5, or to P1 from P5): stop and ask first, with the hop's price from the plan. It spends on another account at another price, so the announcement alone is not enough. In unattended mode, do not take it: use the next free hop, or leave the slot.

If every provider in the chain fails or is declined, leave the slot as it was and list it in the report as still generic, with the reason. Never invent a picture, never reuse the hero with small changes, never fill a slot with a gradient and call it done.

## 6. Rebuild the screen around the assets

Keep the product's features, content and section order. Change how it looks. If the user kept references at the start, follow their layout and hierarchy approach for each section. **Build each section with the design that was already decided**: the content spec from the content ask-gate — the component pattern the user picked, what it is called, how it is built — filled with the real content collected for it and adapted to the agreed direction. The spec was recorded in the user's language; translate it into the page's language as you build it. Never swap in a different component after the pick without asking.

**If a section's content is still undecided when the rebuild reaches it,** stop at that section and run the ask-gate there (`references/content-ask-gate.md`) instead of inventing content to fill the gap. This re-run has its own correction point, because the direction stop has already passed: after building the section, show it to the user with the pick named, before moving on to the next section. On an explicit skip the agent picks, announces it, and the same showing is where the user corrects it. A correction that needs a new picture is a fix and needs a yes.

- **Every image in its slot:** card covers fill their frame edge to edge, step illustrations sit above their step, the empty-state scene replaces the grey sentence.
- **Icons everywhere the product names a thing:** the navigation, the stat tiles, the quick actions and the empty states. Spare icons from the set make the best empty states (a rolling pin for "No special orders tomorrow").
- **Banner on top**, with the headline and at most two buttons on its empty side. Measure its empty side before placing text on it: sample the real edge color of the hero file and use that exact hex for the background behind it, never the hex from the prompt, so the seam disappears. If the side is not flat (a photo, a sky, a gradient), fade the image's edge into the background instead of matching one color.
- **One accent color**, from the drawings or from the direction you agreed. If it doesn't appear in the hero, make sure it shows somewhere in the pictures (the icons, a card) so it doesn't feel pasted on. Use it for the main action and the active state, and nothing else.
- **Neutrals tinted toward the banner's palette**, not pure grey. Text, borders and cards all come from those tints.
- **Calm chrome:** no glows, no gradient text, no emoji labels, no pulsing dots unless something is really live. Shadows are soft, or the reference's hard offset shadow, used the same way everywhere.
- **A spacing scale** of 4, 8, 12, 16, 24, 32, 48 and 64 px, and nothing in between.
- **Type:** the two faces from the direction, at most five sizes.
- **Copy:** specific to the product and short, in the existing page's language. "Good morning, Léa. 142 orders today." beats "Welcome back! 👋". Follow design-taste-frontend's copy rules when it is installed: the h1 names the category, one hard fact on the first screen, buttons as a verb plus an object, no slop words, no invented proof.
- **Data that tells one story:** the orders, the schedule and the deliveries refer to each other (Café Lumen's 40 croissants come out of the 6:00 batch).
- **Layout:** when design-taste-frontend is installed, its layout rules apply — one section per screen, equal edges, the hero alone on the first screen, every visual rendering at 1440, 1024, 768 and 390, no caption under any image. When it is not installed, keep the same shape by hand and verify it with the manual checklist in `gates.md`.
- **Design defaults and the scroll moment (landing pages and heroes):** build the agreed scroll moment with one pattern from `references/design-quality.md` (film, layered stage, drawn path, reel, type move, reveal, video hero), and follow its defaults wherever the direction and the installed taste-skill leave a value unset — tinted ground (ink, not black; paper, not white), one accent, the type and shape rules, the motion curves, one scroll loop, frames for scrubbing, downloaded media in two cuts. Never force a scroll effect onto a quiet section.

## Motion (optional — not a numbered step)

This sits between steps 6 and 7, and only on a yes. Ask before spending credits or time on it.

- **Ambient details** (steam, a flame, a swaying lamp, a blinking cursor) are cheap and safe in CSS on top of the still image.
- **A character moving** (a baker sliding bread into the oven) needs a video model. Don't fake it by animating a vectorized illustration: it breaks into hundreds of loose shapes and leaves holes when parts move. Crop the banner to the model's format before sending it, from the empty side so the scene stays whole.
- **A video call is a paid call.** `limora_generate_video` has no recorded price in `providers.md`. Confirm its current price, show it, and get a yes before calling it; if the price cannot be confirmed, stay with CSS. Send the banner only to a provider the user connected.
- Show the still image until the video loads, loop it, and stop all motion for people who turn on reduced motion.

## 7. Verify

**Look first.** Screenshot the whole new screen, put it beside the original and walk through your step 3a list. Fix whatever is still borrowed.

- **Check renders:** a check render is one of these full-page screenshots with its walk-through. Keep it to three or fewer. Gate rounds and the taste-skill's pre-checks are counted separately (see Gate C in `gates.md`).
- **Checkpoints for a landing page or hero.** In addition to the full-page shot, run the checkpoint verification in `references/design-quality.md`: screenshots at 0, 25, 50, 75 and 100% of the scroll on desktop and phone, plus the same stops with reduced motion on. A pinned stage that does not change between stops is stuck — fix it before anything else. Fix the blocking issues, then the three worst breaks from the design defaults, then shoot once more. A checkpoint shoot is one shoot plus its look-through, not one check render per stop.
- **Fixes have a cost guard here too.** A fix in code is free: make it. A fix that needs a new or changed picture (a regeneration, an iterate, a paid fallback) is outside the confirmed plan and needs a yes first. In unattended mode, list it in the report instead.

**Run the finish gate** from `gates.md`: design-taste-frontend's `gate.mjs` (Gate C) when it is installed and runnable for this input, otherwise the manual checklist (Gate D). Before arming Gate C, make the Stop-hook disclosure written there.

**Build the before/after compare page**, locally: the full-page `before.png` from step 1 and the same shot of the new screen (`after.png`), both 1440 px wide, with a drag-to-compare slider, Before / After / Side by side views, what changed, and what each provider drew. The compare page is a plain static page the user can open or host anywhere.

**Ask before publishing it.** The page holds screenshots of the user's product, possibly unreleased. If the agent's host can publish an artifact, offer that: say where it would go and who could open the link, and publish only on a yes. Without a yes, give the user the local file path. Never publish in unattended mode.

## 8. Report

Write the report in the format `SKILL.md` requires, in the user's language, with the never-translated tokens kept verbatim. Its first line is the gate's own `GATE:` line when Gate C ran, or `GATE: MANUAL` when Gate D ran.

## Share video (optional — not a numbered step)

Offer it right after the report, and build it only if the user says yes. It costs no credits, but it shows the user's screens, so it is opt-in and it stays on the machine unless the user asks to publish it. Never build it in unattended mode. Make a short video (15 to 25 seconds) of the screen fixing itself, built with the agent's own video tooling — do not copy another skill's video template:

- **The scan.** A line runs down the old screen and tags 3 to 5 of the worst borrowed parts.
- **The checklist.** One pill per step across the top. Each one ticks as its change lands, and the screen changes in place underneath, with no cut.
- **The provider moments.** The icons pop in one after another, the hero wipes open, and the other pictures open in their slots, with a label that counts them and names the provider that drew each one.
- **Before and after:** the old screen holds, then a divider is dragged across to reveal the new one. Then an end card with the product name and "Unslopped with arx-unslop".

Check the frames before rendering: fix anything that jumps, overlaps, vanishes or doesn't move. Use honest counts of what changed in every label.

