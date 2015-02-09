Server-wide configuration is done via a series of YAML files. A decent overview of the syntax can be found [at Wikipedia](http://en.wikipedia.org/wiki/YAML#Examples), but a few short examples covering the basics can be found below.

If you've worked with Bukkit configuration files before, the syntax should be familiar to you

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

An an example, the following is a valid `skills.yml` containing a single defined skill. We'll go over the syntax here, but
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

