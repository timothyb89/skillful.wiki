Skills are measures of progress into some defined area - think of them like custom experience bars that can measure any number of different in-game events.

Configuration
-------------
Skills are defined in the `skillful/skills.yml` configuration file. This file must be present (and identical) on both the server and any connected clients.

### A Skill Definition
The `skills` block contains a list of skill definitions. Skill definitions have a few properties:
 * a name (`name`): a name for the skill to be shown to players in-game.
 * a description (`description`): a description of the skill shown in-game to players.
 * a scaling strategy (`scaling`): the method by which the experience needed to level up a skill increases (or doesn't increase) as the skill level increases.
 * a list of seeds (`seeds`): the in-game events that cause the skill's experience to increase, and by how much.
 * a list of requirements (`requirements`): a list of `!tag`-specified conditions that need to be met for any of the seeds to be triggered

#### A Basic Example
The following is a basic skill block:

```yaml
name: Digging
description: "How good you are at digging"
scaling:
    !fixed
    value: 10
seeds:
    - event: block break minecraft:dirt
      value: 1
    - event: block break minecraft:grass
      value: 2
```

This skill is a simple "digging" skill that will increase when the player breaks a dirt or grass block. It has fixed scaling, meaning that the number of experience points needed to level up is set to a single value (in this case, 10), and one experience point is given every time the player breaks a dirt block, and two are given for breaking a grass block.

#### Scaling Types
Level scaling be complicated, so Skillful allows this to be fully customized. By default, there are 3 methods of level scaling defined (though more can be added by third-party mod developers!)
 * Fixed: XP-per-level is fixed at a defined value
 * Linear: XP-per-level scales linearly, following a `y = m* (level) + b` equation
 * Exponential: XP-per-level scales exponentially, following a `y = b + (value)^(level)` equation

These are defined in more detail below.

##### Fixed Scaling


##### Linear Scaling


##### Exponential Scaling

Skill Packs
-----------
Skill packs allow third-party mod developers to provide a set of (potentially many) pre-configured skills. They can be added as the root element `packs` in the `skills.yml` file, alongside the `skills` element. The `packs` element simply contains a list of skill packs that are specified with a `!tag`. Adding a pack is equivalent to manually specifying each skill as is described above.

For example, if you wanted to add two skill packs into the game, you could do the following:
```yaml
packs:
    - !some_skill_pack
      dummy: true

    - !another_skill_pack
      a_custom_option: true
```

This will add two skills packs, `some_skill_pack` and `another_skill_pack`, into the game. Skill packs can optionally accept configuration options (though they are required to have defaults!) which can enable or disable certain skills, change leveling multipliers, or modify any parameters of the skills they define for you. These options are left entirely to the discretion of the mod developer!

Note that, as shown in the `some_skill_pack`, a limitation of the config file parser means that all `!tag` blocks must have *at least one* property set. If you don't need to provide any configuration to a skill pack, you can specify `dummy: true` as a work-around.

### Special Packs
A few special packs exist that can be used to interact with many packs in bulk. 

#### Add All Skills Packs
You can use the special `!all` skill pack to automatically add all registered skill packs to the game. That makes the following a valid `skills.yml`:

```yaml
packs:
    - !all
      dummy: true
```

Keep in mind that you will not be able to specify any configuration options when you use this meta-pack. 

Advanced Topics
---------------

### Custom Skill Types
If desired, third-party mod developers may create their own modified skill definition classes. Note that this would mean fundamentally altering how skills work and is not something that would normally need to be done!

That said, if you would like to use a custom skill class, you can specify it with a double-exclamation tag along with the full skill class at the beginning of a skill block, for example `!!org.somedev.somemod.CustomSkillDefinition``.

Note that it is up to the mod developer to full test and implement their own [SkillDefinition](http://skillful.asrex.net/javadoc/latest/net/asrex/skillful/skill/SkillDefinition.html) and [Skill](http://skillful.asrex.net/javadoc/latest/net/asrex/skillful/skill/Skill.html) classes.