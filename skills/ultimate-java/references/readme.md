# READMEs

The front page of the project: made with taste for this exact project, clean, a little surprising, and only true things. Not a template with the name swapped in, not every GitHub feature at once. Snippets, URLs and parameters: [readme-toolbox.md](readme-toolbox.md).

## 1. Collect

Read the code, build file, `plugin.yml`, config, commands, `git log`, `git tag`, changelog and existing README. If the author's other repositories share a look (banner style, badge colors, footer), join it.

Note what the project does in one sentence, who reads it (server owners, developers, both), what can be shown (an effect, an API, a structure), and every real number and service: releases, versions, bStats, Modrinth/Hangar/SpigotMC, CI, Javadocs, and every link the user gave. Each turns into a badge, widget or embed (table in the toolbox).

The code wins over the old README: when they disagree, write what the code does and list the corrections in your reply. When the published release is newer than the code in the repository, or `build.gradle` is ahead of the last tag, describe the code and mark the difference. Git tags are releases. Two links for the same thing: take the newer one and ask the user. Media from the author's own pages (SpigotMC, Modrinth, their image repository) count as found.

Never invent: no link, id, number, benchmark, screenshot, video, user or feature you did not find. What only the user has (a GIF, a Discord link) is left out and asked for in your reply.

## 2. Size

| The project has | The README gets |
|---|---|
| One job, internal or tiny | Plain Markdown, one screen, no banner or badges. A tiny but public plugin may add a small header image and two or three badges. |
| A public plugin or library | A hero, a row of badges, features, install, usage, commands/config, footer. |
| A flagship: many features, users, releases | Also a short table of contents, a compatibility table, a signature element, milestones or stats, contributors. |

A section needs real content; one with nothing to say is left out, contributing included. When a wiki or docs exist, the README is a hub: what it is, how to get it, one example, links.

Profile README (`user/user`): personality welcome, a name banner or signature, typing titles, pinned repo cards, a gimmick; short text. Organization or server network: logo banner, two short paragraphs, the server address alone in a code block, how to join, a `<sup>` "not affiliated with Mojang or Microsoft".

## 3. Direction

Decide five things from the project, not from habit, and never reuse the last README's combination unless it is the same brand:

1. **Palette** from the project: its logo, the material or mood it is about (lava, ice, grass, a storm). Banner, headings, badges and diagrams share it.
2. **Type**: one display font. Pixel for Minecraft-native, `bungee`/`rubik` blocky, `poppins`/`lilita` friendly, `righteous` playful, `mono` tooling.
3. **Hero**, one: a readme-art banner, an animated fancy-readme-stats repo card, a quiet logo header (small logo, `# Name`, one bold sentence), the user's screenshot or video, or the product itself when it is visual. Mix tools freely (a repo card on top, readme-art headings below). Vary it between projects. Screenshots right under the header are the first section, not a second hero.
4. **Rhythm**: image headings for a showy plugin with few sections, plain `##` for a library or a long page (image headings have no anchor). Mix shapes: tables, a diagram, `<details>`, not only bullet lists.
5. **One signature element** (a flagship may have two): a Mermaid diagram of how the parts talk or of game states, a `timeline` of real releases or of an in-game sequence, a chart of measured numbers, a before/after screenshot table, an animated banner, a contributors wall. At most two Mermaid blocks; other dates and numbers go in tables.

A 3D model (```` ```stl ````) is rare: only a logo on a profile or organization page, or a block structure that is literally what the project makes. Never for effects, entities or decoration.

## 4. Order

First screen: hero, one sentence that says what it is, badges, then the download or the first code sample. Then roughly: quick links (long pages), features (see below), visual projects show instead of tell, compatibility table, installation (download for owners, dependency for developers, Gradle Kotlin first, Groovy and Maven in `<details>`), usage (one real example, commands with a permission column, a trimmed config), the signature element where it explains most, milestones and real users, contributing in two sentences, a centered footer with release pages and license.

## 5. Details

- Say what it is once. A banner has the name plus a tag or a subtitle, rarely both, never repeating the sentence under it.
- Badges: as many as are real and useful, one style, palette colors, icons (`logo=`). Two grouped rows for a flagship.
- Alerts only for what can hurt a user or what most visitors ask first.
- Name real things: compatible plugins, servers using it, versions.
- Copy-paste blocks stand alone (server address, install line).
- `<details>` for what few readers need; headings in sentence case.
- A table of contents once the page is long (a flagship, roughly four screens or more): one centered line of links, or a short nested list.
- Symbols allowed in READMEs: ✔️ and ❌ in compatibility tables, and the personality touches below.
- Personality, rarely: roughly one README in three gets one touch, most get none, and a revision never adds one just because it is allowed. Pick at most one per README: a ✔ line of facts under the title (`Packet-based ✔ Folia ✔ Versions 1.19.4 - 26.3 ✔`), a single "Leave a ⭐ if you like this library :octocat:" line near the top or the footer, a wink in a caption. They are what makes a page feel like a person made it, so they come from the project's tone, never as a fixed slot.

A project whose output is visual (an image service, a theme, a particle library) shows a gallery of that output instead of describing it, with the parameters in `<details>`. When the product is a 3D model, one real ```stl block is the point, not decoration.

A logo or banner the author already made beats a generated one: keep it as the hero and take the palette from it.

## Features without the AI look

The default AI feature list, six bullets of **Bold label**: a long sentence with every detail, is the most recognizable pattern there is. Pick a shape that fits the content instead:

- **Short bullets** of a few words each, no bold, no colon: `Resize players, mobs or everything in a radius`. Details go in the commands or config section, where readers look for them.
- **A table** when items share attributes (slot, what the viewer sees; event, what happens).
- **A paragraph** of two or three sentences for a plugin that does one thing.
- **Grouped bold names** only for a big library with many feature groups, each followed by a line of nouns, not a sentence.
- **Pictures**: a screenshot grid says more than a list for anything visual.

Never every bullet the same length and shape, never more than one bold-label list per page.

## 6. Tells

- Emoji before every heading; "Why ProjectName?"; "Fast. Simple. Powerful."; seamless, robust, powerful, blazing fast, effortlessly, comprehensive.
- Adjective features ("Highly customizable", "Easy to use"); bullets that grow into paragraphs; every bullet a bold label, a colon and a full sentence.
- The description repeated in intro, features and a closing summary.
- Contrast framing ("Not a wrapper, but a platform", "Vanilla X is just Y. This...").
- Kitchen sink: every widget on a small plugin; badge walls in mixed styles; badges per technology.
- A table of contents on a page that fits on two screens; `---` between every section.
- Placeholders: "Coming soon", an invented roadmap, an empty "Screenshots".
- `→`, `•`, `·`, `◆` as separators: use `|`, commas or new lines.
- Bait and nagging: "Your project here 🫵", star requests in several places.
- The same look as the last README.

## Before you finish

Every URL exists, every number is live or checked, every code sample uses real names, the first screen tells a stranger what this is and how to get it, and your reply lists what you left out because only the user has it.
