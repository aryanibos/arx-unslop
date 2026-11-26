# Audit of arx-unslop v1.0.0 (draft)

## Scope

I traced the eight attached files against each other by reading only; nothing was executed, fetched or installed.

**Verified from the files:** internal consistency of steps, stop points, gates, provider codes, fallback chains and cost rules, and whether each instruction is followable as written.

**Not verifiable from the files:**
- **Limora:** tool names, parameters, credit prices, queue sizes, the "new accounts get enough credits" promise, and the claim that `limora_iterate_image` "loses the icon_set type".
- **component.gallery:** the counts (60 / 95 / 2,671), its URL structure, and whether its pages show "the content each one puts in it".
- **design-taste-frontend:** script names, flags, output lines, the icon pins, and whether `gate.mjs --start` interacts with a Stop hook.
- **limora-unslop:** the provenance and security claims in CHANGES.md.

Findings that rest on these are marked "unverifiable".

## Findings

| ID | Sev | File / section | Evidence | Why it matters | Fix |
|---|---|---|---|---|---|
| A1 | Major | SKILL.md workflow; workflow.md; _index.md; providers.md P2 | SKILL.md: "7. **Verify.**", "8. **Report.**". workflow.md: "## 7. Motion (optional)", "## 8. Check and report", "### 9. Share video", yet "Eight steps, in order" and (§1) "Step 7 compares it with the result". _index.md lists a third set: "arah + rencana aset … motion opsional, cek + laporan, video share opsional". | "Step 7" means Verify in SKILL.md and Motion in workflow.md. Every cross-reference ("Fixes (step 5 and step 7)", "the `GATE:` line … (from step 7)", P2 "finish gate (step 7)") lands on the wrong step in the file the agent is told to read in full. | Use one numbering everywhere. Make Motion and Share video unnumbered optional sections. Fix the cross-references, _index.md and CHANGES.md. |
| A2 | Major | SKILL.md Stop points vs workflow.md §3c, §4 | SKILL.md: "**Direction pick** (end of step 3): the user picks one direction and confirms the image plan." and "**Asset plan confirmation** (end of step 4): the user confirms the plan … before any credit is spent." workflow.md §4: "The user confirms this plan at the step 3 stop". | The plan is confirmed once or twice depending on the file. In workflow.md the step-4 fields (Shape, per-provider totals) are added after the only confirmation. "Five stops" is really four or five. | Pick one: direction at the end of step 3, plan and cost at the end of step 4. Remove the plan confirmation from 3c. |
| A3 | Major | SKILL.md Stop points vs Safety | "Do not skip them unless the user already said 'just do it'" covers all five stops, including plan confirmation and fixes. Safety: "Credits … happen only inside a plan the user confirmed." Also "In an unattended run, list drifted images…". | Read literally, "just do it" waives cost consent. Safety "wins", but then Gate A ("the user confirmed the plan") can never pass on that path. Unattended runs are assumed but never defined. | State that "just do it" waives only the direction, content and style stops. Spending always needs a confirmed total or a pre-stated credit cap. Define unattended mode. |
| A4 | Major | SKILL.md detect step 1; providers.md; gates.md Gate A | "Not connected: do the free steps (1–4) anyway, then show the connect message at the start of step 5". providers.md: "An asset plan may only name providers that were detected". Gate A fails when "An asset names a provider that was never detected". | With Limora absent, the plan either names P1 (breaking the registry rule and Gate A) or omits it (making the connect message pointless). After connecting there is no re-plan and no balance, yet spending starts. | Allow "P1 (pending connection)" lines priced as estimates. After connection, call `limora_whoami`, re-price and re-confirm before any call. |
| A5 | Major | workflow.md §4, §5e; providers.md | §4: one "**Cost**" per asset, for the primary only. §5e: "Use the asset's fallback chain, in order, and say so in the running total". Gate B: a regeneration on another provider "always needs a yes". | Falling back from P1 to a paid P5 spends on a different account at a different price, with only an announcement. That is spend outside the confirmed total, and 5e conflicts with Gate B. | Price each fallback hop in the plan, or require a yes before any fallback that costs money. |
| A6 | Major | workflow.md §1, §5a; providers.md P1 | §1: "Run `limora_preview_website_brand` on the address too when Limora is connected" (before any plan). Priced calls: generate, split, iterate. Unpriced: `limora_preview_website_brand`, `limora_create_project`, `limora_remove_background`, `limora_generate_video`. | A Limora call is ordered in step 1, before the plan exists, at unknown cost, and it sends the site address to Limora. Split and background removal are not asset lines, so the planned total understates the spend. | Move the brand preview behind the plan, or confirm it is free and say so. Add "processing" lines (split, background removal) to the plan. Price or forbid the unpriced tools. |
| A7 | Major | SKILL.md Safety; README Keamanan; Gate F | "No network except to providers the user already connected." Against: "component.gallery … the agent reads it with the browser or a fetch"; "A website address: download the page"; P3 icons from `cdn.jsdelivr.net`; P2 "licensed live search". | The headline security claim is false as worded, since the skill's own mandatory steps call hosts the user never connected. Gate F fails on every run or is quietly ignored. | Reword as an allowlist: connected providers, component.gallery (read-only), the user's own URL, and whatever taste-skill fetches. State that nothing of the product is sent outside connected providers. |
| A8 | Major | workflow.md §8, §9 | "if the agent's host can publish an artifact, publish it there and give the user the link". "Offer it right after the report and build it unless the user says no." | Publishing before/after screenshots of an unreleased product is data leaving the machine without a yes. The video is opt-out. Neither appears in SKILL.md or its stop points. | Ask before publishing anything. Build the video only on a yes. Mention both in SKILL.md. |
| A9 | Major (unverifiable) | gates.md Gate C; CHANGES.md; SKILL.md Safety | CHANGES: "taste-skill memasang gate sebagai Stop hook; arx-unslop sengaja tidak". Gate C: "arm it at the start of the rebuild… `gate.mjs --start index.html`", with `GATE: OFF` as a possible last line. | By the draft's own account the installed taste-skill has a Stop hook, and arx-unslop tells the agent to arm that gate. If `--start` feeds the hook, code runs automatically on Stop, against "No automatic execution" and Gate F. | Read `gate.mjs` and the hook before tagging. Either drop `--start` and use only manual invocation, or disclose that an installed taste-skill hook may fire. |
| A10 | Major | gates.md Gate C; SKILL.md Inputs | Every command targets `index.html`. "`GATE: SETUP (...)` — no page yet, or the page is not local." Inputs: "A codebase: … start the dev server". `--profile <dir>` is never defined. "three rounds at most" plus five pre-checks, against "at most three check renders". | For the main input (a framework codebase on a dev server) there is no `index.html` and no instruction for what to pass. The render budget cannot be met alongside the gate's own pre-checks. | Say how to point the gate at a dev-server URL or a static export, or declare Gate C not runnable there and use Gate D. Define `<dir>`. Separate check renders from gate rounds. |
| A11 | Major | gates.md Gate D | Runs when taste-skill is absent, yet uses its undefined vocabulary: "effect ground", "dealt moment", "wrap lines", "weight budget", "clear bleed", and "beside the figma.com and x.ai frames" (never supplied). "Contacts: street and district only, no house number … no phone in a real format". "outside tech no effect ground, print or scene". Header widths "1440, 1024, 768 and 390" vs the line "820, 768, 390 and 320". | The fallback checklist depends on the skill that is missing. The Contacts line would make the agent strip a real business's phone and address, against "Keep the product's features, content". "No scene" outside tech conflicts with the banner scene. Most lines cannot hold for a dashboard or phone screen. | Rewrite Gate D as a self-contained list in plain words, with landing-page and app-screen variants. Delete the Contacts line or limit it to invented data. Fix the widths. |
| A12 | Major | content-ask-gate.md; workflow.md §6 | "Record the pick as the section's content spec — the name, the content it holds, and the example it follows". "Ask once per undecided section, then move on." "Never invent." | The gate decides what kind of content a section holds, not the content itself. After a pick of "testimonials" or "FAQ", the agent has no real quotes or answers, may not invent them and may not ask again. | Add a second step after the pick: collect the real content from the user or the product. Otherwise build with marked `data-assumed` stand-ins, or leave the section out. |
| A13 | Major | content-ask-gate.md Rules; workflow.md §3c/§3d; Gate G | "If the user skips … say which one you picked and why, and let the user correct it at the direction stop." vs "If the user picks nothing and writes nothing, the section is built with the product's own real content only, or left out". Gate G passes on "the user's pick — or their own words". 3d is printed after the 3c stop but must run "before the direction stop". | See "The ask-gate question" below the table. | Give every path a correction point ("correct now or at the next stop"). Add "agent pick on explicit skip, announced" to Gate G. Move 3d above 3c. Define skip vs silence. |
| A14 | Major (unverifiable) | content-ask-gate.md; workflow.md §3d | "A pricing section maps to a pricing-table component … customer words map to quote/testimonial". Each page shows "the content each one puts in it". "`https://component.gallery/` plus the component's page". | The site catalogues UI components across design systems. The files do not establish that it has pricing-table or testimonial pages, or that its pages show product content rather than names and links. The URL pattern is unspecified. The whole ask-gate rests on this. | Open the live site before tagging. Replace the hard-coded mappings with "look up the component index, then map". State the URL pattern. Describe honestly what a page yields. |
| A15 | Minor | content-ask-gate.md step 5; SKILL.md step 6 | "Record the pick as the section's content spec … before building." SKILL.md: "the component.gallery example the user picked". | No location or format for the spec, so it lives only in conversation context and can be lost on a long run. Step 6 assumes a component.gallery example even when the user chose their own or the fallback source was used. | Write specs to a named place (the plan block or a file). Reword step 6 to "the recorded content spec". |
| A16 | Minor | workflow.md §3c taste layer; §6 | "The palette and pairing from the deal are the direction's palette and type; the three or four directions above are moods inside that deal". Each direction still has "**Palette**" and "**Type**". "the eleven dealt heroes" vs "Banner on top, with the headline … on its empty side". "Write the deal results on plan line 2" (plan undefined). | With taste-skill installed, half of each direction's fields are moot. Dealt hero layouts can contradict the fixed banner rule. No order is given between dealing and writing directions. | State the order (deal first). Drop Palette and Type from directions when dealt. Say which wins: dealt hero or banner rule. |
| A17 | Minor | gates.md intro vs Gate C | "A run is not finished while a gate below is still open." vs "Passes when … `GATE: OPEN` with the rounds used up" and "`GATE: ERROR` or `GATE: OFF` — put the line in the report and finish". | The gate file contradicts its own first sentence. | Reword: a run finishes only when each gate is passed, waived by the user, or reported as open or not run. |
| A18 | Minor | gates.md intro, Gate G; SKILL.md References; _index.md | "Gate G runs at step 3", yet it passes only if "the rebuild followed the picked example's approach". SKILL.md describes gates.md as "provider and cost, style family, taste, manual checklist, honesty, safety" (six, no G). _index.md: "Tujuh gate penutup". | G cannot pass at step 3. SKILL.md's summary omits the gate the release note calls its headline. "Closing gates" mislabels G, A and B, which run mid-run. | Split G into G1 (step 3) and G2 (after the rebuild). Update the SKILL.md line. Call them "gates", not "closing gates". |
| A19 | Minor | SKILL.md Report format vs gates.md, providers.md, workflow.md | The seven report items lack things other files require in the report: planned total and "Fixes … each with the yes that approved it"; "Record every icon's set, source and licence in the report's credits"; "Report which source the recommendation came from"; assumed facts and stand-ins; the mock-up note; dropped providers. | An agent following SKILL.md's format produces a report that fails Gate E. | Add the full ledger, credits, content picks and sources, assumed facts and stand-ins, and mock-up status to the format. |
| A20 | Minor | SKILL.md Language, Report format | "Write the report in the user's language". "The `GATE:` line first". "unless the user already said 'just do it'". "The page's own copy stays in the brief's language". | Nothing says which tokens stay verbatim (`GATE: PASS`, P1–P6, file names, `data-assumed`). Without taste-skill there is no `GATE:` line at all. The triggers are English literals. An unslop pass has no brief. A spec recorded in the user's language has no stated translation into the page's language. | List the never-translated tokens. Define the first line for Gate D runs (e.g. `GATE: MANUAL`). Say "or the equivalent in any language". Use "the existing page's language". Add the translation step. |
| A21 | Minor | references/_index.md vs SKILL.md Language | "The skill files are written in English — that is the convention, so any agent can load them." _index.md is in Indonesian. | A loaded reference file breaks the skill's own convention. README and CHANGES are fine as repo documents. | Translate _index.md. |
| A22 | Minor | SKILL.md "Before you start"; workflow.md §5a.7–8, §6 | Detection covers six items, none of them a browser or screenshot tool or image tooling. Yet: "full-page screenshot … at 1440 px", "cut it locally … with a plain script", "sample the real edge color of the hero file", "Shrink them". | Steps 1 and 7, the component.gallery read, splitting, shrinking and colour sampling depend on tools never checked for. There is no fallback, and no ask-before-install rule for image tooling. | Detect browser and image tooling up front. Say what degrades without them. Extend the "ask before adding a dependency" rule. |
| A23 | Minor | SKILL.md detect step 2; providers.md P3; CHANGES.md | "check whether it is installed" (no method). The v2.5.1 assumption appears only in CHANGES. Pins are copied into P3: "commit `d6960edc1b73`", "`simple-icons` 16.30.0", "`@iconify-json/lucide` 1.2.100". | No detection method and no version check. Copied pins and script flags go stale with the next taste-skill release, and nothing tells the agent what to do then. | Give a detection method. Read the installed version and its own docs at run time. Delete the copied pins. If a command's shape differs, treat Gate C as not run. |
| A24 | Minor | providers.md P1; workflow.md §5; README; Gate A | "about 4 credits per generated image", "(4 credits)", "(1 credit)", "~4 kredit/gambar", vs Gate A: "every cost is known". | Prices are hard-coded in three files, hedged with "about", and never re-checked. No rule covers whether a failed job is charged. | Keep prices in providers.md only, dated. Tell the agent to confirm current prices and to reconcile the ledger against `limora_whoami` after each batch. |
| A25 | Minor | SKILL.md, providers.md, content-ask-gate.md | "60 components, 95 design systems, 2,671 examples" appears in three skill files plus CHANGES. | Volatile counts add nothing to execution and will be wrong soon. | Delete them, or keep one dated mention in README. |
| A26 | Minor | workflow.md §1, §3d; providers.md P5, P6 | Downloaded pages, component.gallery pages, provider docs and reference-MCP results are all read into context with no handling rule. | Fetched text can carry instructions. A skill that claims a safety posture should say fetched content is data, not instructions. | Add one Safety line saying so. |
| A27 | Minor | providers.md fallback table | Rows: icons, hero, cards and steps, empty states, glyphs, logos, references. Step 4 also plans "feature visuals, avatars". P2 requires "real photographs where they fit". Motion and video have no row. | Four asset kinds have no chain. Photographs have no provider when taste-skill is absent. | Add rows, each ending in "keep existing, report as generic". |
| A28 | Nit | SKILL.md "What makes this different" | "adds two things:" followed by three numbered items and "A fourth difference". | Count mismatch. | "adds four things". |
| A29 | Nit | providers.md P1 connect message | "https://limora.ai/?utm_source=arx-unslop&utm_medium=skill New accounts get enough credits to start with the icons and the hero." | A tracked referral link is shown without disclosure, with an unverifiable promise about credits. | Disclose the tracking parameter or drop it. Drop or soften the promise. |

**The ask-gate question (A13).** "Pick for the user if they skip" does not contradict "never decide silently", because the pick is announced with a reason. It breaks in four places:
- At the step-6 re-run the direction stop has already passed, so there is nowhere to correct the pick.
- Under "just do it" the direction stop is skipped altogether.
- Gate G recognises only the user's pick or their own words, so an announced agent pick fails or is unaccounted for.
- "Skips" and "picks nothing" have different outcomes with no test to tell them apart, and "ask once" conflicts with "again in step 6".

## What the gates actually check

- **Gate A (provider and cost)**
  - Can catch: an undetected provider, a missing price, a total over balance, a missing confirmation.
  - Cannot catch: fallback-hop costs, split and background-removal costs, the step-1 Limora call, stale prices, or the "just do it" path (A3–A6).
  - It is self-attested.
- **Gate B (style family)**
  - The only objective checks are object count, aspect ratio and returned size.
  - The user's eye covers the first two images only. Every later image is the agent judging its own output.
  - In unattended runs it only lists drift.
- **Gate C (taste)**
  - The only mechanical gate: real-browser layout, overflow, tap size and copy-lint.
  - It runs only with taste-skill installed and a local static page (A10).
  - It checks landing-page rules, not whether borrowed parts were replaced, the family holds, or content is real.
  - "PASS" includes `OPEN`. Nothing about it is verifiable from these files.
- **Gate D (manual checklist)**
  - Catches obvious breakage: an empty frame, sideways scroll, a missing alt.
  - It is self-assessed by eye, and much of it is undefined or inapplicable (A11).
  - Expect either rubber-stamping or permanent open FAILs on app screens.
- **Gate E (honesty)**
  - Catches a missing ledger line or an unlisted generic slot, if the agent kept the ledger.
  - It cannot detect invented content the agent wrote and did not mark.
  - The report format does not carry what the gate demands (A19).
- **Gate F (safety)**
  - Retrospective: it detects after the fact and prevents nothing.
  - The network line is unpassable as worded (A7). The hook line depends on taste-skill behaviour (A9).
  - "No secret … appears" has no method attached.
- **Gate G (content ask-gate)**
  - Catches a missing choose-your-own option or a swapped component.
  - It cannot pass at the step where it is scheduled (A18) and does not model the skip path (A13).
  - It cannot tell approach from copy, and does not check that the content is real (A12).

## Dimension summary

- **Consistency: weak.** Step numbering, plan-confirmation stops, the gate list and the language convention disagree across files (A1, A2, A18, A21). The provider list P1–P6 and the README provider table agree with SKILL.md, and the hero chain is the same everywhere.
- **Workflow: sound core, broken joints.** These hold up well:
  - insight, then borrowed-parts list, then directions;
  - icon sheet and hero first;
  - iterate, never regenerate;
  - scenes without a reference image.
  
  The failures are at the hand-offs: Limora not connected (A4), the taste deal against the directions (A16), and the codebase input against Gate C (A10).
- **Gates: one mechanical gate, six self-attested.** Gate D needs a rewrite, and Gate C needs an answer for dev-server inputs.
- **Cost ledger: does not hold on every path.** The rule is sound for planned Limora generations and for style fixes, where 5a and Gate B both require a yes. It leaks in four places:
  - fallback hops and ancillary calls (A5, A6);
  - the step-1 brand preview (A6);
  - the "just do it" path (A3);
  - the step-8 line "Fix whatever is still borrowed", which has no cost guard in workflow.md; only SKILL.md's Fixes stop covers it.
- **Security: intent good, claims overstated.** No shipped scripts or hooks are visible in the bundle, and asking before a new MCP or dependency is consistent. The network claim is false as worded (A7). Publishing and the video are opt-out (A8). The Stop-hook claim may fail transitively (A9). There is no untrusted-content rule (A26).
- **Followability: partial.** There is no home for the content spec, no detection method for taste-skill, no tooling check, and a fallback checklist full of undefined jargon (A11, A15, A22, A23).
- **Missing pieces:** real-content collection after the ask-gate (A12), fallback rows for four asset kinds (A27), a complete report format (A19), and a staleness policy (A23–A25). CHANGES.md itself discloses that the skill has never been run end to end.

## Verdict: SHIP WITH FIXES

The draft is not taggable as it stands. All blockers are text edits plus two live checks; none needs a redesign. Before tagging v1.0.0:

1. Unify step numbering across SKILL.md, workflow.md, _index.md and CHANGES.md, and fix every "step 7" reference (A1).
2. Settle one plan-confirmation point and correct the stop-point list (A2).
3. Define what "just do it" and unattended mode waive; spend consent is never waived (A3).
4. Specify the Limora-not-connected path: provisional P1 lines, then re-price and re-confirm after connection (A4).
5. Close the ledger holes: fallback-hop costs, split and background-removal lines, unpriced tools, and no Limora call before the plan (A5, A6).
6. Rewrite the network claim as an accurate allowlist, and make publishing and the video opt-in (A7, A8).
7. Inspect the installed taste-skill's `gate.mjs --start` and its Stop hook, then either remove the arming step or disclose it (A9).
8. Say how Gate C runs against a dev server, or declare it not runnable there; define `--profile` (A10).
9. Rewrite Gate D to be self-contained, remove the Contacts line for real products, and add an app-screen variant (A11).
10. Add the real-content step after the ask-gate pick, and fix the skip path, Gate G and the 3d/3c order (A12, A13).
11. Verify component.gallery live: component names, URL pattern, and what a page actually shows. Then correct the mappings (A14).
12. Complete the report format and the never-translate token list; translate _index.md (A19, A20, A21).

The remaining Minor and Nit items (A15–A18, A22–A29) can follow in v1.0.1. A23–A25 are cheap and worth doing now, since they remove every hard number that will go stale.