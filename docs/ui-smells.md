# UI smells

Adapted from ["LLM UI Smells & How to Avoid Them"](https://gist.github.com/birep/bb865b2799d3f86d55fde62d7911afbb) by birep.

cyberdesign is a cyberpunk terminal design system. Neon glow, CRT scanlines, clip-path panels, HUD chrome, and JetBrains Mono are the product. Keep a flourish when it carries state, shows hierarchy, or points to the next action. Remove it when it only shows that the effect was available.

Summary rule: if a design choice exists only to announce that the author knew how to make it, delete it.

Apply this to CSS and tokens in `packages/cyberdesign`, React and Storybook in `packages/react-cyberdesign`, pages under `site/` and `examples/`, and user-facing strings in READMEs and CLI output. The demo harness (`packages/cyberdesign/test/index.html`) may name classes and tokens. The public site and example consoles should still read as a product.

## What stays

Glow, scanlines, augmented corners, panel sweeps, and tracked mono labels are expected. Use them to separate a live channel from a settled one, to rank the primary workspace above side chrome, or to sit inside an existing theme (`theme-orange`, `theme-cyan`, `theme-green`, `theme-red`, `theme-steel`). `PanelHeader`, `HudFrame`, `HudBar`, `GlowCard`, `Terminal`, `Badge`, and `StatusDot` are tools. Reach for one because the screen needs that job.

Palette rule: use the system tokens deliberately. The neon set is the design language. Prefer `--cd-*` (especially `--cd-accent` under the active theme) and flat token fills. The glow utilities in `utilities.css` already exist for light that means something.

## Checklist

1. **Eyebrows that repeat the heading.** A tiny tracked label such as `01 // EXPLORE` above the word Explore adds no hierarchy. A mono label earns the tracking when it names a channel, a count, or a serial (`INTEL FEED`, `12 items`, a real host). Drop a label that restates the title under it. JetBrains Mono is the UI font (`--cd-font-mono`). Extra tracking and `//` marks belong on metadata a reader uses.

2. **Copy that leaks the build.** Strings should say what the person can do. The harness can show `--cd-accent` and `cd-btn--primary`. A landing page, story, or example should leave out stack narration, prompt residue, and architecture asides ("thin React bindings", "real services, no mocks", "processed locally") unless that fact is why the reader opened the page. READMEs should say how to install and which theme class to set. Control labels should be words a user would say, not CSS variables or database fields.

3. **Badges and motion on a state that never changes.** `Badge`, `StatusDot`, `StatusPill`, and `cd-animate-pulse-glow` mark an exception or work in flight: a feed that is updating, a job that is running, a severity off the default. A story whose job is to document that component may use a status word as the sample. A landing page, a card about something else, or a frozen log needs a real changing state before it wears `LIVE`, `ONLINE`, `SYNCED`, `ACTIVE`, `VERIFIED`, or `SYSTEM READY`. Animate for in-flight work. A settled success can be a still label.

4. **Color that steps outside the tokens.** Pick one accent theme per surface. Category colors (`--cd-neon-green`, `--cd-magenta`, badge `color` props) should mean something stable across the screen. Hardcoded hex in component or example chrome drifts off the five themes. Skip the generic indigo and violet wash (`#6366f1`, `#8b5cf6`), 135-degree aurora gradients, and blur orbs. Those fight this system. So does "correcting" it into oatmeal paper, editorial serif, or terracotta and sage.

5. **Cards inside cards, and grids of identical cards.** `GlowCard` and `cd-aug-panel` frame a primary workspace or a single destination. Nesting a card in a card, notching a tab onto every block, or laying every section out as the same `auto-fit` card grid flattens hierarchy. Structure with spacing, `Separator`, and the type scale (`--cd-text-xs` and up). Give the main pane the room. Keep side chrome quieter.

6. **Emoji in controls.** Headings, nav, and buttons stay in type and in the kit's glyphs (alert marks, the `SectionHeader` caret). Use one icon treatment, and only where it distinguishes an action or a status. A lightning bolt as a button's whole label is decoration.

7. **Slogan copy.** Buttons and headings should name the action: Connect, Deploy, Browse components. Skip Elevate, Supercharge, Unleash, Seamless, Empower, stacked taglines, and contrast slogans ("not just X, it's Y", "a control room instead of a spreadsheet"). Hint text should add a constraint the label does not already state. A disabled control keeps a literal label. Put the reason in helper text.

8. **A second aesthetic on top of this one.** New work matches the domain this repo already has: dark field, one theme accent, high contrast, HUD type. New CSS uses the `cd-` prefix and `--cd-*` tokens only. React in `react-cyberdesign` maps semantic props (`variant`, `size`, `color`) onto those classes and stops there.

## Quick pass

Before finishing UI or copy, check the new strings and styles:

- Does each glow, pulse, badge, or mono label change what the reader knows, or where they go next?
- Would deleting it leave the task and the hierarchy intact? If yes, delete it.
- Are colors token references under a theme class or `ThemeProvider`?
- Is the primary workspace obvious, with secondary panels quieter?
- Would a first-time user understand every label without knowing this repo?
