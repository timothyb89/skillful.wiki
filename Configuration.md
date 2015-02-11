Server-wide configuration is done via a series of YAML files. A decent overview of the syntax can be found [at Wikipedia](http://en.wikipedia.org/wiki/YAML#Examples), but a few short examples covering the basics can be found below.

If you've worked with Bukkit configuration files before, the syntax should be familiar to you as it uses the same format.

Configuration Files
-------------------
More details about configuration for a specific file can be found on its dedicated page.

 * [[Skills Configuration]]
 * [[Perk Configuration]]
 * [[UI Configuration]]
 * [[Texture Configuration]]

All configuration files should be placed in the `config/skillful/` directory. It should be created for you when you first run the server or client, though it will be empty.

Example Walkthrough
-------------------
The majority of Skillful's configuration files are simply lists of objects, with a few special elements thrown in (sparingly!).

An an example, the following is a valid `skills.yml` containing a single defined skill. We'll go over the syntax here, but you may wish to read the [[Skills Configuration]] article to learn precisely what this will do.
```yaml
skills:
    - name: Block Breaking
      description: A basic demonstration skill
      scaling:
          !fixed
          value: 10
      seeds:
          - block break
```

### Blocks

The first line, `skills:`, defines a new block. Blocks have a name and can either contain lists:
```yaml
block:
    - a
    - few
    - string
    - values
````

... or they can contain properties:
```yaml
block:
    string_variable: hello world
    int_variable: 1234
    boolean_variable: true
```

Both list and property values can contain *other* blocks, so this is also valid:
```yaml
block:
    - a_block:
          - several
          - values
          - in
          - a
          - list
    - another_block:
         a_variable: hello world
         another_variable: 1234
```

Looking back at the example, we can see that the `skills:` block contains a list of blocks (in this case, skill objects), of which one is shown. It has a few standard properties, such as the `name` and `description`, which just define some strings of text, and `seeds` which is just a list of strings.

### Tags
The `scaling` field is a little special in that it requires a *type tag*. Skillful's configuration files make use of these to provide functionality that can be deeply configured by the users, and extended by other mod developers.

From a code perspective, tags directly specify the class of the object that block of YAML will create. You can have it create objects of essentially any type with the double-exclamation tag and a full class name:
```yaml
!!org.someorg.someproject.SomeClass
a_property: asdf
another_property: qwerty
```

Writing in the full class name can look pretty ugly, so we also have short tags defined for all of the classes you'll need to specify. These use single-exclamation tags, and the `!fixed` tag above is exactly this:
```yaml
!fixed
value: 10
```

Behind the scenes, this causes a new class [`net.asrex.skillful.skill.scaling.FixedScaling`](https://github.com/timothyb89/skillful/blob/master/src/main/java/net/asrex/skillful/skill/scaling/FixedScaling.java) to be created, and then the property `value` is set to 10. Other valid options would have included `!linear`, `!exponential`, or any other subclasses of [`ScalingStrategy`](https://github.com/timothyb89/skillful/blob/master/src/main/java/net/asrex/skillful/skill/scaling/ScalingStrategy.java) defined by other mod developers.

Notes
-----
YAML can be a little finicky, and the parser has a tendency of spitting out very poor error messages. Here's a few tips for avoiding common problems:

 * **Always indent with spaces, never with tabs.** The YAML specification is pretty strict about this. If you accidentally include a tab (`\t`) character where an indentation is expected, you *will* get an error.