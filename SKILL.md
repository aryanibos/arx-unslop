---
name: arx-unslop
description: "arx-unslop unslops an AI-built app or site with pictures drawn for this product alone, using more than one provider instead of one MCP: Limora for custom drawings, design-taste-frontend for direction, layout and the finish gate, real icon libraries for interface glyphs, a free local SVG and CSS fallback, and any image-generation MCP or API the user already connected. When the user does not know what a section should hold or what to call its content, it asks first — for the user's own reference, or with recommendations drawn from real design-system components on component.gallery, plus a write-it-yourself option capped at 3,000 characters per section — then collects the real content. It finds the product's real-life insight, agrees a direction and an asset plan with the user, draws the set in one style, rebuilds the screen around the pictures, and verifies the result in a real browser before reporting what changed, what it cost, and what is still generic. For a landing page or hero it also names the page's one scroll moment, applies measured design defaults for ground, accent, type, shape, motion and scroll, and verifies the result at checkpoints down the whole scroll on desktop and phone. Use it when a page looks AI-made, generic or templated, when a landing page's scroll should do one memorable thing, or when the user asks for custom icons, illustrations or a hero image. It ships no hook and no auto-run script of its own, never spends credits without a confirmed total or a credit cap the user set, and never connects a new provider without asking."
version: "1.1.0"
license: MIT
metadata:
  author: aryanibos
  based-on: limora-unslop by Adrien Ninet (reference only, not a fork)
---

> Copyright © 2026 Arya Isnaidi. Licensed under the MIT License — see [LICENSE](LICENSE).

# arx-unslop

AI-built screens look alike for one main reason: they're all made of borrowed parts. The icons come from the same icon library, the hero is a gradient, the empty states are empty, and the stat cards are copies of each other. Tidying the spacing helps, but the screen still belongs to nobody.

Products people remember have their own pictures. Airbnb draws real objects instead of symbols. Its empty states show a scene, and the rest of the UI stays quiet so the drawings carry the page. This skill does the same for any product: it finds the product's world, draws it, and rebuilds the screen around the drawings.

The rule behind everything: **the chrome stays quiet, the pictures carry the character.** Navigation, buttons, cards and text use calm neutrals and one accent. The drawings get all the color and the attention.

## What makes this different from limora-unslop

limora-unslop draws everything through one provider, Limora's MCP. arx-unslop keeps that workflow and adds four things:

1. **A provider registry, not one MCP.** Every picture is drawn by the provider that fits it best, with a fallback chain per asset. If one provider is down, out of credits, or the wrong style, the work moves to the next one without changing the workflow. The registry lives in `references/providers.md`.
2. **A taste layer and a finish gate.** Direction, layout, copy and verification follow design-taste-frontend (taste-skill) whenever it is installed. The rebuild is checked in a real browser, not by reading code. The gates live in `references/gates.md`.
3. **Ask-gates, not silent decisions.** When the user — often a vibe coder — does not know what a section should hold or what to call its content, the skill stops and asks. It asks for the user's own reference first (a URL, a screenshot, a Figma link, or a few lines of text); when there is none, it offers recommendations taken from real design-system components on component.gallery, plus a choose-your-own and a write-it-yourself option capped at 3,000 characters per section. The user's reference wins over component.gallery when they disagree. Then it collects the real content for the pick. A skill should make you think, not make you obey: content is never invented to fill a gap. The rules live in `references/content-ask-gate.md`.
4. **A design-quality layer for scroll-driven pages.** For a landing page or hero, the run names the page's one scroll moment in one sentence, applies measured design defaults (tinted ground, one accent, type, shape, motion, scroll) from `references/design-quality.md`, and verifies the result at checkpoints down the whole scroll on desktop and phone — so the rebuild is checked where it changes, not only at the top. The defaults are adapted from Scrolltide AI Studio (MIT); its library builds are not bundled, because their licence forbids redistributing them as templates.

One more difference is deliberate: **this skill runs nothing by itself.** There is no Stop hook and no script that runs on its own. Any helper runs only when the agent calls it by name, out loud, in the transcript. That is a safety rule, not a missing feature. One thing outside this skill can still run on its own: the installed design-taste-frontend declares its own Stop hook, and arming its gate can make that hook run in Claude Code. See Safety below.

## Language

The skill files are written in English — that is the convention, so any agent can load them. Everything the user sees is in the user's language instead:

- **Questions, recommendations, directions, the asset plan and the report** are written in the language the user is using in this conversation. If the user switches language mid-run, switch with them.
- **The page's own copy** stays in the existing page's language. An unslop pass has no brief, so the language is the one the screen is already written in (its `<html lang>`, or the copy itself). The skill's words adapt; the product's words don't.
- **Translate the spec at build time.** A content spec is recorded in the user's language. When step 6 builds it into the page, translate it into the page's language, and show the translated wording at that section's correction point.
- **Component names from component.gallery stay in English**, with the explanation translated: "Accordion — disebut juga Collapse / Disclosure; isinya daftar pertanyaan…" — so the user can still find the component on the site.
- **Triggers work in any language.** Wherever this skill quotes a phrase the user might say ("just do it", "just pick something"), the equivalent in any language counts the same.
- **Some tokens are never translated.** Keep these verbatim; a translation may follow in brackets:
  - the gate line and its statuses: `GATE: PASS`, `GATE: OPEN`, `GATE: OFF`, `GATE: ERROR`, `GATE: FAIL`, `GATE: DONE`, `GATE: SETUP`, `GATE: MANUAL`;
  - provider codes `P1`–`P6` and the plan label `P1 (pending connection)`;
  - file names, tool names and commands (`before.png`, `limora_whoami`, `gate.mjs`);
  - the attribute `data-assumed`;
  - structural labels and statuses: gate names (Gate A–G), step numbers, `PASS`, `FAIL`, `OPEN`.

## Before you start: detect providers

Do this first. It costs nothing and decides what the rest of the run can do.

1. **Limora:** call `limora_whoami`.
   - Connected: note the credit balance and carry on.
   - Not connected: do the free steps (1–4) anyway. In the plan, write Limora lines as `P1 (pending connection)`, priced as estimates from the dated prices in `references/providers.md`. Show the connect message at the start of step 5 and wait. The message is in `references/providers.md` (provider P1). Once connected, call `limora_whoami`, re-price the plan against the real balance and current prices, and get it confirmed again. No Limora call that spends runs before that re-confirmation.
   - If the user doesn't want Limora, finish with the assets they already have plus the free providers, and say plainly that the screen will still use generic icons where no provider could draw.
2. **design-taste-frontend:** look for it in the host's skill folders, project-level first and then user-level (in Claude Code, `.claude/skills/` and `~/.claude/skills/`). It is installed when a skill folder's `SKILL.md` frontmatter names it `design-taste-frontend` and the scripts this skill calls exist in that folder.
   - Installed: read its version and its own docs now, at run time. Its direction, layout, copy and gate rules apply to steps 3, 6 and 7, and its own docs win over anything copied into this skill.
   - Not installed, or a command's shape differs from what `references/gates.md` shows: use the fallback rules in `references/gates.md` and say so in the report.
3. **Icon library:** check whether the project already has one (Lucide or another set). If design-taste-frontend is installed, its `icons.mjs` resolves icons; otherwise use the project's own setup. Never add a new icon dependency without asking.
4. **Other image-generation MCPs or APIs:** list the ones already connected. Each one the user has connected is a candidate for the extensible slot (provider P5). Never connect a new one without asking.
5. **Reference tools (optional):** look for a design-reference MCP among the connected tools: Refero, Mobbin, Details, or similar. If one is connected, say so and use it. If none is connected, ask once whether the user has one; if they say no or skip it, carry on without references.
6. **component.gallery:** a free website, no account and no MCP needed — the agent reads it with the browser or a fetch, read-only. It is the first reference source for the content ask-gate (step 3c). Note it as available; it needs no connection.

## The workflow

Eight steps, in order. The full detail of each step is in `references/workflow.md`. Read it before step 1.

1. **Screenshot before.** Judge the screen by how it renders, never by reading the code alone. Keep a full-page screenshot of the original at 1440 px wide (`before.png`).
2. **Find the insight.** Who uses it, when and where they use it, what objects fill their day — one line each. The objects become the icons; the when and where becomes the banner scene.
3. **Agree a direction.** If the user does not know what a section should hold or what to call its content, run the content ask-gate first (step 3c in `references/workflow.md`): ask for the user's own reference first; when there is none, recommendations from real design-system components on component.gallery; always a choose-your-own and a write-it-yourself option capped at 3,000 characters per section; then the real content for the pick. For a landing page or hero, name the page's one scroll moment in one sentence as part of the direction (what scrolling should do — see `references/design-quality.md`); if the user does not know it, ask for it in the content ask-gate with the pattern menu there. Then write three or four directions, grounded in references when any were collected, each with a name, palette, drawing style, type, banner scene, sample icon and signature detail. The direction is set with design-taste-frontend's deal when it is installed (kind first, then palette, pairing and hero). Stop and wait for the user to pick the direction. The plan and its cost are not confirmed here; that is step 4.
4. **Plan the assets.** List every borrowed part and every image slot, then write one line per asset: what it shows, which provider draws it, its fallback chain with the cost of each hop, and its cost. Add a line for every paid processing call (splitting an icon sheet, removing a background). The icon sheet and the hero go first. Give the total and the balance. The user confirms this plan and its total before anything is spent.
5. **Generate the assets, per provider.** Draw the confirmed plan in its order. Approve the icon sheet and the hero before drawing the rest, so a wrong style is caught after 2 images, not 12. Say the running total as you go, and reconcile it against the balance after each batch.
6. **Rebuild the screen around the assets.** Keep the product's features, content and section order. Change how it looks: every image in its slot, icons everywhere the product names a thing, banner on top with the headline on its empty side, one accent, neutrals tinted toward the banner's palette, calm chrome, a spacing scale of 4, 8, 12, 16, 24, 32, 48 and 64 px, two typefaces at most, copy specific to the product and short. Build each section with the design that was already decided — the component pattern the user picked at the content ask-gate, filled with the real content collected for it and adapted to the agreed direction. For a landing page or hero, build the agreed scroll moment with one pattern from `references/design-quality.md`, and follow its design defaults (ground, accent, type, shape, motion, scroll) wherever the direction and the installed taste-skill leave a value unset. If a section's content is still undecided when the rebuild reaches it, run the ask-gate there instead of inventing content to fill the gap.
7. **Verify.** Run the finish gate: design-taste-frontend's gate when it is installed and runnable for this input, otherwise the manual checklist in `references/gates.md`. Screenshot the new screen, put it beside the original, walk the borrowed-parts list again, and build the before/after compare page locally. For a landing page or hero, also run the checkpoint verification in `references/design-quality.md`: screenshots at 0, 25, 50, 75 and 100% of the scroll on desktop and phone, looking for a stuck pinned stage, unreadable lines and a clean handoff; fix what fails, then shoot once more. Fix whatever is still borrowed, at most three check renders. A fix that costs credits needs a yes. Ask before publishing the compare page anywhere.
8. **Report.** Write the report in the format below.

Two optional sections carry no step number: **Motion** (between steps 6 and 7) and the **Share video** (after the report). Both are in `references/workflow.md`, and both happen only on a yes.

## Stop points

The skill stops for the user at six places:

- **Content ask-gate** (step 3c, and again in step 6 if a section is still undecided): when the user does not know what a section should hold or what to call its content, the skill stops and asks — for the user's own reference first, then with recommendations from component.gallery when there is none, always with a choose-your-own and a write-it-yourself option (3,000 characters per section) — then collects the real content for the pick. Never fill an undecided section with invented content.
- **Direction pick** (end of step 3): the user picks one direction. Nothing about cost is confirmed here.
- **Asset plan and cost** (end of step 4): the user confirms the plan and its total before any credit is spent. If Limora was connected after the plan was written, the re-priced plan is confirmed again before the first Limora call.
- **Style approval** (middle of step 5): the user approves the icon sheet and the hero before the rest is drawn.
- **Fixes and paid fallbacks** (step 5 and step 7): any regeneration, any fix outside the confirmed plan, and any fallback hop that costs money needs a yes first. A fix is an addition to the budget, never a silent retry.
- **Publishing and the share video** (step 7, and after step 8): ask before publishing the before/after page anywhere outside the machine, and ask before building the share video. Both are opt-in.

### What "just do it" waives

When the user says "just do it" (or the equivalent in any language), they waive three stops and only three: the **content ask-gate question**, the **direction pick** and the **style approval**. At each one the agent picks, says which pick it made and why, and the user can correct it now or at the next stop.

"Just do it" never waives:

- **Spending.** Paid calls need one of two things: the user's yes to the plan's total at the step 4 stop, or a credit cap the user stated up front ("spend up to 40 credits"). With a cap, the plan is still printed; it runs without waiting if its total fits the cap, and anything above the cap waits. With neither, only free providers run.
- **Fixes and paid fallbacks**, each of which needs its own yes.
- **Publishing, the share video, connecting a provider, adding a dependency.**
- **Never invent.** A waived ask-gate lets the agent pick the kind of content, never write fake content.

### Unattended mode

Unattended mode is a run where nobody will answer questions: the user said so up front ("run it while I'm away"), or the host gives the agent no way to ask. The agent never assumes it from silence — if the user simply stops answering mid-run, wait.

- **It may skip** the content, direction and style stops, exactly as under "just do it": the agent picks, and every pick is listed in the report with its reason.
- **It may spend** only inside a credit cap the user stated before the run, and only on the planned assets and processing lines. With no cap, only free providers run.
- **It may not** run a fix, a regeneration or a paid fallback hop: list drifted images and failed slots in the report instead. It may take a free fallback hop, announced in the report.
- **It may not** connect a provider, publish anything, build the share video, or add a dependency. A `P1 (pending connection)` line cannot be resolved unattended: it falls to its free fallback or stays generic, and the report says so.

## Safety

These rules win over everything else in this skill.

- **No automatic execution by this skill.** This skill ships no Stop hook and no script that runs on its own. A helper runs only when the agent invokes it explicitly, by name, in the transcript. Never add a hook, a cron, or an auto-run step that spends credits or touches the network.
- **The taste-skill's own hook — disclose it.** design-taste-frontend's `SKILL.md` frontmatter declares a Stop hook (command `node gate.mjs --hook claude`, timeout 600). `gate.mjs --start` arms a build: it writes `.taste-skill/build.json` and stores the page for that hook.
  - **Claude Code:** once a build is armed, that hook runs automatically on Stop. Per `gate.mjs`, it can also fire when a build skipped `--start`, if a build marker exists.
  - **Muse:** the frontmatter Stop hook does not auto-run. Gate C is manual-only there.
  - **Any other host, or a host you cannot identify:** the behaviour is not verified. Say so.
  
  Tell the user this in the transcript before running `--start`, and repeat it in the report. If the user does not want anything to run on Stop, do not arm the gate: use Gate D and report Gate C as not run.
- **Network: an allowlist, nothing else.** The agent may reach only these:
  - **Providers the user already connected** (Limora, a P5 image provider, a reference MCP), plus their public documentation, read-only.
  - **component.gallery**, read-only. Nothing about the product is sent to it.
  - **scrolltide.co and the public ai-studio-skill repository**, read-only, as a pattern reference for the design-quality layer. Nothing about the product is sent there, and no build from its library is downloaded into a project — the builds are not redistributable as templates (see `references/design-quality.md`).
  - **The user's own URL**: the address they gave, or their local dev server.
  - **Whatever the installed design-taste-frontend fetches** when the agent runs its commands (its icon sources, its photograph search). Read its docs to know which hosts, and name them in the report.
  
  Nothing of the product — screens, assets, data, the site address — is sent anywhere except to a provider the user connected, and only what that call needs. Never connect a new MCP, a new API account, or a new service without asking first.
- **Ask before publishing.** The before/after page and the share video stay on the machine unless the user says yes to publishing. Say where it would go and who can open the link.
- **Ask before spending.** Credits, paid generations and paid API calls happen only inside a plan whose total the user confirmed, or inside a credit cap the user stated up front. State the running total as you go.
- **Never invent.** No invented statistics, reviews, quotes, customers, figures or proof. A stand-in is listed in the report as a stand-in, never shown as the client's own. Assumed facts are marked and listed.
- **Never copy.** Take a reference's approach (section order, spacing rhythm, how images are framed), never its screens, copy, logos, illustrations or signature effect. Never draw a look-alike of a real logo. Never use a photograph of another business's room, product or people as the client's.
- **Never claim a check you did not run.** A gate that could not run is reported as not run, never as passed.

## When to use what

- **arx-unslop (this skill):** the user wants a screen unslopped with its own pictures and is happy for the agent to pick the best provider per asset, or to fall back to free providers when a paid one is not connected. Especially when the user is vibe-coding and unsure what a section should hold or what to call it — the skill asks first, with real component patterns from component.gallery, instead of filling the gap with invented content. Also when a landing page or hero should scroll with one memorable moment instead of fading in section by section.
- **limora-unslop:** the user names limora-unslop or Limora explicitly, or wants everything drawn in Limora and nothing else. Then use that skill as written, not this one.
- **design-taste-frontend alone:** the user wants a full page built or redesigned from a brief, not an unslop pass over an existing screen.
- **heydamir's unslop:** the user wants code polish (spacing, type, color) with no new pictures. That is a different skill with a similar name; do not confuse the two.

## Inputs

- **A codebase:** locate the components behind the screen, start the dev server (or open the HTML) and screenshot it. The redesign lands in the project's own stack.
- **A website address:** download the page into a local HTML copy and do every edit there. The output is a mock-up in code, ready to pass to the developer of the real site — say so in the report.
- **Only an image:** recreate the screen in a single HTML file, matching it as closely as you can. That file becomes the starting point, and the output is a mock-up — say so in the report.

## Report format

End every run with this report, in this order. Write the report in the user's language (see Language above), keeping the never-translated tokens verbatim.

1. **The `GATE:` line first.** When design-taste-frontend's gate ran (Gate C), it is that gate's own last line (`GATE: PASS`, `GATE: OPEN`, `GATE: OFF`, `GATE: ERROR`…). When the manual checklist ran instead (Gate D), the first line is `GATE: MANUAL`, followed by why Gate C did not run. Then every waiver with its reason and every open FAIL.
2. **The insight and the chosen direction**, in two lines.
3. **What replaced each borrowed part**, one line each.
4. **Every image drawn:** what it is, where it went, which provider drew it (and which fallback hop, if it fell back), and what it cost.
5. **The cost ledger in full:**
   - balance at start, per provider;
   - planned total per provider, with the yes or the credit cap that approved it;
   - processing lines (split, background removal and the like);
   - running total as it ended;
   - every fix, regeneration and paid fallback, each with the yes that approved it;
   - balance left, and any mismatch found when reconciling against `limora_whoami`.
6. **Credits:** every icon's set, source and licence.
7. **Content picks and sources:** for each section that went through the ask-gate — the pick, who made it (the user, the user's own words, or the agent on an explicit skip), where the recommendation came from (the user's own reference, component.gallery, a reference MCP, the insight alone), and where the real content came from.
8. **Assumed facts and stand-ins:** every element marked `data-assumed`, every stand-in, and every section left out because its real content is still missing.
9. **Mock-up status:** whether the result is in the project's own stack or a mock-up in code for the real site's developer.
10. **Dropped providers:** each provider dropped from the plan, why, and the fallback used instead.
11. **What is still generic, and why** (provider missing, balance short, user declined, style drifted).
12. **Next ideas** the user might want, with their cost.
13. **What could not be checked or did not run**, including whether the taste-skill's Stop hook may have run, and whether anything was published.

## References

- `references/providers.md` — the provider registry: when each provider is used, what it makes, what it costs, and its fallback chain.
- `references/content-ask-gate.md` — the content ask-gate: when the user does not know a section's content or names, ask for the user's own reference first, then with recommendations from real design-system components on component.gallery, plus choose-your-own and write-it-yourself (3,000 characters per section), then collect the real content.
- `references/design-quality.md` — the design-quality layer: the one scroll moment, measured design defaults, the scroll-pattern menu, and checkpoint verification down the whole scroll.
- `references/workflow.md` — the eight steps in full detail.
- `references/gates.md` — the finish gates: provider and cost, style family, taste, manual checklist, honesty, safety, and the content ask-gate (Gate G, split into G1 at step 3 and G2 after the rebuild).
- `references/_index.md` — index of this folder.

