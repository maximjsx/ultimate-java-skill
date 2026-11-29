# READMEs

If the repository already has a README, or the author's other repositories do, match that layout and tone. Otherwise pick one of the two shapes below.

Never invent facts: no made-up Discord invites, download counts, "used by 100+ servers", screenshots, badge URLs for services the project does not use, or features that do not exist. If something would be nice to show but you do not know it (a banner, a Modrinth link), leave it out and say so in your reply.

## Small or internal projects

Plain Markdown, one screen if possible:

1. One or two sentences: what it is and who it is for.
2. A code sample or config on the first screen, before any feature list.
3. How to install or depend on it, as a snippet that can be copied.
4. What a user must know: supported versions, required dependencies, known limitations.
5. How to build or contribute, if relevant. "Small pull requests are better than large ones" and "copy the style of the class you're editing" make a fine contributing guide.

## Public plugins and libraries

A project people find on GitHub, Modrinth or Hangar gets a front page. The layout that works for Minecraft plugins and libraries:

```markdown
<div align="center">
  <img width="600" src="assets/banner.png" alt="ProjectName">

  [![Discord](https://img.shields.io/badge/Discord-7289DA?style=flat&logo=discord&logoColor=white)](https://discord.gg/xxxx)
  [![JitPack](https://jitpack.io/v/owner/ProjectName.svg)](https://jitpack.io/#owner/ProjectName)
  [![Wiki](https://img.shields.io/badge/Documentation-Wiki-2dad10)](https://github.com/owner/ProjectName/wiki)

  <h3>Packet-based holograms for Paper</h3>
</div>
```

Then, in this order:

- **Quick links** to the wiki, the download and the Javadocs, if they exist.
- **Features**, grouped. A bold group name and one line of concrete things a user can do. Nouns and verbs, not adjectives:

  ```markdown
  - **Animations**
    Typing, blink, gradient and rainbow text. Spin, float and bounce motions, interpolated on the client.
  ```

- **Compatibility** as a table when it covers several platforms or versions. ✔️ and ❌ are fine as cell values here, and only here.

  | Software | Versions |
  |---|---|
  | Paper | 1.20.6 to 1.21.4 ✔️ |
  | Spigot | ❌ |

- **Installation**: the download link for server owners, and the dependency snippet for developers. Gradle Kotlin first. Put Groovy and Maven in `<details>` so they do not push the rest down:

  ```markdown
  <details>
  <summary>Maven</summary>

  (snippet)

  </details>
  ```

- **Usage**: one short example that actually matches the API, then a link to the wiki for the rest. For plugins, a commands table with the permission in its own column, and a trimmed `config.yml` excerpt.
- **Caveats** as a GitHub alert, only for things that can really hurt a user, one or two at most:

  ```markdown
  > [!WARNING]
  > Back up holograms.yml before updating, the format changed in 2.0.
  ```

- **Contributing** in two or three sentences, the license in one line. A centered footer with links to the release pages (Modrinth, Hangar, SpigotMC) if the project is published there.

Badges: three to six that a reader actually uses (Discord, latest version, docs, downloads, license). No "made with love", "PRs welcome" or a badge per technology.

Use HTML only for what Markdown cannot do: centering, image width, `<details>`, `<sub>` in the footer.

## Tells

These make a README read as generated, whatever the layout:

- An emoji in front of every heading (`## 🚀 Features`, `## ⚙️ Configuration`, `## 🤝 Contributing`).
- A "Why ProjectName?" section, taglines like "Fast. Simple. Powerful.", and words like "seamless", "robust", "powerful", "blazing fast", "effortlessly", "comprehensive".
- A feature list of adjectives: "Highly customizable", "Lightweight and performant", "Easy to use".
- A table of contents for a page that fits on two screens.
- The project description repeated in the intro, the features and a closing "Conclusion" or "Summary".
- Every section a bullet list, every bullet starting with a bold phrase and a colon.
- A roadmap or "Coming soon" list made up to look busy.
- Arrows, middle dots and decorative symbols as separators (`→`, `•`, `◆`). Use commas or a new line.
- An API example that does not match the real method names.
