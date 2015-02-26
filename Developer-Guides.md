Skillful has been designed from the ground up to allow mod developers to extend Skillful's functionality in any number of ways.

This page describes basic setup for the development environment. For information on integrating with Skillful in particular ways, see the other specialized topics on the sidebar.

Gradle Usage
------------
Skillful uses the new [ForgeGradle](https://github.com/MinecraftForge/ForgeGradle) build system, and you can take advantage of this to simplify usage of Skillful's API in your own mod.

1. Checkout and install Skillful into your local repository:

        git clone https://github.com/timothyb89/skillful.git
        cd skillful
        ./gradlew install

2. Add `mavenLocal()` to your root `repositories {}` block. If you don't have one already, it will look like this:

        repositories {
            mavenLocal()
        }

    Note that this is *not* the `repositories` block found inside the `buildscript` element. It is another, separate root block.
3. In the root `dependencies` block, add: `compile 'net.asrex:skillful:0.1:deobf'`
    If you don't already have a root dependencies block, it will look like this:

        dependencies {
            compile 'net.asrex:skillful:0.1:deobf'
        }

    As above, this is not the `dependencies` block located within the `buildscript` element.

    Note that, in this case, the version of Skillful to include is `0.1`. Replace this with the version you installed above.

Performing a `./gradlew clean build` on your mod should then ensure Skillful is correctly on your build path.

Keep in mind that directly instantiating any Skillful classes (rather than simply providing effect and requirement classes for users to reference from configuration files) will introduce a hard dependency on Skillful and will result in game crashes if Skillful isn't installed along with your mod. Consider splitting your Skillful integration into a separate mod if at all possible. For a working example, see the mods found under the [`contrib/` directory](https://github.com/timothyb89/skillful/tree/master/contrib) which all use this strategy.

### Updating

To update to the latest Skillful code, download the latest version from Git and reinstall it:

    git pull
    ./gradlew clean install

Future builds of your own mod should immediately start using the latest version, though you may need to reload the project in your IDE for it to register any new classes or symbols.

General Usage
-------------
To build against Skillful directly, you can simply download the latest `deobf` jar from the [Releases page](https://github.com/timothyb89/skillful/releases). Add the jar into your build path, and you should be in the clear.

If using gradle, you can put the `deobf` jar directly into your `libs` folder, though you probably want to use the Gradle-specific configuration above.