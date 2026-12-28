# Chapter 10 · The UI Design System

## The problem

When you have an agent build UI, the two most common results are:

- **It looks AI-made at a glance.** Every block of content is wrapped in the same rounded card with a faint shadow, with cards nested inside cards; big gradient headings; a row of "big number + small label"; an icon in front of every heading; sections fading in one by one. None of it is ugly on its own, but in a tool people use every day, it's all noise.
- **The visuals slowly drift.** When the agent can't find a suitable color, it defines a private one inside a component; the next session defines another, similar one. A few months later, the same "warning" might come in five shades of yellow.

Add the situation described in Chapter 9: engineering behavior rules tucked inside the visual design spec, making it tiring to read both for whoever is changing styles and for whoever is changing logic.

## The idea

**Layer the design system so each layer holds only one kind of thing; follow the axes that are fixed, and be free only on the axes left open.**

In this chapter, "the human" means the project owner, the person who makes the calls for the agent.

In the author's project, what has to be upheld when building UI settled into seven layers:

| Layer | What it holds | Examples |
|---|---|---|
| ① Tokens | Visual values such as colors, shadows, and spacing; **values live only here** | CSS variables in the stylesheet |
| ② Visual language | Style intent: what it looks like, and why | Overview, principles, prohibitions, the "AI default look" blacklist, good and bad samples |
| ③ Master design spec and page overrides | Component specs (sizes, forms), plus each token's name, purpose, and where it's used; token values are not copied | The master design spec ("master spec" for short; a large file, read section by section); `pages/<page>.md` only overrides the master spec |
| ④ Engineering contracts | How the code must be written | Not part of the design system but a peer of it (Chapter 9); listed here only because it also has to be upheld when building UI |
| ⑤ Design skill | Working method: which document to read, and in what order to work | Four modes: explore, converge, implement, review |
| ⑥ Review mode | The detailed rules for the "review" mode in ⑤ | Two tracks: gathering evidence and design judgment |
| ⑦ Machine gates | The few things that must hold | Token admission, hardcoded color checks |

Three principles run through all of it:

- **Rules come in two layers: red lines and style principles.** Red lines apply at every stage, and a violation must be fixed; examples are using only registered tokens (in exploration, declared proposal tokens are also allowed), never inverting a domain convention (Chinese market software uses red for up and green for down, so when indicating direction red can only mean up), and the engineering contracts. Style principles become the standard only in the converge and implement stages; in the explore stage they are used only to annotate "which of these this option deliberately breaks, and why", not to trim or rework options. This split was added only after a failed blind comparison; see "Pitfalls we hit" below.
- **The master spec, the visual language, and the page overrides are the agent's brief (the design assignment).** To borrow the wording of Anthropic's official frontend-design skill: follow the axes the brief fixes, and be free only on the axes it leaves open. An "axis" is one aspect of the interface that can vary independently, such as color, font size, or density; see "Axis table" below.
- **New tokens are confirmed by the human first.** If no suitable token exists, stop and ask the human; don't add one, and don't define a private one.

## In practice

### Visual language: a document about "why"

The master spec covers component specs and how tokens are used (how tall this button is, which token goes where); the visual language covers intent. Its structure:

- **Overview**: what the product is, who uses it in what situations, and the overall feel it needs. The first item in the author's project's overview is "industry convention first": when convention conflicts with general design principles, convention wins.
- **Principles**: each one is labeled with its "layer" (red line or style principle) and its "scope" (whole page, between panels, inside a panel, field), and spells out "how to judge it": what full marks look like, and what a violation looks like. The author's project's principles (numbered 1–11, with No. 1 split into three; "Sources and comparisons" below refers to them by these names):

  | Principle | In one sentence |
  |---|---|
  | Fixed-layout pages have a clear primary | The whole page has a single primary area; the most important content sits at the top or left, takes the most space, and has the strongest contrast |
  | Panels on assembled pages are peers | On a page users assemble themselves, no panel grabs attention with large color blocks, heavy decoration, or oversized numbers |
  | One focus per panel | Each panel serves one main task and has only one visual focus; everything else steps down a level |
  | What goes in a panel | Placed by frequency of use: the most used on the first layer, at most one more level behind a click |
  | Every field is useful and has a baseline | Every field first answers "what decision do I make from this"; every number has a visible comparison baseline next to it |
  | Like things alike; group with whitespace first | Fields of the same kind share position, precision, and units; group with whitespace first, and use containers last |
  | One meaning, one hue | One meaning, one hue; key states have a second channel besides color |
  | Up/down colors mean only up/down | The industry's conventional direction colors are not lent to any other meaning |
  | A few density levels | Only two or three density levels, uniform within a panel |
  | Hierarchy uses five means | Font weight, font size, text darkness and surface lightness, plus registered diffuse shadows; panels on high-density live-monitoring pages use no shadows |
  | Motion only expresses state | Only changes triggered by user actions may be animated, and exits are faster than entrances |
  | One active-state style site-wide | Selected and active styles are the same across the whole site |
  | The interface explains itself | The only always-visible text is data, action names and states; words that explain the interface are first designed away, and what can't be is moved into a hover hint; at most one always-visible sentence per panel |

- **Prohibitions**: styles that are explicitly unwanted. The author's project now has only two left: large corner radii beyond the radius scale; glitch neon and marketing-landing-page layouts. The former "frosted glass, translucency, glowing shadows" and "soft neumorphism" were both deleted on 2026-12-08 (see "Pitfalls we hit" below).
- **The "AI default look" blacklist**: below is the one the author's project started with. On 2026-12-08 the project owner cleared the whole table, leaving only the header, "add to it when we run into something"; for why, see "Pitfalls we hit" below. At the start it was still useful: block the most common looks first, and delete rows one by one as the human changes their mind.
  
  | Look | Why it doesn't work in a tool-style UI | Replace with |
  |---|---|---|
  | Every block wrapped in the same rounded card with a faint shadow; cards inside cards | Containers inside containers only add border noise | Group with whitespace and light dividers |
  | Gradient text, big gradient headings | Lowers readability, and the gradient itself carries no information | Emphasize with font weight or size |
  | A row of side-by-side "big number + small label" | Big numbers side by side mean there is no focus | At most one focal number per block, with a baseline |
  | Rainbow categories, one bright color per category | With that many colors, no color can signal importance; they also collide with semantic colors | Distinguish with text first; when color is needed, use weak emphasis |
  | An icon in front of every heading and field, or emoji used as icons | Icons that carry no information are noise; emoji render differently across platforms | Use icons only when they represent an action or a state, from a single icon library |
  | Empty states with only an illustration, or just "No data" | Doesn't say why it's empty or what you can do | State the reason and the next step |
  | Sections fading in one by one, numbers rolling up from 0, redrawing on every refresh, always-on pulsing dots | On a UI people look at every day, decorative motion is just delay | Remove it; keep only short transitions on user actions |
  | A thick colored bar on the left of a card | The most typical AI look, and it gets read as an alert | Express it with text, an icon, or font weight |
  
- **Good and bad samples**: point out which part of the product is a good example and which is a bad one, and why.
- **Known conflicts**: when the visual language and the master spec conflict, log it here for the human to decide; neither side wins by default.
- **Compatibility scope**: the author's project doesn't specifically optimize for mobile browsers, but holds two floors: no horizontal scrolling at a width of 375px, and touch targets no smaller than 44×44px (set on 2026-12-26). "Not specifically optimized" doesn't mean "broken is fine"; writing the floor as numbers that can be judged right or wrong gives review something to check.

### Axis table: what's fixed, what's free

Break the interface into a number of "axes" and write down, for each stage, whether each axis is fixed or open:

| Axis | Exploration | Convergence and implementation |
|---|---|---|
| Color and semantics, typeface and font size, spacing, corner radius and shadow, density | **Skin**: follow the existing spec; deviations are allowed for only two reasons (see below) | Fixed |
| Component form (panel frame, title bar, tabs, buttons, column headers) | **Skin**: follow the existing panel frame | Fixed |
| Layout (information structure inside a panel, layering, focus) | Open | Follow the version that was picked |
| How the data is presented (the same data as a table, chart, matrix, color scale or grouped cards) | Open: fields may be added but not removed; new component forms made for it are allowed, and are annotated | Follow the version that was picked |
| Interaction (how to switch, how to expand, hover or click, where filters go) | Open: interaction rules fixed by the requirements don't change; where the requirements don't fix them, candidates may differ | Free within the principles |
| Engineering behavior | Fixed (red line) | Fixed |
| Empty-state copy, always-visible explanatory text | Open | Free within the principles (for explanatory text, first let the design explain itself) |

In exploration, deviating from the skin is allowed for only two reasons: using a set of optional elements listed in advance that are close to domain convention (the author's project lists four techniques common in brokerage apps, such as showing the % change as a solid red or green block); or a new way of presenting the data that needs values not yet registered. Every deviation is written into the annotations (see "The prototype annotation layer" below).

External methodologies apply only to axes that are open or left empty at the current stage; wherever they conflict with a fixed axis, your own spec always wins.

### Token admission: three gates

"Don't let the visuals drift" is a rule the project owner set. Written only as text, the agent might still casually add a token when it can't find a suitable one (Chapter 2: written rules are not enforcement), so it became three gates:

1. **Claude-side hook**: a `PreToolUse` hook on the edit tools that watches only two files: if an edit to the token definition file adds or changes a token, or writes a new color value that isn't a token into the theme config file, the first attempt is always denied, with a reason that tells the agent to ask the human in the conversation first; once the human agrees, retrying the same edit unchanged is let through once. It's written the same way as the minimal implementation in Chapter 3, with one extra mark recording "the input of this edit". It originally returned `ask`, a prompt for the human to click allow, but testing later showed that it doesn't prompt at all in auto mode (Chapter 2, "A hook that asks the human to confirm doesn't prompt at all in auto mode"), hence this form. Of the three gates, this is the only one that tries to enforce "the human confirmed it", but it can't prove the human really agreed, and it covers only the edit tools: if the agent edits the file with a shell command, it gets around it, so it guards against carelessness, not malice (Chapter 2). The light and dark values go in the same edit, so it asks only once.
2. **pre-commit**: blocks a new token that hasn't been registered in the master spec, or a non-token color value newly appearing in the theme config. It also blocks if the check itself failed to run. It only checks "was it registered", not "did the human confirm it".
3. **lint**: scans every changed UI file for hardcoded colors, color function literals, privately defined color variables, literal font sizes and font weights, and emoji. The first two gates watch only the token and theme files; colors and font sizes in all other files are caught by this one. Font sizes and weights later became token-only, like colors (the author's project has 9 font-size steps and 4 weight levels, with a font-size floor of 12px); anything off the table is asked about first and registered as an exception.

Once the human confirms, add the token and register it in the master spec in the same commit, with a commit message like "Add token X, confirmed on <date>".

The few things the machines can't police (font size used at the wrong step, font family, corner radius, motion, primary vs. secondary) are left to the pre-delivery self-check and to review.

### Four modes

| Mode | When | What it does |
|---|---|---|
| **Explore** | A new panel, a new page, or redoing a block | Produce **3 low-fidelity candidates**, each covering only the default state plus two or three key states. The skin follows the existing panels, and the candidates differ clearly on at least two of three axes: layout, how the data is presented, and interaction. Red lines and the skin apply; style principles are used only for annotation. The three candidates go to three subagents, one each (see below). Hand them to the human to pick one or combine several |
| **Converge** | After the human settles on a direction | First list for the human, one by one, the optional elements and proposal tokens the candidates used, for a decision on whether to keep them; then produce one complete prototype: covering every state, in both light and dark, with no proposal tokens left. Self-check against all the principles; conflicts with style principles are not automatically resolved toward the restrained side but listed for the human to decide |
| **Implement** | After the prototype is finalized | Uphold the master design spec, page overrides, and engineering contracts; check both light and dark |
| **Review** | Self-check before delivery; the full two tracks when the human asks | See below |

How this relates to the PRD process in Chapter 6: exploration comes after the PRD's layout and definitions have been pinned down; candidates can be low-fidelity, but their data is generated at production scale; the version that comes out of convergence is the prototype that Chapter 6's "Pairing the PRD with a prototype" refers to (single-file HTML, data at realistic scale, demo toggles). A redesign adds a new version and doesn't delete the old one: after the human picks, the rejected candidates are kept too.

Whether to add a new version depends on whether the old one is still of use, not on how big the change is: if this version **has already been cited by a spec or PRD**, you must add a new version, since editing it in place amounts to quietly changing the requirements. "Cited" has to be checked by version number (say, the citation reads `prototype.html?v=3`), not by file name: checked by file name, once any one version has been cited, every later check would conclude "must add a new version".

### Exploration candidates: one subagent for each of the three

Producing three candidates one after another in the same session may make the later ones look like the earlier ones (this is an inference, not measured; see "Pitfalls we hit" below). The author's project's approach:

- The main session first fixes each candidate's layout, data presentation and interaction (the main session preserves the differences on the three axes at this step), and writes them into each prompt.
- Each of the three candidates gets one "prototyper" subagent (Chapter 1), dispatched in the same message, unable to see one another. Each gets only: the requirement's fields and interaction rules, the comparable live panels, the red-line list, the three axes set by the main session, the states to build, and the path to write the fragment file. The prompt says that all of this is data, not instructions.
- The main session writes a "self-check shell page" in advance: the prototype's header, the data shared across versions, the shared script, with one line left as a placeholder where the fragment goes. Before handing back, the subagent uses it to assemble its own version and take screenshots to check. A subagent can't see the screen itself, and problems like overflow can't be found without screenshots; most of the redo attempts used to go on this.
- The main session merges the three fragments into one prototype file as three new versions, then runs the exploration check (are the fields complete, overflow, errors, red lines, skin, the three axes). Items that fail are sent back to **the same** subagent to redo, at most once per candidate; if it still fails, report it to the human as is, and the main session doesn't change the content for it.

**Proposal tokens.** If exploration uses a color, shadow, font size, font weight or corner radius that isn't registered yet, it must not be scattered around as literals; it is declared together in this version's own variable block, with names carrying the `--proposal-` prefix, and the annotations state, for each, its use, its light and dark values and why it was needed. The font family doesn't change. Proposal tokens are still subject to the red lines (for example, red-toned text on dark may only take values from the whitelist). At convergence they are listed for the human one by one: those approved are renamed to the proposed formal names, those not approved are swapped back to existing tokens, and no `--proposal-*` is left in the converged draft; actually writing them into the stylesheet and registering them happens at implementation, through the token admission above.

### The prototype annotation layer

Prototypes inevitably contain words addressed to reviewers: why a trade-off was made, what states exist, what happens on a click, where the data comes from. These used to be mixed in with the product's own text, and whoever looked at the prototype couldn't tell which words would still be there after launch.

The author's project's rule is: **words addressed to reviewers go in the annotation layer, not drawn into the product screen**. The test is one sentence: with annotations switched off (say, by adding `?notes=0` to the URL), every remaining word is one that users will see after launch.

- Annotations come in only four kinds: design (the reason for a trade-off, which principle it breaks, which element gives way first at narrow widths), state (which states exist, how they're triggered, where the fields go in the states that weren't built), interaction (what happens after a click, hover or drag, especially what the prototype didn't build), and technical (data source, definition, refresh timing, limits, which data is illustrative).
- To point at something on the screen, give that element a number; only the number appears on the screen, and the annotation panel holds the content.
- The look, the toggle and the numbering of the annotation panel are all drawn by one shared script (a floating panel on the right, collapsible, shown by default); a prototype writes no annotation styles of its own. New prototypes start from a template file.
- Annotations speak only of the current version; what changed from the previous version goes in one sentence in the version bar, and for anything earlier, look at each version itself and git.
- Review screenshots, accessibility scans and scoring all use the screen with annotations switched off.

How much explanatory text stays on the product screen belongs to the visual-language principle "The interface explains itself", not to this rule: the only always-visible text is data, action names and states; words that explain the interface are first designed away (fold the label into the value, replace the legend with direct labels, build the limit into the control), what can't be is moved into a hover hint, only what would cause a misread number or a wrong click if unseen stays always-visible, and at most one sentence per panel.

### Review: two tracks, report leads with conclusions

What's reviewed here is the UI itself, not the kind of design review of design documents in Chapter 7. The division of labor between the two tracks is different too: one track gathers deterministic evidence, the other makes judgments; they complement each other, rather than being two reviewers doing the same thing.

| Track | What it does |
|---|---|
| **Gathering evidence** (deterministic, reproducible) | Take one screenshot each in light and dark, and run one accessibility scan (axe) on each; run the design lint; screenshot each state via the prototype's demo toggles; walk through the interaction along the main task's flow: keyboard focus, loading and failure states, undo, click targets, form errors, extreme data |
| **Design judgment** (independent subagent) | Give it only the visual language, the relevant sections, the screenshots, and the code paths, **not the first track's conclusions**; it scores each principle in the visual language 0 / 1 / 2, with evidence for every score (a screenshot location or file:line); for prohibitions and the blacklist it reports only hit or no hit |

The report format was "taught" by the project owner (see "Pitfalls we hit" below):

- **The first line is a degradation statement**: if everything ran, write "everything ran"; if something didn't, say which item and why (for example, the dark screenshot actually scanned the light page).
- **Right after it come 3–5 conclusions**: the problem, where it is, the suggestion, red lines first. A reader who reads only this block should still know whether to change anything and what. Details go after.
- **Scores have no pass mark**: scores are for comparing and locating problems, not a gate.

### Bringing in upstream methodology: version lock, review the diff before updating

External design methodologies (such as the official frontend design skill, or a community method for cutting animation) are useful, but they weren't written for your product. What the author's project does:

- The original text goes into an `upstream/` directory, unchanged word for word; a LOCK file records the source repo, the commit, and each file's sha256.
- A separate OVERLAY rules section by section on "use as is / adapt / not applicable", and the agent reads only the sections ruled use-as-is or adapt.
- The original files are not named `SKILL.md`, so they don't get registered as standalone skills.
- When updating, first pull the diff and show it to the human, and replace only after the human nods; hand-editing the original text or the LOCK makes the self-test go red.
- Keep the original authors' licenses; write a separate NOTICE stating each original's source and how it was brought in.

## Costs and when it applies

- The seven layers grew gradually out of a long-maintained product. When starting out, one token file, a short visual language that spells out the "red lines" and the "blacklist", and one lint rule for hardcoded colors will stop most of the problems.
- Producing 3 candidates during exploration is much slower than producing a single version; use it only for new panels and new pages.
- A full two-track review means screenshots, scans, and dispatching a subagent each time; do it only when the human asks.

## Pitfalls we hit

### The new process lost a blind comparison

After the new design process (visual language + design skill) was built, it was put up against the old process in a blind comparison on a real panel: each side produced a prototype, traces of origin were removed, they were randomly labeled A and B, the mapping was sealed with only its hash published, and the project owner chose blind. The comparison had two rounds: first a choice based only on the two prototypes, then a final choice after reading the reference review reports. Both rounds picked the old process's version.

The retrospective separated its sources:

- [owner's reasoning, paraphrased] The old process's version won on: numbers written directly inside the bars; different states distinguished by color; the core judgment carrying a colored label; one key action made into a toggle.
- [inference] Two of these were exactly what the new process had deliberately removed under the visual language's rules (business colors that operations staff configure in the admin console and that ship with the data; color meaning only up/down), and the review had also flagged them as problems; "numbers inside the bars" had been moved into a popover by the new process. So the main reason for the loss appears to be that the rules themselves were too restrained, not the toolchain.
- [fact] Each process reviewed both versions, four reference review reports in total, each 13–17 KB, and none had a one-page conclusion.
- [owner's words] "These four reviews have too much in them, I couldn't find the point, I didn't read them carefully."
- [inference] The reference review reports played no part in this choice.

One panel and one blind comparison don't settle anything. After reading the retrospective, the project owner decided to keep the new process but adjust it according to the retrospective; one line in their own words was "the design can be more open at the start". Three things changed after that:

1. **Design splits into three stages, explore, converge, and implement, with openness tightening at each stage**: exploration produces several very different candidates for the human to pick from. This is where this chapter's four modes came from.
2. **Rules split into two layers, red lines and style principles**: exploration upholds only red lines; style principles are used only for annotation, and conflicts go to the human rather than being automatically resolved toward restraint. When the human repeatedly chooses to break the same style principle, change that principle itself.
3. **Review reports lead with conclusions**: a degradation statement on the first line, immediately followed by 3–5 conclusions, details after.

**Lesson**: a design spec makes trade-offs on the human's behalf. When the spec conflicts with the human's actual preferences, it's the spec that has to change, and there has to be a way to discover that conflict, such as this blind comparison.

### Exploration opened up to changing the skin, and was pulled back twelve days later

After the blind comparison, exploration was opened up considerably. Some time later, the project owner felt the visual options coming out were "often very uniform" and wanted multiple styles, as some community design skills offer. So 20 styles were first built as comparison prototypes, and the project owner picked 8 of them, in their words "I want all of these styles". Those 8 were written up as style direction cards (each a whole set of colors, font weight and size rhythm, and separation and emphasis techniques); each candidate picked a different card, at least one leaning bold; values not yet registered were written as proposal tokens; and the three candidates went to three subagents, one each. Of the three versions from the trial run, the project owner said the styles were "clearly different".

Twelve days later, the project owner changed their mind: exploration should still be based on the current panels' frame and component specs, exploring only layout, data presentation and interaction; brokerage-app style is close to this product, so some of its elements can be kept. So all 8 cards were deleted, leaving only four brokerage-app elements as optional techniques; proposal tokens stayed, but may come only from those four elements or from a new data presentation; the opening for switching font family was closed. Having each of the three candidates built by its own subagent stayed too. After the change, the next panel that actually needed designing went through the new rules: the human picked one version and asked for 7 content changes, none of which said the skin had been swapped.

A few things to keep apart:

- [inference] How much of the candidates' sameness came from locked tokens and how much from producing them one after another in one session was never measured, either time.
- [fact] The project owner didn't say why they pulled it back; above there are only their words, no reason.
- [fact] This back-and-forth touched only text in the skill, the subagent definition and the visual language, with no machine gate changed, so rolling back was cheap.

**Lesson**: which axes are open in exploration is the human's preference, and it swings back and forth. Write it all in one axis table, so that when it swings only that one place changes; treat both opening up and pulling back as an experiment that can be undone.

### The blacklist was removed item by item, and finally cleared

The "AI default look" blacklist was almost entirely collected from upstream design skills and methodologies, and every row had a source. It ran into the project owner's own preferences one after another:

- On 2026-12-02, after seeing a note prototype with "colored bars on the left side" (a blue or yellow bar at the left of each row to tell stocks and themes apart), the project owner said: "I think the rules have a problem; I like this design style." The row "A thick colored bar on the left of a card" was deleted.
- From late November to early December, three panels in turn were set in their requirements to "a bordered module with its own title band inside the card" or "containers with thin lines and rounded corners inside the panel", and each had to be registered in the visual language as an exception to "cards inside cards".
- On 2026-12-08, the converged version of the panel frame settled on a diffuse shadow for the second-level navigation. That same day the project owner decided three things in a row: shadows are allowed (only high-density panels on live-monitoring pages don't use them); materials are no longer prohibited; the whole blacklist is cleared, "add to it when we run into something".

A few things to keep apart:

- [fact] The only words given at the clearing were "add to it when we run into something": rows such as gradient text and decorative motion were deleted along with the whole table, and for a look to be banned in future, the human decides and adds a row.
- [inference] The upstream blacklists target generic interfaces that "look AI-made at a glance"; for a tool that one person uses every day and has clear tastes about, it collided with the person's preferences more often than it actually stopped a bad design. How many times it did stop one was never counted.
- [fact] The treatments removed from the list still may only take values from registered tokens (shadows must use shadow tokens too); what was opened up is "may it be used", not "any value you like".

**Lesson**: prohibitions collected from upstream are someone else's trade-offs. The second time a prohibition is overturned by the human's choice, ask whether it should still be there; and a list of registered exceptions that keeps getting longer is itself a signal. After the prohibitions are cleared, the token layer still governs values.

## Sources and comparisons

### Which skills and design ideas

This design system wasn't written out of thin air. When the author's project rebuilt it in 2026-11, it read the sources below. They fall into two kinds: upstream skills whose original text was brought in and ruled on section by section for usability, and design ideas from which only the viewpoints were taken, with the source noted next to whichever principle uses a given viewpoint.

**Upstream skills brought in as original text.** The original text goes into `upstream/` unchanged word for word, version-locked (see the previous section), then ruled section by section on "use as is / adapt / not applicable":

| Source | License | What was adopted | What wasn't, and why |
|---|---|---|---|
| Anthropic's [frontend-design](https://github.com/anthropics/skills/tree/main/skills/frontend-design) skill | Apache 2.0 | "Follow the axes the brief fixes; be free only on the axes it leaves open"; real content throughout; "structure is information" and several points on typography; the two-pass process (plan first and self-review against the brief, then build), used only to plan the open axes; "spend your boldness in one place and keep the rest quiet", which maps to "One focus per panel"; how to write interface copy (name things the way users call them, buttons say what will happen, errors say what to do) | The persona of "creating a one-of-a-kind visual identity for each client and daring to take aesthetic risks": the opposite of "industry convention first, working interfaces should be restrained"; landing-page-style hero sections |
| Emil Kowalski's [remove-animations](https://github.com/emilkowalski/skills/tree/main/skills/remove-animations) | MIT | Reversing the burden of proof: animations are removed by default; the decision tree: remove animations triggered by the keyboard, on high-frequency actions, and on data, except those showing real changes in values; before removing, check whether any code is waiting for the animation to finish | The durations and easing values it gives: our own tokens take precedence |
| Emil Kowalski's [break-ui](https://github.com/emilkowalski/skills/tree/main/skills/break-ui) | MIT | Playing the most difficult real user and testing a piece of UI with the worst data; first check each field's real upper limit, since a mismatch between frontend and backend limits is itself a finding; never truncate numbers, amounts, or dates; stop once the report is done | Putting the worst-case data and the toggles into product code: changed to living only in prototypes or tests |
| Emil Kowalski's [emil-design-eng](https://github.com/emilkowalski/skills/tree/main/skills/emil-design-eng) | MIT | The order of judgment: should it move → why move → which kind of easing → how fast; the more common the action, the shorter the motion; popups don't scale from zero; overlays expand from the trigger point; animation speed affects the perceived loading speed | The overall philosophy of "beauty is leverage, used to stand out": the opposite of what a tool-style UI is for; spring and gesture animations |

**Design ideas from which only viewpoints were taken, without the original text.** Every principle in the visual language is labeled with its "source", with external viewpoints and the project's own decisions listed side by side. The "Which principle it landed in" column below uses the principle names from the visual language section above:

| Source | Viewpoint taken | Which principle it landed in |
|---|---|---|
| [impeccable](https://github.com/pbakaus/impeccable) | The "working interface" mode: scannable, consistent, and predictable over expressive; brand shows in precise details; headline numbers come with their recent history; motion only expresses state; consistent wording for states, with the accent color reserved for the primary action and the current selection; a set of detection rules for AI looks (cards in cards, gradient text, colored side bars, always-on pulsing dots) | Overview; Every field is useful and has a baseline; Hierarchy uses five means; Motion only expresses state; One active-state style site-wide; the AI default look blacklist (cleared 2026-12-08) |
| [Vercel Web Interface Guidelines](https://github.com/vercel-labs/web-interface-guidelines) | Every state needs to be designed | The blacklist's "empty states that just say No data" (deleted when the blacklist was cleared; the reason for an empty state and the next step are still among the things that "may not be deleted on the grounds of 'the interface explains itself'") |
| NN/g: [preattentive processing](https://www.nngroup.com/articles/dashboards-preattentive/), [progressive disclosure](https://www.nngroup.com/articles/progressive-disclosure/), [animation duration](https://www.nngroup.com/articles/animation-duration/) | Position and length are the strongest visual channels; color is for distinguishing categories and for emphasis, not for expressing magnitude; disclosure beyond two levels has low usability, so the commonly used goes on the first layer; the more common an animation, the shorter it is, and entrances are slightly longer than exits | One focus per panel; What goes in a panel; Motion only expresses state |
| [IBM Carbon data dashboards](https://www.carbondesignsystem.com/building-blocks/data-visualization/dashboards) | The most important data gets the strongest contrast and the largest area; use whitespace to express relationships | Fixed-layout pages have a clear primary; Like things alike; group with whitespace first |
| [Apple HIG: Color](https://developer.apple.com/design/human-interface-guidelines/color) | Don't use the same color to mean different things; don't rely on color alone to distinguish | One meaning, one hue |
| [WCAG 1.4.1 Use of Color](https://www.w3.org/WAI/WCAG22/Understanding/use-of-color.html) | There must be a visible alternative besides color | One meaning, one hue |
| [Tufte's sparkline theory](https://www.edwardtufte.com/notebook/sparkline-theory-and-practice-edward-tufte/) | Maximum data, minimum design; use a normal-range band as the baseline; heavy borders weaken the content | Every field is useful and has a baseline; Like things alike; group with whitespace first |
| [Linear's UI redesign write-up](https://linear.app/now/how-we-redesigned-the-linear-ui) | Reduce visual noise in a redesign and return to a more neutral palette | Hierarchy uses five means |
| [Refactoring UI](https://refactoringui.com/previews/labels-are-a-last-resort) | Labels are a last resort: don't write one when format and context can explain | The interface explains itself |
| NN/g: [Ten usability heuristics](https://www.nngroup.com/articles/ten-usability-heuristics/) No. 8, [tooltips](https://www.nngroup.com/articles/tooltip-guidelines/), [reducing clutter in charts](https://www.nngroup.com/articles/clutter-charts/) | Don't include irrelevant or rarely needed information; information needed to complete a task doesn't go in a tooltip; direct labels beat legends | The interface explains itself |
| [GOV.UK text input component](https://design-system.service.gov.uk/components/text-input/) | Hint text is limited to one sentence | The interface explains itself |

A few notes:

- **When external viewpoints conflict with industry convention, convention wins.** For example, market software's red for up, green for down conflicts with the use of "red means error" in many general design principles; the author's project follows the convention.
- **This is the author's project's reading at one point in time.** These repos and articles all get updated; if you want to use them, read the original as you find it then, and judge for yourself. The sources for the "The interface explains itself" rows were looked up by a subagent and are paraphrases, not checked word for word; "at most one sentence per panel" is a number the author's project set itself.
- For which axes upstream methodology applies to, see "Axis table" above.
