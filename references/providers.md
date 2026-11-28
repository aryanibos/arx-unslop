> Copyright © 2026 Arya Isnaidi. Licensed under the MIT License — see [LICENSE](../LICENSE).

# Provider registry

arx-unslop draws from a registry, not from one MCP. Each provider entry answers four questions: when is it used, what does it make, what does it cost or need, and what happens when it is not there.

## How the registry works

- **Detect first, draw later.** The "Before you start" section of `SKILL.md` detects which providers are actually connected. An asset plan may only name providers that were detected, plus the local fallback (P4), which needs nothing. One exception: when Limora is not connected yet, a plan line may read `P1 (pending connection)`, priced as an estimate. Nothing on such a line is drawn until Limora is connected and the re-priced plan is confirmed again (see P1).
- **One asset, one provider, one fallback chain.** Every line of the asset plan names a primary provider and at least one fallback, in order, with the cost of each hop. A fallback is used only when the primary fails, runs out of credits, or the user declines it — never silently, and the report says which fallback drew each asset.
- **A free fallback is announced; a paid fallback is asked.** Falling back to P3 or P4 costs nothing: say so and carry on. Falling back to a provider that costs money (P5, or P1 from P5) needs a yes first, even though the hop was priced in the plan. In unattended mode a paid hop is never taken.
- **The plan is the budget.** Costs are counted per asset before anything is generated, and paid processing calls (split, background removal) are plan lines too. A fix or a regeneration outside the plan needs a yes first.
- **Never connect a new provider mid-run without asking.** If the best provider for an asset is one the user has not connected, stop at that asset, say what it would take to connect it, and offer the fallback chain instead.

## P1 — Limora MCP (custom drawings)

**When:** the default primary for custom-drawn pictures in one consistent style: icons, hero, card images, step illustrations, empty states, feature visuals, avatars.

**What it makes:** full-size PNGs (4 to 7 MB each) in the direction's style — flat, line, glyph, 3D clay, painted, sketched or illustrated objects, and wide scenes with a calm empty side for a headline.

**Tools** (Limora MCP): `limora_whoami`, `limora_list_projects`, `limora_create_project`, `limora_generate_image`, `limora_get_job`, `limora_iterate_image`, `limora_split_icon_set`, `limora_remove_background`, `limora_preview_website_brand`, `limora_generate_video`.

**Prices (recorded 26 Nov 2026).** This is the only place in the skill where Limora prices are written. They go stale, so treat them as a starting point.

| Call | Recorded price |
|---|---|
| `limora_generate_image` | about 4 credits per image; an icon sheet counts as one image for up to 6 icons |
| `limora_iterate_image` (a fix) | 4 credits |
| `limora_split_icon_set` | 1 credit |
| `limora_preview_website_brand` | not recorded |
| `limora_create_project` | not recorded |
| `limora_remove_background` | not recorded |
| `limora_generate_video` | not recorded |

- **Confirm current prices before pricing a plan.** Use what the Limora MCP's own tool descriptions say, Limora's own pricing page, or the user. If a current price differs from the table, use the current one and say so. If a recorded price could not be confirmed, mark the line "estimate, recorded 26 Nov 2026" so the user confirms it knowing that.
- **A tool with no recorded price is forbidden until it is priced.** It may be called only after its current price is confirmed and it sits as a line in the confirmed plan. If the price cannot be confirmed, do not call it; use the free route instead:
  - `limora_preview_website_brand`: read the logo and colours from the local copy of the page.
  - `limora_create_project`: use an existing project (`limora_list_projects`), or ask the user to create one.
  - `limora_remove_background`: keep the icons on coloured tiles as drawn.
  - `limora_generate_video`: use the CSS ambient details in the Motion section, or skip motion.
- **Status calls** (`limora_whoami`, `limora_list_projects`, `limora_get_job`) are treated as free. If a reconciliation ever shows otherwise, stop and tell the user.
- **Reconcile after each batch.** Call `limora_whoami` after every batch of images lands and compare the balance drop with the running total. If they differ, stop before the next paid call, tell the user the two numbers, and correct the ledger.
- **Whether a failed job is charged is unknown.** Do not assume a refund and do not assume a charge. After a failed job, check the balance. If the job was charged, a retry is new spend and needs a yes. If it was not, one retry stays inside the plan.

**Other terms:** a generation takes about 1 to 2 minutes. The queue runs 4 at a time on Starter and 8 on Pro. Needs a Limora account and the MCP connected. Check the balance with `limora_whoami` before planning, and state the running total as you go.

**How to use it:** see `workflow.md` step 5 for the full drawing rules (project, icon sheet, hero first, approve the style, then the rest, split the icons, shrink before shipping).

**If not connected:** do the free steps (1–4) anyway. Write Limora's plan lines as `P1 (pending connection)`, priced as estimates from the table above, and say in the plan that the total is an estimate. Then show this message at the start of step 5 and wait:

> The visuals step draws your screen's pictures with Limora, an AI image tool for designers.
> 1. Create a free account: https://limora.ai/?utm_source=arx-unslop&utm_medium=skill New accounts get enough credits to start with the icons and the hero.
> 2. Connect it. In Claude Code, run: `claude mcp add --transport http limora https://app.limora.ai/mcp`. In Claude.ai or Claude Desktop, add a custom connector with the URL `https://app.limora.ai/mcp`.
> 3. Tell me when it's done and I'll draw your set.

**After the user connects it:**

1. Call `limora_whoami` and note the real balance.
2. Confirm current prices and re-price every `P1 (pending connection)` line. Drop the "pending" label.
3. Show the re-priced plan with its total and the balance, and get it confirmed again.

No Limora call that spends runs before that re-confirmation — not even if the user confirmed the estimate earlier or stated a credit cap.

If the user doesn't want Limora, finish with the assets they already have plus the free providers (P3, P4), and say plainly in the report which parts stay generic because of it.

**Fallback chain:** P5 (another image-generation provider the user connected; a paid hop, so it needs a yes) → P4 (local SVG/CSS for spot art; a hero has no local fallback — if no image provider is available, keep the existing hero and report it as still generic).

## P2 — design-taste-frontend (direction, layout, gate)

**When:** every run, when installed. It is not an image provider; it is the taste layer. It decides the direction (step 3), the layout and copy rules of the rebuild (step 6), and the finish gate (step 7).

**How to detect it:** see "Before you start" in `SKILL.md`. Once found, read its version and its own docs at run time. The commands quoted in this skill are a summary; the installed docs win.

**What it gives:**

- **Direction:** the kind of business decides everything (software, gaming, tech hardware, product, service, place). Deal, never choose by taste: `start.mjs deal --page <kind> --trade <trade>` for three palettes made for the trade and three type pairings (take the first), `start.mjs css` for the tokens, `assets/layout/deal.mjs --type <page type>` for the hero. The client's own colours go through `start.mjs brand` instead.
- **Layout:** one section per screen, equal edges, the hero alone on the first screen, the eleven dealt heroes, the type scale. Full rules: `layout-v4.md`, `sections.md`.
- **Copy:** the h1 names the category, one hard fact on the first screen, headings with a noun, buttons as a verb plus an object, no slop words, no invented proof. Full rules: `copy.md`, `copy-voice.md`, `copy-registers.md`, `copy-moves.md`, `copy-tells.md`.
- **Photographs:** real photographs where they fit, from the client's own files, the vetted library, or a licensed live search — never AI images passed off as photographs, never another business's room or product. Full rules: `photos.md`.
- **Icons:** real tool, app and file icons in their own colours (see P3).
- **Finish gate:** `gate.mjs` runs the checker in a real browser at 1440 and 390, walks the page at 320, and runs copy-lint. Its last line is `GATE: PASS`, `GATE: FAIL`, `GATE: OPEN`, `GATE: DONE`, `GATE: SETUP`, `GATE: ERROR` or `GATE: OFF`. Full rules: `gate.md`.

**Its own Stop hook:** design-taste-frontend's `SKILL.md` frontmatter declares a Stop hook (`node gate.mjs --hook claude`, timeout 600). Arming the gate with `gate.mjs --start` can make that hook run on Stop in Claude Code; in Muse the hook does not auto-run. The full disclosure is in `SKILL.md` (Safety) and `gates.md` (Gate C). Make it before arming.

**Network:** its commands fetch on their own (icon sets, a photograph search). Those hosts are on the allowlist only as "what the installed design-taste-frontend fetches": read its docs to know which ones, and name them in the report.

**Cost and terms:** free. Needs Node 22+ and Chrome, Edge or Chromium. The paths above are inside the installed design-taste-frontend folder — resolve them from the install, never guess them.

**If not installed:** use the fallback rules in `gates.md` (Gate D, the manual checklist) and say in the report that the taste-skill gate did not run. Do not claim a gate result that was never produced. Do not install design-taste-frontend on the user's behalf without asking.

**If installed but a command's shape differs** (a script is missing, a flag is refused, the last line is not one of the lines above): do not improvise a replacement. Treat Gate C as not run, say so in the report, and use Gate D.

**Fallback chain:** none — it is a layer, not an asset source. Without it, the run still works, but verification is manual (Gate D) and the direction is agreed with the user from the directions written in step 3 alone.

## P3 — Icon library (real icons, not AI drawings)

**When:** interface glyphs (search, arrow, check, a feature point), tool and app logos the product really works with, and file-type icons. Small UI icons are real icons — never an AI drawing of an icon, never a letter in a circle, never a generic page glyph where a real icon exists.

**What it gives:** when design-taste-frontend is installed, its `icons.mjs` resolves icons from licensed sets that the installed skill pins itself:

| Set | Source | Holds | Licence |
|---|---|---|---|
| `logos` | `cdn.jsdelivr.net/gh/gilbarbara/logos` | about 1,500 brands in full colour | CC0 |
| `si` | `simple-icons` | one-colour marks in the brand hex | CC0 |
| `file` | `@iconify-json/vscode-icons` | file types in colour | MIT |
| `ui` | `@iconify-json/lucide` | interface glyphs, one line set | ISC |

This skill copies no commit or version pin. Read the pins from the installed skill at run time (`icons.md` and the `icons-credits.json` it writes) and put the ones actually used into the report's credits.

Commands: `icons.mjs find <name>`, `icons.mjs fetch <ids> --out assets/icons`, `icons.mjs scan index.html --out assets/icons` (run last, so a finished page has no missing icon), `icons.mjs check`. Full rules: `icons.md` in design-taste-frontend.

**Cost and terms:** free. Every mark is still its owner's trademark: nominative use only, name tools the product really works with, never imply endorsement. The footer carries "Product names and logos are trademarks of their owners" and the site carries `icons-credits.json`. Xbox and Nintendo have no permitted mark — name the console in type, never a drawn mark. A page's own design never uses violet or lavender; a third-party logo keeps its own colours.

**If design-taste-frontend is not installed:** use the project's own icon setup if it has one. If it has none, ask the user before adding a dependency — do not add an icon package silently. A Lucide glyph can also be inlined as SVG by hand from a Lucide copy already on the machine (no fetch for it), with its ISC licence noted in the report.

**Fallback chain:** a missing brand mark falls back to the product's name in type (never a drawn look-alike). A missing interface glyph falls back to P4 (a hand-drawn SVG glyph in the direction's line) or to plain text. Both hops are free.

## P4 — Local fallback (SVG and CSS, free)

**When:** no image provider is connected, the user wants zero spend, the asset is small spot art, or every paid provider in the chain has failed. Also the only provider for tiny decorative details that should not cost credits.

**What it makes:** hand-written inline SVG spot illustrations (simple flat shapes in the direction's palette — the product's objects reduced to their simplest outline), CSS-only decorations (soft shapes, patterns from the spacing scale), and small glyphs. No photorealism, no complex scenes, no fake depth.

**Cost and terms:** free, no account, no network, no MCP. The agent writes the SVG by hand in the project's own code, in the direction's drawing line, and it ships as code.

**Rules:**

- Keep it simple: geometric shapes, one or two colours plus the accent. If the drawing needs more than that, it is not a local-fallback asset — say so and use a higher provider or leave the slot.
- Never present a simple SVG as a photograph or as a "drawn illustration" in the report. Call it what it is: a local fallback.
- Never use it for the hero. A hero needs a real picture from P1 or P5; without one, keep the existing hero and report it as still generic.

**Fallback chain:** none — this is the bottom of every chain. Below it there is only the honest report that the slot stays as it was.

## P5 — Image-generation MCP or API slot (extensible)

**When:** the user already has an image-generation MCP or API connected and it fits an asset better than Limora — a different style, a lower cost, a larger size, or a provider whose account already has credits.

**What it makes:** whatever that provider makes. The agent must read the provider's own documentation before using it: its tool names, its cost per image, its size and aspect-ratio options, its style controls, and its content rules.

**How to register a provider in the plan:** one line per provider in the asset plan, with five fields — name, tool or endpoint, cost per image, style it can hold, and what it cannot do. A provider with an unknown cost is never used until its cost is known. A provider whose documentation the agent has not read is never used.

**Cost and terms:** varies by provider. State it in the plan before generating. Ask the user before the first call to a provider that has never been used for this product.

**Rules:**

- Only providers the user already connected. Never connect a new MCP or API account mid-run without asking.
- Never send the product's screens, brand assets or user data to a provider the user has not approved.
- Keep the family: repeat the direction's style sentence word for word on every call, and keep the same aspect ratio for every image of the same kind.
- A provider that cannot hold the style (wrong line, wrong palette, copies the hero) is dropped from the plan and reported as dropped, with the fallback used instead.

**Fallback chain:** P1 (Limora; a paid hop, so it needs a yes) → P4 (local SVG/CSS for spot art) → keep the existing slot and report it as still generic.

## P6 — References: component.gallery first, reference MCPs optional

**When:** before the rebuild, after the insight (step 2), to ground the directions in real products — and at the content ask-gate (step 3c), to give the user real recommendations when they do not know what a section should hold or what to call its content.

**What it gives — component.gallery (primary, free):** https://component.gallery/ is a repository of interface components collected from real design systems. No account, no MCP, no credits — the agent reads it with the browser or a fetch, read-only, and sends it nothing about the product.

- **URL pattern:** `https://component.gallery/components/<slug>`. Verified live: `/components/accordion`. Take the slug from the site's component index; never guess it.
- **What a page yields:** the component pattern — its structure, the names different design systems give it (an accordion is also called Collapse, Disclosure, Expander…), its markup, and its usage guidelines.
- **What a page does not yield:** the product content that goes inside the component. That comes from the product or the user (see `content-ask-gate.md`).
- **Look it up, don't assume.** Accordion, Quote, Tabs, Pagination and Carousel are on the live index. Whether the site has a page for any other pattern — a pricing table, for example — is a lookup, not a given.

That is the recommendation material for the content ask-gate: what the thing is called, how it is built, and when to use it, across real design systems. Full rules: `content-ask-gate.md`.

**What it gives — Scrolltide library (pattern reference only):** https://github.com/scrolltide/ai-studio-skill — a free skill for scroll-driven websites. Its house style was measured from 317 published builds, and its scroll patterns are the working shapes those builds use. The design defaults and the pattern menu in `references/design-quality.md` are adapted from it, in arx-unslop's own words. Its nine free library builds are **not** bundled here and must not be copied into a project as templates: their licence allows using them to build websites, but forbids redistributing them as templates, prompts, themes or kits. Read the skill's index and house style as a pattern reference, read-only. The full library (370+ builds) is behind a paid plan and its MCP; this skill does not connect to it.

**What it gives — reference MCPs (optional):** real design references from Refero, Mobbin, Details, or a similar design-reference MCP: 4 to 8 real products in the same space and of the same kind of screen, plus 2 or 3 for each section that matters most. Show them as numbered links with one line each on what they do well, and let the user keep the ones they like. Search with purpose rather than many times — some tools have usage limits.

**Cost and terms:** component.gallery is free. Whatever a reference MCP charges, if anything — say so before searching when the cost is known.

**Rules:** take a reference's approach (section order, spacing rhythm, how images are framed, how much text sits next to a picture; for the ask-gate: how a component is built and what it is called), never its screens, copy, logos or illustrations. If no reference tool is connected, ask once whether the user has one; if they say no or skip it, carry on — component.gallery needs no connection, so the ask-gate still works. If component.gallery has no matching component for a section, say so and fall back to a reference MCP when one is connected, otherwise to the insight alone.

**Fallback chain:** none — references are optional. Without them, directions are grounded in the insight alone, and the report says so. The content ask-gate, however, never falls back to invented content: if no recommendation exists, the section waits for the user's own words.

## Fallback chains per asset kind

| Asset | Primary | Then | Then | Last resort |
|---|---|---|---|---|
| Icons (product objects) | P1 icon sheet | P5 | P4 hand-drawn SVG | keep existing icons, report as generic |
| Hero | P1 hero | P5 | — | keep existing hero, report as still generic |
| Card covers, step pictures | P1 | P5 | P4 (spot art only) | keep existing, report as still generic |
| Empty states | P1 | P5 | P4 | keep existing, report as still generic |
| Interface glyphs | P3 | P4 | — | plain text, report it |
| Brand / tool logos | P3 | — | — | name in type, never a drawn look-alike |
| Reference material | P6 (component.gallery first; Scrolltide patterns for scroll work) | P6 reference MCPs | — | directions from the insight alone (never invented content) |

In the plan, write the cost beside every hop of the chain ("P1 est. 4 credits → P5 0.04 USD → P4 free"). A hop to P3 or P4 is free and is announced. A hop to P1 or P5 costs money and needs a yes.

## Cost ledger

Keep a ledger through the run and print it in the report:

- Balance at start (from `limora_whoami` and any P5 provider that reports one).
- Planned total from the confirmed asset plan, per provider, with the yes or the credit cap that approved it.
- Processing lines: every paid call that is not a drawing (split, background removal, project, brand preview, video).
- Running total as images land, per provider.
- Balance left at the end, per provider.
- Fixes, regenerations and paid fallback hops outside the plan's primary path, each with the yes that approved it.
- Reconciliation: the balance from `limora_whoami` after each batch against the running total, and any mismatch.

If the balance does not cover the whole plan, say which images fit and let the user choose. The icon sheet and the hero go first, since they carry the most.

