## Introduction & Tool Overview

Stitch (stitch.withgoogle.com) is a Google Labs tool that turns text descriptions, uploaded images (screenshots, wireframes, sketches), and voice input into UI designs and front-end code.
It is powered by Gemini and sits between ideation and dev handoff, not a full design-system tool.
Because it is prompt-driven rather than parameter-driven, the craft of getting good results is almost entirely about prompt wording, sequencing, and structure.

### Key Capabilities
- **Text-to-UI**: plain-English prompts, including palette and mood language, generate visual screens
- **Image-to-UI** (Experimental Mode): sketches or screenshots are converted into polished UI
- **Voice Canvas**: speak to the canvas; the agent interviews you about goals and edits live
- **Prototypes**: link multiple screens on one canvas into an interactive, clickable flow
- **Multi-screen generation** on an AI-native infinite canvas
- **Design system objects**: a persistent, reusable style/token definition that can be created once and applied across screens and projects (via `create_design_system`, `apply_design_system`, `create_design_system_from_design_md`)
- **Stitch MCP server**: exposes Stitch as a tool inside Claude Code, Cursor, Gemini CLI, Windsurf, and Cline, so an agent can generate/edit screens without opening the browser UI

### Two Operating Modes (choose before prompting, not through prompt wording)
| Mode | Model | Best for |
|---|---|---|
| Standard | Gemini 2.5 Flash | Fast layout generation, quick iteration, theme edits, Figma export |
| Experimental / Pro | Gemini 2.5/3 Pro | Higher-fidelity results, image input, complex layouts, better accessibility handling |

Pick the mode via the UI toggle before you start prompting. Standard is best for rapid screen-by-screen iteration; Experimental is worth the extra generation cost for hero screens, image-based input, or anything where layout precision matters most.

### Output / Export
- **Copy to Figma**: real Auto Layout, named layers, grouped components, editable text (not a flattened image)
- **HTML + Tailwind CSS export**: clean, responsive code that can be viewed, copied, or downloaded
- No native React/Vue/SwiftUI export; Tailwind HTML is the only code output
- Prompts that use consistent, semantic component names and stick to a standard spacing scale (e.g. Tailwind's default scale) produce cleaner, more exportable code than prompts built around arbitrary pixel values
- Third-party plugins exist (`html.to.design` and similar Figma Community plugins) for teams that need higher-fidelity Figma import than the native export provides

### Access & Credits
Stitch is currently a free Labs experiment, but generation is credit-gated and cost scales with complexity (a simple single-screen prompt costs a few credits; a complex multi-screen app can cost many times that). This has a direct prompting implication: get the structure right in fewer, well-specified generations rather than iterating blindly screen by screen. Batch generation and shared design-system application (see below) are credit-efficiency techniques, not just quality techniques.

---

## 1. Starting Your Project

Choose to start with a broad concept or specific details. For complex apps, start high-level and then drill down screen by screen.

### High-Level vs. Detailed Prompts

- **High-level** (for brainstorming or complex apps): start with a general idea.
  - Example: "An app for marathon runners."
- **Detailed** (for a stronger starting point): describe the core functionality up front.
  - Example: "An app for marathon runners to engage with a community, find partners, get training advice, and find races near them."

### Set the Vibe with Adjectives

Use adjectives to define the app's feel — this influences colors, fonts, and imagery.

- "A vibrant and encouraging fitness tracking app."
- "A minimalist and focused app for meditation."

Vibe language measurably shifts output: adjectives like "spacious," "dense," "warm," or "playful," combined with a named reference point ("like Stripe," "like Linear"), move whitespace, color tone, and corner radius in a consistent direction. Naming a reference product is one of the highest-leverage ways to avoid Stitch's tendency toward generic, similar-looking output across different prompts.

### Structured First-Prompt Formula

For anything beyond a one-screen throwaway, build the opening prompt in four layers instead of one paragraph:

1. **Context** — who, what, why. Not "a finance app" but "a warm, trustworthy finance tracker designed for freelancers."
2. **Components** — precise UI vocabulary: "floating action button," "bottom sheet," "segmented control," "sticky header."
3. **Style** — hex codes rather than color names (`#E8725A`, `#FBF8F4`), plus font family and border-radius values, so batch-generated screens land on the same values instead of the model reinterpreting a color name each time.
4. **Platform** — explicit device and width, e.g. "iOS mobile, 393px width" or "responsive desktop web."

Example combining all four layers:

> "Design a mobile app called Cadence, a calm minimal habit tracker for people who find Streaks and Habitica overwhelming. Generate 3 screens: 1. Home with a streak summary card and a floating action button, 2. Routine detail with a segmented control for daily/weekly view, 3. Settings. Tone: warm minimal, off-white background (#FBF8F4) with a single sage accent (#8FA998), rounded 12px corners, serif headings. Platform: iOS mobile, 393px width."

### Platform Is Locked Per Thread

Stitch locks a project/thread to either mobile or desktop once generation starts. Attempting to switch platforms mid-thread will not be honored — start a new project instead of trying to pivot an existing one.

---

## 2. Refining Your App Screen by Screen

### Refine with Specific, Incremental Changes

Stitch performs best with clear, specific instructions. Focus on one screen or component and make one or two adjustments per prompt. Multi-feature prompts crammed into a single message tend to make Stitch regenerate the entire layout rather than applying a targeted edit, which discards unrelated work you wanted to keep.

- "On the homepage, add a search bar to the header."
- "Change the primary call-to-action button on the login screen to be larger and use the brand's primary blue color."

### Focus on Specific Screens or Features

- "Product detail page for a Japandi-styled tea store. Sells herbal teas, ceramics. Neutral, minimal colors, black buttons. Soft, elegant font."
- "Product detail page for Japanese workwear-inspired men's athletic apparel. Dark, minimal design, dark blue primary color. Minimal clothing pictures, natural fabrics, not gaudy."

### Describe Desired Imagery

Guide the style or content of images by describing them concretely.

- "Music player page for 'Suburban Legends.' Album art is a macro, zoomed-in photo of ocean water. Page background/imagery should reflect this."

Stitch does not generate net-new custom illustrations — it produces text-based UI and placeholder imagery, or works with images you upload. Don't prompt it to "design an illustration of X." Instead upload source imagery and prompt Stitch to place, crop, recolor, or replace it.

### Generation Batching (Multi-Screen Limit)

Multi-screen requests are generated in batches of roughly six screens at a time and are presented as a plan for confirmation before Stitch proceeds. For apps larger than that, request screens in explicit small batches (2-4 at a time) rather than one giant prompt describing the whole app, and let each batch reference the design system from the previous one.

### Iteration Mechanisms

- **Variants**: an initial prompt can produce multiple design directions to choose from. Pick a base direction before refining it further rather than trying to steer a single weak generation into something good.
- **Chat-based screen refinement**: target one screen, one change, per message (see above).
- **Direct manual edits**: small tweaks to text, images, or spacing can be made by hand in the canvas without re-prompting. Reserve prompts for structural or stylistic changes and use manual edits for pixel-level nudges.
- **Multi-select batch theming**: after several screens exist and have drifted in color, font, or spacing, select all of them together (shift-click) and issue one shared theming prompt across the selection instead of correcting each screen individually. This is the single highest-leverage technique for fixing multi-screen visual drift, and it is far cheaper on credits than regenerating each screen separately.

---

## 3. Keeping a Multi-Screen App Consistent (Design Systems)

Stitch does not automatically enforce a component library, design tokens, or brand guidelines across a whole project by default — consistency has to be prompted for deliberately.

### The DESIGN.md Pattern

`DESIGN.md` is a markdown file that captures colors, typography, spacing rules, component patterns, and the *intent* behind those decisions (so the model can extrapolate sensibly for cases the file doesn't cover explicitly). It originated with Stitch and is now used the same way across Claude Code, Cursor, and other AI coding tools — one file replaces a long style-guide prompt, and it is version-controllable like code.

Prompt pattern once the file exists:

> "Generate an employee HR app onboarding UI using the @design.md file for all styling decisions."

Stitch's MCP toolset has native primitives for this pattern instead of re-pasting the file into every prompt:
- `create_design_system_from_design_md` — build a persistent design system object directly from a `DESIGN.md` file
- `create_design_system` / `update_design_system` — define or evolve a design system object manually
- `apply_design_system` — attach an existing design system to a project so every subsequent screen generation inherits it automatically

When available (e.g. driving Stitch through its MCP server from Claude Code), prefer creating and applying a design system object up front over repeating style instructions in every screen prompt — it is both more consistent and more credit-efficient.

---

## 4. Controlling App Theme

### Colors

Request specific colors, or describe a mood and let Stitch interpret it.

- Specific: "Change primary color to forest green."
- Mood-based: "Update theme to a warm, inviting color palette."

For multi-screen consistency, prefer hex codes over color names once you're past the initial exploratory prompt.

### Fonts & Borders

- Font style: "Use a playful sans-serif font." / "Change headings to a serif font."
- Border/button style: "Make all buttons have fully rounded corners." / "Give input fields a 2px solid black border."
- Combined: "Book discovery app: serif font for text, light green brand color for accents."

---

## 5. Modifying Images in Your Design

### Be Specific When Changing Images

Clearly identify the image to modify using descriptive terms from the app's content.

- General: "Change background of all product images on the landing page to light taupe."
- Specific: "On the 'Team' page, image of 'Dr. Carter (Lead Dentist)': update her lab coat to black."

### Coordinate Images with Theme Changes

If you update theme colors, say explicitly whether imagery should follow.

- "Update theme to light orange. Ensure all images and illustrative icons match this new color scheme."

---

## 6. Changing the App's Language

- "Switch all product copy and button text to Spanish."

---

## 7. Accessibility

Stitch does not guarantee accessible output by default, even where a given release claims general accessibility improvements. Insufficient contrast ratios, undersized touch targets, missing ARIA labels, and poor screen-reader structure are common gaps in unreviewed output. State accessibility requirements explicitly in the prompt rather than assuming them:

- "Ensure WCAG AA contrast on all text."
- "Minimum 44px tap targets on all interactive elements."
- "Add ARIA labels to icon-only buttons."

---

## 8. Design-to-Code Handoff

- Figma export (via "Copy to Figma") produces real Auto Layout, named layers, grouped components, and editable text — generally good enough for direct team handoff.
- Code export is HTML + Tailwind CSS only. Prompts that specify semantic component names and a standard spacing scale up front map more cleanly to Tailwind utility classes than prompts built around arbitrary pixel values.
- The Stitch MCP server lets a coding agent (Claude Code, Cursor, Gemini CLI, Windsurf, Cline) call Stitch's generation and editing tools directly mid-session, closing the loop between design and implementation without manual copy-paste. When working inside such an agent, prefer driving Stitch through its MCP tools (`create_project`, `generate_screen_from_text`, `edit_screens`, `generate_variants`, design-system tools) over describing screens purely in prose, since the tool calls carry structured parameters the model won't accidentally drop.

---

## 9. Pro Tips

- **Be clear and concise.** Avoid ambiguity; say exactly what should change.
- **Iterate and experiment.** Treat the first generation as a draft, not a final answer.
- **One major change at a time.** Easier to evaluate the impact and correct course if something goes wrong.
- **Use UI/UX keywords.** "Navigation bar," "call-to-action button," "card layout," "bottom sheet," "segmented control," "floating action button."
- **Reference elements specifically.** "Primary button on sign-up form," "image in hero section," not "the button" or "the picture."
- **Review and refine.** If a change isn't right, rephrase or be more targeted rather than repeating the same prompt.
- **Batch multi-screen work and unify with multi-select theming** rather than generating one giant app in a single prompt or fixing screens one at a time after the fact.
- **Anchor style with hex codes and a named reference product** once past the initial brainstorm, to counter Stitch's tendency toward generic, look-alike output.
- **Pin brand rules with a `DESIGN.md`** (or a design-system object via MCP) instead of restating them in every prompt.
- **State accessibility and platform constraints explicitly** — they are not reliable defaults.

---

## Sourcing Note

Sections 1, 2, 4, 5, 6, 8 (Figma/Tailwind export, official prompt-guide content) reflect Google's own Stitch Prompt Guide and official launch/update posts. The multi-screen credit caps, platform-locking behavior, and no-custom-illustration behavior (§1, §2) come from community reverse-engineering of Stitch's system prompt and should be treated as generally reliable but unverified by Google. The DESIGN.md pattern, batching workflow, structured-prompt formula, and accessibility gaps (§1, §2, §3, §7) are community-reported practitioner findings, not official Google guidance — treat them as strong defaults, not guarantees, and re-verify against current in-app behavior if precision matters.
