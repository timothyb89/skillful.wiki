Seeds are special strings of text used to specify in-game events with a large amount of granularity. They are used for skill seeds (to provide progress in a skill) and for perk triggers and interrupts.

### Vanilla Seeds
The following seeds are provided directly by Skillful and don't need any extra mods to use. Parameters surrounded with `<brackets>` mean that the value will be determined at runtime. For example, `<mob_class>` will be the Java class name of the relevant mob.

 * `block break <block_name>`: Seeded when a block has been broken (with a tool or otherwise).
   * Example: `block break minecraft:dirt`
   * Note: uses the full item name with its namespace.
 * `block place <block_name>`: Seeded when a block has been placed.
   * Example: `block place minecraft:dirt
 * `combat attack !class:<mob_class>`: Seeded when the player attacks a mob.
   * Example: `combat attack !class:net.minecraft.entity.monster.EntityZombie`
   * Note: uses a `!class:` tag, see below.
 * `combat killed !class:<mob_class>`: Seeded when the player kills a mob.
 * `craft <item_name>`: Seeded when the player crafts an item.
   * Example: `craft minecraft:diamond_hoe`
 * `jump`: Seeded when the player jumps.
 * `death`: Seeded when the player dies.

### Third-Party Seeds

None yet! Have something to add? [File an Issue](https://github.com/timothyb89/skillful/issues/new?labels=wiki%20content) to let us know!

Matching Seeds
--------------
Seeds are matched left-to-right for all the tokens (space-separated words) that you configure. For example, if you put `block break minecraft:dirt` as a seed for a skill, only dirt-breaking events can progress the skill. However, if you specify only `block break`, *all* block-breaking events will progress the skill. 

Special Seeds Matchers
----------------------
In addition to basic text matching, there are special tagged "seed matchers" which allow other types of values to be used as tokens. For example, certain mob events (such as `combat attack ...`) will emit a "tagged parameter" in the seed, `!class:`, along with the class name of the mob, such as `net.minecraft.entity.monster.EntityZombie`.

The following special matchers currently exist:
 * `!class:` - matches the class or any of its parent classes. For example, the event `!class:net.minecraft.entity.monster.EntityZombie` will match `net.minecraft.entity.monster.EntityZombie`, `net.minecraft.entity.monster.EntityMob`, `net.minecraft.entity.EntityCreature`, and so on.