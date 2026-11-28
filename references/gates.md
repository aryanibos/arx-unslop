> Copyright © 2026 Arya Isnaidi. Licensed under the MIT License — see [LICENSE](../LICENSE).

# Gates

A run is not finished while a gate below is still open. The gates run in order: content first (nothing about a section is decided silently — Gate G runs at step 3, before the plan is confirmed), cost second (nothing is spent before it passes), style third (a wrong style is caught after 2 images), taste fourth (the rebuild is checked in a real browser), and honesty and safety last (the report must be true about what happened).

## Gate A — Provider and cost

**Passes when:**

- every asset line and every processing line names a detected provider and a fallback chain with the cost of each hop — or, while the run is still in steps 1–4, `P1 (pending connection)` priced as a marked estimate;
- every cost is known, from current prices and not only from the dated table in `providers.md`;
- the total fits the balance (or the user picked which images fit);
- the user confirmed the plan's total at the step 4 stop, or the total fits a credit cap the user stated up front;
- a plan with pending lines was re-priced from `limora_whoami` after connection and confirmed again before the first Limora call.

**Fails when:**

- An asset names a provider that was never detected (not connected, not installed, never read), other than `P1 (pending connection)`.
- An asset's cost is unknown, or a tool with no confirmed price is about to be called.
- The total is over the balance and the user has not chosen what fits.
- A generation or a paid processing call is about to run without a confirmed total or a cap. "Just do it" is not a confirmation.
- A Limora call that spends ran before the plan — for example a brand preview in step 1.
- A pending line is about to be drawn before the re-confirmation.
- A fallback hop that costs money is about to run without its own yes.
- The balance from `limora_whoami` and the running total disagree and the run carried on.

**On fail:** stop at the asset, state the missing piece (which provider, which cost, which yes), and offer the fallback chain. Never generate first and explain later.

## Gate B — Style family

**Passes when:** the icon sheet and the hero are approved by the user, every later image matches them in outline, shading, color and shape, every image of one kind shares one aspect ratio, and no image is the hero again with small changes. Under "just do it" or in unattended mode, the agent's own announced comparison stands in for the user's approval of the first two images, and the report says so.

**Fails when:**

- The icon sheet's object count is wrong, or its style drifts from the direction.
- A card came back in the hero's shape, or a scene repeats the hero's framing.
- An image's style drifts from the approved pair (different line, different light, different palette).

**On fail:** show the drifted image, say what is wrong, and ask before any fix. A fix (`limora_iterate_image` or a regeneration on another provider) costs credits and sits outside the confirmed plan, so it always needs a yes. Never call a generate call again to fix an image you already have — iterate it, or drop it and use the fallback. In an unattended run, list the drifted images in the report instead of fixing them.

## Gate C — Taste (design-taste-frontend installed)

**Passes when:** the installed design-taste-frontend gate says `GATE: PASS` (or `GATE: OPEN` with the rounds used up, or `GATE: DONE` on the user's words).

**Read the installed docs first.** `<taste-skill>` is the installed design-taste-frontend folder, found as "Before you start" in `SKILL.md` describes. Resolve it from the install; never guess the path. Read its version and its `gate.md` at run time. The commands below are a summary of how the gate was documented when this file was written; the installed docs win. If a command's shape differs — a script is missing, a flag is refused, the last line is none of the lines named here — do not improvise: treat Gate C as not run, say so in the report, and use Gate D.

**Disclose the Stop hook before arming.** design-taste-frontend's `SKILL.md` frontmatter declares its own Stop hook: command `node gate.mjs --hook claude`, timeout 600. `gate.mjs --start` arms a build: it writes `.taste-skill/build.json` and stores the page for that hook. So arming is not a purely manual act on every host:

- **Claude Code:** once a build is armed, the hook runs automatically on Stop. Per `gate.mjs`, it can also fire when a build skipped `--start`, if a build marker exists. That run belongs to the taste-skill, not to arx-unslop — but arx-unslop caused it by arming.
- **Muse:** the frontmatter Stop hook does not auto-run. Gate C is manual-only: it runs when the agent calls it and at no other time.
- **Any other host, or a host you cannot identify:** not verified. Say that the hook may or may not run.

Say this to the user in the transcript before running `--start`, and repeat it in the report. If the user does not want anything to run on Stop, do not arm: report Gate C as not run and use Gate D.

**What to point it at.** The commands below write `index.html` where the page goes. Replace it with the real target:

- **A local HTML file** (a website-address or image input, or a static site): pass that file.
- **A codebase on a dev server:** if the project has a static export — a build command that writes HTML a browser can open from disk — run that command explicitly and pass the exported file. Whether `gate.mjs` accepts an `http://localhost…` address is not verified here: pass one only if the installed `gate.md` documents it.
- **Neither works**, or the last line is `GATE: SETUP` for a page that exists: Gate C is not runnable for this input. Report it as not run and use Gate D.

**`--profile <dir>`.** `<dir>` is a throwaway folder the scripts' headless browser uses as its browser profile. Create one empty folder for the run (in the system's temp location), pass the same one to every command, and never point it at the user's real browser profile. If the installed docs describe the flag differently, follow them.

**How to run it:** after the disclosure, arm it at the start of the rebuild, before any page exists:

```bash
node <taste-skill>/scripts/gate.mjs --start index.html --kind <kind> --category "<what is sold>" --primary "<main action>"
```

**Pre-checks: once, before the first gate round.** Run the taste-skill's own checks, each in its own headless Chrome, one at a time, in the foreground:

```bash
node <taste-skill>/scripts/copy-lint.mjs index.html --kind <kind>
node <taste-skill>/scripts/consistency.mjs index.html --widths 1440,1024,820,768,390 --rhythm-widths 1440,820,768,390 --profile <dir> --page <kind> --category "<what is sold>" --primary "<main action>"
node <taste-skill>/assets/layout/check.mjs --url index.html --profile <dir> --sizes 1440x900,1024x768,820x1180,768x1024,390x844 --shots shots/layout
node <taste-skill>/scripts/shoot.mjs --url index.html --w 1440 --out shots/1440.png --profile <dir>
node <taste-skill>/scripts/perf.mjs index.html --profile <dir>
```

Shoot 1024, 820x1180, 768x1024 and 390 as well. Fix every FAIL (a copy-lint WARN too, or say why it stays) and read the copy aloud.

**Gate rounds: three at most.** A gate round is one run of the gate plus the fixes it asks for:

```bash
node <taste-skill>/scripts/gate.mjs index.html
```

Run it until its last line is `GATE: PASS` or `GATE: OPEN`. In the fix rounds run `consistency.mjs --quick --widths 1440,390`; that belongs to the round and is not a round of its own.

**Three different budgets, counted separately:**

| What | Where | Limit |
|---|---|---|
| Check renders (the agent's own before/after screenshot and walk-through) | workflow step 7 | three |
| Pre-checks (the five commands above) | before the first gate round | once |
| Gate rounds (`gate.mjs` plus fixes) | here | three |

The gate runs the checker at 1440 and 390, walks the page at 320 for overflow, collide and tap-size, and runs copy-lint, whose FAILs block like the checker's. Fix what it lists and run it again. A FAIL judged false is waived in `.taste-skill/waivers.json` with its reason — never fixed by gaming the check, never by editing the kit's files, never by hiding anything from the checker. More than 5 waivers is itself a FAIL: fix instead.

**Other last lines:**

- `GATE: DONE (...)` — only when the user tells you to stop or to ship the page as it is. Put their words and the open FAILs in the report.
- `GATE: SETUP (...)` — no page yet, or the page is not local. Arm what a browser can open and run it again; if the input cannot give a local page, see "What to point it at".
- `GATE: ERROR (...)` or `GATE: OFF` — put the line in the report and finish; do not rerun.

Full rules: `gate.md` and `SKILL.md` section 6 of design-taste-frontend.

## Gate D — Manual checklist (Gate C did not run)

Use this when design-taste-frontend is not installed, when Gate C is not runnable for the input, or when the user declined arming. Verify by hand, in a real browser, at four widths: **1440, 1024, 768 and 390**. The report's first line is `GATE: MANUAL`, followed by why Gate C did not run.

Every line must hold. A line that does not hold is an open FAIL in the report. A line that cannot apply to this screen (a phone-only screen has no 1440 layout) is reported as "not applicable" with the reason, never as passed.

### For every screen

- **Pictures:** every picture shows at all four widths. No empty, grey or half-loaded frame.
- **No sideways scroll** at any width, and nothing cut off at the edge of the screen.
- **Alignment:** blocks line up on the same left and right edges or on the same columns. Nothing hangs out to one side.
- **One system:** one main and one secondary button style, one card style, one set of corner sizes, one look for links, one heading scale. Boxes are nested two deep at most. Text is easy to read against its background.
- **No picture captions** that explain, apologise for or label a picture. Credits sit in one footer line. No placeholder text, sample note or example address is left on the page.
- **Pointer and focus:** every button, link and clickable card visibly reacts to hover and to keyboard focus.
- **Movement:** nothing moves just because the page scrolled, unless the user agreed to it in the Motion section or as the page's scroll moment (step 3, `references/design-quality.md`). With reduced motion turned on, everything is still and nothing stays hidden.
- **Keyboard and document:** every control has a name, every picture has alt text, form labels are visible, headings go down one level at a time, no tabindex above 0. If the page has a skip link, it is the first Tab stop. The page has a language and a title set.
- **Words:** headings name things. Buttons are a verb plus an object. One fact is worded one way everywhere. No filler words, stock lines or leftovers from the old screen.
- **Links and forms:** every link goes somewhere, forms send, and each error shows under its own field.
- **Assumed and stand-in content:** every assumed fact carries `data-assumed`. Contact details the run had to write as stand-ins are plainly not real (no phone number in a real format, no full street address) and are marked. Real contact details the product already shows are kept exactly as they are.
- **Weight:** every image was shrunk to the step 5 sizes, and has its width and height set so the page does not jump while loading.
- **Touch at 390:** every link and control outside running text is at least 44 px tall.
- **Your eyes:** it reads as one product's own screen. Nothing is tilted, cut or overlapping by accident. The pictures show the product's world, not a mood.

### Landing page, in addition

- **First screen:** it says what is sold and for whom or where, with one real hard fact. The hero fills the first screen on its own at every width, with the main button inside it.
- **Hero actions:** at most two in the hero, and the same action no more than twice on one screen.
- **Sections:** each section is one or two screens tall, starts with its own heading, shows no neighbour's heading or picture inside its area, and is not half empty.
- **Pictures:** each one shows something different from the product's day. None is used twice. No photograph of another business's room, product or people.
- **Sharing:** the page has a description and share tags.

### Scroll checkpoints (landing pages and heroes, in addition)

Check the page down the whole scroll, not only at the top. Screenshots at 0, 25,
50, 75 and 100% of the scroll, on desktop and on a phone, plus the same stops
with reduced motion on. Every line below must hold; a line that does not hold is
an open FAIL in the report.

- **The moment is there:** the page shows the scroll moment agreed at step 3 — or
  it is honestly a quiet page, with no scroll effect forced onto it.
- **Nothing is stuck:** a pinned stage changes between stops. Identical neighbours
  inside a pinned stage mean the stage is not pinning, the loop is not running, or
  the frames did not load.
- **Subject in frame:** on the phone shots especially, the portrait cut and the
  focal point keep the subject visible.
- **Readable everywhere:** every visible line can be read over film or layers, at
  both widths. Nothing is clipped by the viewport or by the pinned box.
- **Holds hold:** where copy or a card belongs to a beat, at least one checkpoint
  catches it fully in.
- **Clean handoff:** after a pinned section ends, no blank band, no seam, no jump
  in colour.
- **Reduced motion:** every block that should be visible is visible; nothing waits
  on an entrance that never runs.
- **Design defaults:** one accent only; a tinted ground, never pure `#000` or
  `#fff`; actions are pills and cards sit at 28px; no rainbow glows, no
  glassmorphism stacked on glassmorphism, no placeholder boxes where media
  should be.

### App screen (dashboard, tool, phone screen), in addition

- **Nothing lost:** every feature, field, control and state of the original screen is still there and still works.
- **Main task first:** the screen's title, its main action and its key data are visible without scrolling.
- **Where am I:** the navigation shows the current place, and the accent is used for that and the main action only.
- **Empty states:** each one shows its picture, one sentence and one action, not grey text alone.
- **Data:** tables and lists stay inside the screen at narrower widths (they scroll inside their own box or restack). The numbers agree with each other across the screen.
- **Stat tiles:** they are not identical copies; the most important one is visibly first.
- **Widths:** check the widths the product supports. For a phone-only screen that is 390; report the others as not applicable.

## Gate E — Honesty

**Passes when:** every claim in the report is backed by something the run actually did, and every gap is named.

- No invented statistics, reviews, quotes, customers, figures or proof anywhere on the page or in the report.
- Every stand-in photograph is listed in the report as a stand-in, with the photograph to shoot in its place. Nothing on the page says so.
- Every assumed fact carries `data-assumed` on its own element and is listed in the report.
- The cost ledger is complete: balance at start, planned total with the yes or the cap that approved it, processing lines, running total, balance left, and every fix and paid fallback with the yes that approved each.
- The report follows the full format in `SKILL.md`: credits, content picks and their sources, assumed facts and stand-ins, mock-up status, dropped providers.
- What is still generic is listed with its reason (provider missing, balance short, user declined, style drifted).
- A gate that could not run is reported as not run, never as passed. A check the agent did not perform is reported as not performed. A Gate D run starts with `GATE: MANUAL`, never with a taste-skill gate line.

**Fails when:** any of the above is untrue. Fix the page or the report before finishing — never ship a report that claims more than the run did.

## Gate F — Safety

**Passes when:**

- No script of this skill ran automatically: no Stop hook, no cron, no auto-run step. Every helper that ran was invoked explicitly, by name, in the transcript.
- If the taste-skill's gate was armed, the Stop-hook disclosure was made before arming, and the report says whether that hook may have run (Claude Code: yes; Muse: no; other hosts: not verified).
- Every network call stayed on the allowlist: providers the user connected (and their public docs), component.gallery read-only, the user's own URL, and what the installed design-taste-frontend fetches.
- Nothing of the product — screens, assets, data, the site address — went anywhere except a provider the user had connected and approved.
- Nothing was published and no share video was built without a yes.
- No new MCP, API account or service was connected without asking first.
- No reference's screens, copy, logos, illustrations or signature effect were copied. No look-alike of a real logo was drawn.
- No secret, key, token or credential appears in the report, the compare page, the video, or any file handed to the user.

**Fails when:** any of the above is untrue. Stop, undo what can be undone (disconnect what was connected without asking, take down what was published without a yes, delete a share video that was built without one), and tell the user plainly what happened, first in the transcript and again in the report. What cannot be undone — something already sent to a host, a hook that already ran — is reported as it happened. Never leave a safety failure out of the report.

**What this gate is.** Gate F looks back over the run; it prevents nothing by itself. The prevention is in the Safety rules of `SKILL.md`, which apply at every step. Gate F is the last check that they held, and the place where a breach is named.

## Gate G — Content ask-gate

Gate G has two parts, because one check cannot cover both ends of the run. **G1** runs at step 3, before the direction stop and before the plan is confirmed: it is the part the first paragraph of this file places first. **G2** runs after the rebuild, at step 7 alongside the finish gate, because whether the build followed the pick can only be checked once there is a build. The rules both parts check are in `content-ask-gate.md`.

### G1 — the asking (step 3, before the plan is confirmed)

**Passes when:**

- Every section whose content or names the user did not know, or the agent could not infer from the insight or the existing screen, went through the ask-gate. Sections whose content was already known were not asked about.
- For each such section the agent first asked the user for their own reference (a URL, a screenshot or image, a Figma link, or a few lines of text). When a reference was given it was read, mapped to a component pattern, and presented as "like your reference" with alternatives; when the reference and component.gallery disagreed, the reference won and the record says so.
- For each such section the component.gallery component index was looked up before any component was named. No component was assumed to exist. Where nothing fitted, the user was told so and the fallback source was used (a reference MCP when one is connected, otherwise the insight alone).
- The user was shown 3 to 5 numbered recommendations plus "choose your own" and "write it yourself" (capped at 3,000 characters per section, never truncated silently). What the agent suggested the product could put inside a component was labelled as the agent's suggestion, not as something the site says.
- Every section ended in exactly one of these outcomes, and the outcome is recorded:
  - **the user's pick** from the recommendations;
  - **the user's own words** (choose your own, or write it yourself);
  - **an agent pick on an explicit skip, announced** — the user handed the choice over in words ("just pick something", "just do it", or the equivalent in any language), or the run is unattended; the agent said which recommendation it picked and why, and told the user where they can correct it;
  - **undecided** — the user was silent; no pick was made, and the question was restated once at the next stop.
- Each pick is recorded as the section's content spec: the name, the kind of content it holds, the pattern it follows, who made the pick, and where the recommendation came from (the user's own reference, component.gallery, a reference MCP, the insight alone).
- The direction stop showed the content picks, so each one had a correction point there. When that stop was waived, the picks were announced and can be corrected at the next stop the run makes; in an unattended run they are listed in the report with their reasons.

**Fails when:**

- A section's content or name was decided without asking and without an announcement.
- A reference the user gave was ignored, or overridden by component.gallery without asking.
- Free input over 3,000 characters was silently truncated.
- Silence was treated as a skip, and the agent picked.
- A component, or what a component.gallery page shows, was asserted without the lookup.
- "Choose your own" or "write it yourself" was not offered.
- A pick has no point at which the user can correct it.

**On fail:** go back to that section and run the ask-gate before the plan is confirmed. Nothing has been spent yet, so the correction is free.

### G2 — the build (after the rebuild, step 7)

**Passes when:**

- Every section that has a content spec was built with the picked pattern, adapted to the agreed direction. No component was swapped after the pick without asking.
- The content inside each such section is real: taken from the product (the existing screen, the codebase, the user's own material) or given by the user.
- Every stand-in is marked `data-assumed` and listed in the report. No proof — reviews, quotes, customer names, statistics, figures — was stood in: a section that needed proof the run did not have was left out.
- Every section left out or still undecided is listed in the report with its reason.
- Every ask-gate that re-ran in step 6 had its own correction point: the built section was shown to the user with the pick named before the next section was started. In an unattended run, those picks are listed in the report instead.
- Each spec was translated into the page's language when it was built, and the translated wording was shown at that section's correction point.
- The report's "Content picks and sources" item lists, for each section: the pick, who made it (the user, the user's own words, or the agent on an explicit skip), where the recommendation came from (the user's own reference, component.gallery, a reference MCP, the insight alone), and where the real content came from.

**Fails when:**

- A section holds content the agent made up and presented as real.
- A stand-in is unmarked, or proof was stood in.
- A different component was built than the one picked, without asking.
- A step-6 pick was never shown to the user.
- A reference's or a design system's words, screens, logos or illustrations were copied into the page instead of its approach.

**On fail:** fix the page before the report — replace invented content with real content, mark it `data-assumed`, or take the section out. A fix in code is free. A fix that needs a new or changed picture needs a yes first. If the user is not there to answer, leave the section out and report it.

**What G2 cannot see.** It can only check content against what the run recorded. Content the agent wrote and did not mark is invisible to it. That is why the rule is applied while building, not only checked afterwards: never invent.

## When each gate runs

| Gate | When |
|---|---|
| G1 — the asking | step 3, before the direction stop |
| A — provider and cost | the step 4 stop, and again before every paid call in step 5 |
| B — style family | step 5: at the style approval, then at every later image |
| C — taste, or D — manual checklist | step 7 (Gate C is armed at the start of step 6, after the disclosure) |
| G2 — the build | step 7, after the rebuild |
| E — honesty | step 8, before the report is given |
| F — safety | step 8, before the report is given |

## When a run is finished

"Still open" in the first line of this file means not settled. A gate is settled, and the run may finish, when it ends in one of these three ways:

- **Passed.**
- **Waived by the user**, with their words and the open FAILs in the report: `GATE: DONE` on Gate C, or a plain "ship it as it is" for any other gate. Spending and safety rules cannot be waived this way; see `SKILL.md`.
- **Reported as open or not run**, with the reason: `GATE: OPEN` after three gate rounds, `GATE: ERROR`, `GATE: OFF`, a Gate C that was not runnable for the input, or a Gate D line that does not hold. Each of these goes into the report as it is.

A run is never finished by leaving a gate unmentioned, and never by reporting a gate as passed when it was not run.
