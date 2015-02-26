Custom event seeds are one of the easiest mod integrations to add. If your mod handles some event for a player, you can make a single function call to dispatch a seed event which can increment skill progress and enable or disable perks. For more information on seeds, see the [[List of Seeds]] for a list of examples and an explanation of relevant terms.

Seeding Skills
--------------
Seed events are dispatched via the [`SkillSeeder`](http://skillful.asrex.net/javadoc/latest/net/asrex/skillful/skill/SkillSeeder.html). To use it, get a reference to the current player and run:

```java
EntityPlayer player = ...;

SkillSeeder.seed(player, "my-mod some-event some-parameter");
```

To keep things consistent, the first token in the seed string should be the name of your mod. You can then create an event hierarchy as desired.

Matcher Tags
------------
Seeds may embed matcher tags in parameters, which specify another class to handle comparaison for a particular token in the seed string. These tags are specified inline with parameters, making something like `my-mod some-event !some_tag:some-parameter` a valid seed string.

For example, if a seed token uses a `!class` tag, it will match the given class or any valid superclass. This is used in the [`CombatSeed`](https://github.com/timothyb89/skillful/blob/master/src/main/java/net/asrex/skillful/seed/CombatSeed.java#L66) to provide a parameter for the type of mob killed. For example, when a player kills a zombie, it will emit:

    combat killed !class:net.minecraft.entity.monster.EntityZombie

In the skill configuration, players can then match against `combat killed net.minecraft.entity.monster.EntityMob` to match all hostile mobs for a skill. Additionally, this allows you to implicitly support mobs added from other mods that add specialized types of vanilla mobs, provided they extend the relevant vanilla classes.

Custom Matcher Tags
-------------------
You may create your own custom matcher tags if desired. To do so, implement the [`SkillSeedMatcher`](https://github.com/timothyb89/skillful/blob/master/src/main/java/net/asrex/skillful/skill/matcher/SkillSeedMatcher.java) interface. See the [`SkillSeedClassMatcher`](https://github.com/timothyb89/skillful/blob/master/src/main/java/net/asrex/skillful/skill/matcher/SkillSeedClassMatcher.java) for a working example.

Once implemented, register it for use during the `FMLInitializationEvent` with the [`SkillSeedMatcherRegistry`](http://skillful.asrex.net/javadoc/latest/net/asrex/skillful/skill/matcher/SkillSeedMatcherRegistry.html). For example:

    SkillSeedMatcherRegistry.registerMatcher("my_matcher", new MyMatcher());

You may then emit seed events that use `!my_matcher:param_text` tokens, and your matcher class will be invoked against each matching seed token.

Notes
-----
 * Try to avoid time-based or tick events that would occur at regular (short) intervals. Instead, make a [[custom Requirement|Custom Requirements]] for players to use in tandem with the already-implemented timer seed.
 * All seed events **must take place on the server**! An exception will be thrown if you try to use a client-side `EntityPlayer` instance.