# ultimate-java

A Claude skill for Java and Minecraft plugins. Makes Claude write code like an experienced developer from before AI, not like Claude.

✔️ Clean code structure and naming<br>
✔️ A solid base for new projects (Gradle Kotlin, Lombok, Paper, MiniMessage)<br>
✔️ Keeps the style of your existing project<br>
✔️ Clean commits and history<br>
✔️ Plugins that keep I/O off the main thread and don't lose player data

❌ AI unicode like `◆`, `—` or `·` everywhere<br>
❌ AI wording and phrasing<br>
❌ Comment and Javadoc spam<br>
❌ `Manager` classes and interfaces nobody needs

## Install

Claude Code:

```
/plugin marketplace add maximjsx/ultimate-java-skill
/plugin install ultimate-java@ultimate-java-skill
```

Or copy `skills/ultimate-java` into `~/.claude/skills/` (all projects) or `.claude/skills/` (one project).

claude.ai: zip `skills/ultimate-java` and upload it under Settings > Capabilities > Skills.

Other tools: load the folder if they support [Agent Skills](https://agentskills.io), otherwise paste `SKILL.md` into `AGENTS.md` or `.cursor/rules`.

READMEs with banners, buttons and diagrams come from the companion skill [ultimate-readme](https://github.com/maximjsx/ultimate-readme-skill); this one keeps only the basic rules for them.

## Example

<details>
<summary>Without the skill</summary>

```java
/**
 * Manager class for handling player cooldowns.
 */
public class CooldownManager {

    // Map to store cooldowns
    private Map<UUID, Long> cooldownMap = new HashMap<>();

    /**
     * Checks if the player is on cooldown.
     * @param player The player to check
     * @return true if the player is on cooldown, false otherwise
     */
    public boolean isOnCooldown(Player player) {
        // Check if player is null
        if (player == null) {
            return false;
        }
        if (cooldownMap.containsKey(player.getUniqueId())) {
            long cooldownEnd = cooldownMap.get(player.getUniqueId());
            if (System.currentTimeMillis() < cooldownEnd) {
                return true;
            } else {
                return false;
            }
        } else {
            return false;
        }
    }
}
```

</details>

<details>
<summary>With the skill</summary>

```java
public final class Cooldowns {

    private final Map<UUID, Instant> expiries = new HashMap<>();
    private final Clock clock;

    public Cooldowns(Clock clock) {
        this.clock = clock;
    }

    public void start(UUID player, Duration length) {
        this.expiries.put(player, this.clock.instant().plus(length));
    }

    public boolean isActive(UUID player) {
        final var expiry = this.expiries.get(player);
        return expiry != null && this.clock.instant().isBefore(expiry);
    }
}
```

</details>

## Where the rules come from

LuckPerms, Velocity, Adventure, Caffeine, JavaPoet, Retrofit, JUnit and others at commits from before November 2022, a few well-known articles on comments and commits, and A/B tests of the same plugins built with and without the skill.

<details>
<summary>Files</summary>

[`SKILL.md`](skills/ultimate-java/SKILL.md) is loaded for every Java task, the rest only when needed:

- [`architecture.md`](skills/ultimate-java/references/architecture.md): structure for bigger projects
- [`comments.md`](skills/ultimate-java/references/comments.md): when a comment or Javadoc is worth writing
- [`modern-java.md`](skills/ultimate-java/references/modern-java.md): records, sealed types, `Optional`
- [`testing.md`](skills/ultimate-java/references/testing.md): test names, assertions, fakes over mocks
- [`lombok.md`](skills/ultimate-java/references/lombok.md): which Lombok annotations to use
- [`commits.md`](skills/ultimate-java/references/commits.md): commit messages, versioning, log messages
- [`ai-tells.md`](skills/ultimate-java/references/ai-tells.md): things that make code look AI-written
- [`minecraft.md`](skills/ultimate-java/references/minecraft.md): threading, wiring, config, commands, text
- [`minigames.md`](skills/ultimate-java/references/minigames.md): rounds, arenas and cleaning up after them

</details>

## Contributing

Found an AI habit the skill misses, or a rule that makes things worse? Open an issue with a before and after.

## License

MIT
