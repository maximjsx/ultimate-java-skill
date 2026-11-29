# Commits and versions

## Commit messages

Run `git log --oneline -30` first and match the history. Many respected projects use plain capitalized sentences (`Make flat-file writes atomic (#2860)`); that is fine where it is the convention.

Without a convention, Conventional Commits:

```
feat(kits): add cooldown per kit
fix(scoreboard): remove battle bus line if everyone left
refactor(stats): load profiles off the main thread
build: relocate adventure in shadowJar
```

- Types: `feat`, `fix`, `refactor`, `perf`, `docs`, `test`, `build`, `ci`, `chore`, `revert`.
- Scope: the feature in lowercase, reused from the history. Leave it out when there is no clear home.
- Summary: lowercase imperative, no trailing period, concrete domain nouns, short (around 50 characters, hard limit 72).
- One change per commit, each one builds, tests go in with the code they cover. When building a project from scratch, commit the foundation and each feature as separate steps, not everything at the end.
- Breaking changes: `feat(api)!: rename Hologram#show to spawn`, with a `BREAKING CHANGE:` footer when users need migration steps.
- Issues in a footer (`Closes #67`) or `(#67)` at the end in plain style.
- A body only when the subject cannot carry the reason: what was wrong, which commit caused it, what users must do, measured impact. Wrapped at 72. Bullets only for a real list of unrelated small changes, never a file-by-file retelling.
- Never: "This commit adds", emojis or gitmoji, `wip`/`fix stuff`/`oops` left in the final history.

## Versions

- One source of truth: the build file, a `version.txt`, or the CI tag. `plugin.yml` and similar files get it through `processResources` expansion, never a second hardcoded copy.
- SemVer for anything others depend on. Start at `0.1.0`. Deprecate in a minor, remove in the next major.
- Released versions and tags never change. One tag style, kept.
- Release from CI on a tag, validate the tag, gate on tests.
- A `CHANGELOG.md` only if the project has one or users need it, in keepachangelog format.

## Messages in code

Log and exception messages say what failed and with which value, and name the config key to fix: `"kits.vip.cooldown must be a duration like 1h30m, was 'abc'"`. Sentence case, no exclamation marks, no "Successfully", no plugin prefix (the logger adds it).

License headers, if the project uses them, are applied by the build, not typed by hand.
