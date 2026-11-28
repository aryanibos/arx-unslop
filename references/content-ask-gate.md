> Copyright © 2026 Arya Isnaidi. Licensed under the MIT License — see [LICENSE](../LICENSE).

# Content ask-gate

A skill should make you think, not make you obey. This is the ask-gate of arx-unslop: when the user does not know what a section should hold or what to call its content, the skill stops and asks — with real recommendations, not with a guess. Then it collects the real content for the pick.

## When it triggers

- The user says they don't know what goes in a section, what a section should be called, or what content belongs where. The typical case is a vibe coder staring at an empty section: they know the product, but not the words or the pieces for that part of the page.
- The agent itself cannot infer a section's content from the insight or the existing screen, and any content it wrote would be invented.
- A section's content was decided earlier but the user now hesitates ("is this the right thing to put here?").

It does **not** trigger when the user already knows the content, or when the content is copied from the product itself (its real features, prices, names, data). Known content is built, not asked about.

## First: ask for the user's own reference

Before any recommendation, ask the user one question: do they have a reference for this section? A reference is anything that shows what they want: a URL, a screenshot or image, a Figma link, or a few lines of text describing it.

- **If they have one, read it first.** Open the URL, look at the image, read the text. The reference is the anchor for this section: it shows the user's taste, which no recommendation list can guess.
- **Map the reference to a component pattern.** Find the component on component.gallery whose pattern the reference follows (see "Look it up" below). Present the pick as "like your reference" — the component's name, how the reference builds it — plus one or two alternatives from the same lookup, so the user can still say no.
- **If the reference and component.gallery disagree, the reference wins.** component.gallery is a pattern library; the user's reference is what they actually want. Say so when it happens, and record the reference as the source of the pick.
- **If they have no reference,** go to component.gallery below.

## Then: component.gallery

The next place to look is **component.gallery** — https://component.gallery/ — a free repository of interface components collected from real design systems. No account, no MCP, no credits: the agent reads it with the browser or a fetch, read-only, and sends it nothing about the product.

Why this source: a component page shows the same pattern as many different design systems ship it, with the names each system gives it. That is what an unsure user needs to name a section — not one opinion, but the real range of what the thing is called and how it is built.

**What a component page yields:**

- the component's shape: its structure and its parts;
- its naming variants: the names different design systems give it (an accordion is also called Collapse, Disclosure, Expander…);
- examples from design systems: how those systems ship it, with its markup and usage guidelines.

**What it does not yield:** the product's own content. The page says what an accordion is and when to use one. It does not say which questions this product's customers ask. That content comes from the product or from the user (see "Then collect the real content").

How to use it:

1. **Look up the component index, then map.** Open the site's component index and find the one or two components whose pattern fits the section. Do not map from memory and do not assume a component exists. Examples verified on the live index:
   - a list of questions fits **Accordion**;
   - customer words fit **Quote**;
   - a set of choices fits **Tabs**;
   - a long list fits **Pagination**;
   - a gallery of pictures fits **Carousel**.

   Anything else is a lookup, not a given. A pricing section, for example: check the index for a pricing-table component before naming one. If there is none, say so and look for the closest pattern (a table, a set of cards) or use the fallback source below. If the mapping is unclear, say so and ask the user which component the section feels like.
2. **Fetch the component page** at `https://component.gallery/components/<slug>`, with the slug taken from the index, never guessed (verified live: `/components/accordion`). Read the pattern: its structure, its naming variants, and how the design systems shown there build it.
3. **Present 3 to 5 recommendations**, numbered, one line each: what the component is called, how it is built, and when it is the right choice. Shortlist them for this product's insight first. Present them in the user's language, keeping the component's name in English beside the explanation so the user can find it on the site. You may add what this product could put inside each one — a bakery's accordion could hold delivery questions — but label that as your own suggestion, not as something the site says. When the user gave a reference, present the recommendation that matches it first, named as "like your reference", with the others as alternatives.
4. **Always offer "choose your own" and "write it yourself".** The user may name the content themselves, mix two patterns, or describe something else entirely — or write the section's content in their own words (see "Write it yourself" below). Those answers count as much as any recommendation.
5. **Record the pick as the section's content spec** before building: the name, the kind of content it holds, the pattern it follows, who made the pick, and where the recommendation came from. The rebuild (workflow step 6) follows that spec.

## Write it yourself

Always offer a "write it yourself" option alongside the recommendations, in the user's language. The user writes the section's content in their own words — a headline, bullets, a quote, or a description of the pattern they want.

- **Limit: 3,000 characters per section.** Say the limit when you offer it ("write it yourself, up to 3,000 characters"). A section holds a headline, a subhead, a few bullets and maybe one quote — about 1,000–1,500 characters in practice — so 3,000 leaves room without letting a whole page of copy into one section.
- **Over the limit: never truncate silently.** If the user pastes more than 3,000 characters, say so and ask them to pick the part that belongs to this section. A silent cut is a silent decision, and this skill does not make those.
- **The free input counts as the user's own words.** It is recorded as the pick's source, and it still goes through the same "collect the real content" step below when it only names a pattern instead of giving the content.

## Then collect the real content

A pick decides the kind of content, not the content. "FAQ" is not the questions, and "customer quotes" is not the quotes. After the pick, get the real thing, in this order:

1. **From the user's reference**, when one was given: the reference may already hold the content.
2. **From the product:** the existing screen, the codebase, the user's own material.
3. **From the user:** ask for it. This is a second question about the same section, and it is not a repeat of the first: the first asked what kind of content, this one asks for the content.
4. **If neither has it**, one of two things:
   - build the section with stand-ins, each marked `data-assumed` and listed in the report as a stand-in;
   - or leave the section out, and list it in the report as left out because its real content is missing.

**Proof is never stood in.** Reviews, quotes, customer names, statistics and figures are either real or absent. A section that needs proof the run does not have is left out.

## The scroll moment (landing pages and heroes)

When the run is a landing page or a hero, the ask-gate asks one more thing besides
the section content: what should scrolling *do* on this page, in one sentence?
("Scrolling cranes the camera from the shopfront to the watch on the counter.")

- Offer the pattern menu from `references/design-quality.md` as the options — a
  frame-sequence film, a layered stage, a path that draws itself, a sideways reel,
  a type move, a reveal, a looping video hero — plus "quiet page", which means no
  scroll moment at all. A quiet page is a valid pick, not a failure to choose.
- The user may also give their own reference for the moment (a URL, a video, a few
  lines of text). The reference wins over the pattern menu, the same as for section
  content.
- Record the pick with the direction (step 3d): the sentence, the pattern, who
  picked it. The direction stop is its correction point. The rebuild (step 6)
  builds it with that pattern, and step 7 checks it at the scroll checkpoints.
- If the user does not know and hands the choice over ("just pick something"), the
  agent picks the pattern that fits the insight best, says which one and why, and
  the direction stop is where the user corrects it. Silence is not a pick: the
  question is restated once at the direction stop, and a page still without a
  moment is built quiet.

## Skip and silence

They are different, and they end differently.

- **Skip** — the user hands the choice over in words: "just pick something", "just do it", or the equivalent in any language. An unattended run counts as a skip too. The agent picks the recommendation that fits the insight best, says which one and why, and says where the user can correct it. A skip lets the agent pick the kind of content. It never lets the agent write fake content.
- **Silence** — the user does not answer the question. The agent makes no pick. It restates the open question once, at the next stop. If it is still unanswered, the section is built from the product's own real content only, or left out and reported as undecided.

## Every path has a correction point

| How the section was decided | Where the user can correct it |
|---|---|
| The user's pick, or the user's own words, at step 3c | The direction stop (end of step 3), which shows the content picks. |
| Agent pick on an explicit skip, at step 3c | Now, or at the next stop the run makes. The direction stop shows it; when that stop is waived under "just do it", the next stop after it does. |
| Silence at step 3c | The question is restated once at the next stop. |
| Any pick made in a step-6 re-run | Right after that section is built: the agent shows the section with the pick named, before moving on to the next section. |
| Any pick in an unattended run | The report, which lists every pick with its reason. |

At a correction point, show the wording as it will appear on the page. The spec is recorded in the user's language and translated into the existing page's language when step 6 builds it, so the translated wording is what the user checks.

A correction in code is free. A correction that needs a new or changed picture is a fix and needs a yes.

## Rules

- **Never fill an undecided section with invented content.** No invented statistics, reviews, quotes, customers, figures or proof — ever. No path in this file ends in content the agent made up and presented as real.
- **The user's reference wins.** When a reference the user gave and a component.gallery pattern disagree, build the reference. Say so, and record the reference as the source of the pick.
- **Free input is capped at 3,000 characters per section, and never cut silently.** Over the limit, ask the user to pick the part for this section.
- **Ask once per stop, then move on.** Don't re-ask the same section in a loop. One restatement at the next stop is allowed after silence. A section still undecided when the rebuild reaches it gets the ask-gate once more there (see below). Asking for the real content after a pick is a different question and is always allowed.
- **Take the approach, never the copy.** A recommendation's approach (how the component is built, what it is called, when it is used) is the material. Never copy a design system's or a reference's screens, words, logos or illustrations.
- **The pick is binding for the build.** Step 6 builds with the design that was already decided — the recorded content spec, filled with the real content collected for it, adapted to the agreed direction. Never swap in a different component after the pick without asking.
- **If component.gallery has no matching component**, say so plainly, then fall back in this order: a reference MCP (P6) if one is connected, otherwise the insight alone. Report which source the recommendation came from. If no recommendation exists at all, the section waits for the user's own words.

## Where it sits in the workflow

- **Step 3c**, inside step 3, before the directions are written (step 3d) and before the direction stop: every undecided section gets its ask-gate here, so the direction stop also shows the content picks and lets the user correct them.
- **Step 6, again if needed:** if a section's content is still undecided when the rebuild reaches it, stop at that section and run the ask-gate there instead of inventing content to fill the gap. The direction stop has already passed, so this re-run has its own correction point: show the built section with the pick named before moving on.
- **Gate G** (`gates.md`) checks it in two parts. G1, at step 3, checks that the ask-gate ran where it should have and that every section ended as the user's pick, the user's own words, an agent pick on an explicit skip (announced), or undecided. G2, after the rebuild, checks that the build followed each spec, that the content is real or marked, and that every step-6 pick was shown.
