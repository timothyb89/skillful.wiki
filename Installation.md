Installing
----------
Install the following jar files into the mods directory on both the client and the server:

1. The latest Skillful release for your Forge version from the [Releases page](https://github.com/timothyb89/skillful/releases).
 * You want `skillful-x.y.jar`, **not** any .jar or .zip files ending with `-src`, `-deobf`, or `-javadoc`
2. SnakeYAML: download from [Maven Central](http://central.maven.org/maven2/org/yaml/snakeyaml/1.14/snakeyaml-1.14.jar)

Configuring
-----------
Configuration of Skillful can quickly become complicated, but there are many options designed to simplify things as much as possible. The easiest way to get started is to download the [[Example Configuration]] pack, which comes with a number of skills and perks that add on directly to vanilla Minecraft. You can use it directly to provide a "curated" experience, or use it as a starting point for your own completely custom skill and perk progression.

To get started, create a `skillful` directory in your config directory. A few config files live inside it:
 * `skills.yml`: [[Skills Configuration]]
 * `perks.yml`: [[Perks Configuration]]
 * `ui.yml`: [[UI Configuration]]
 * `textures.yml`: [[Texture Configuration]]

If you download the [[Example Configuration]], extract it into the `skillful` directory instead of creating these files yourself.
