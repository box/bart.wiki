# Project Configurations

The abstract `\Bart\Configuration\ProjectConfiguration` class extends the [[Configuration]] class. It parses the content of configuration files the same way (i.e. INI formatted files exposed by methods in PHP classes), but differs significantly in that it expects the configuration root to be the `etc` directory of the project running the code itself.

# Why?

The `Configuration` class concept has worked great, and will continue to, but there were some cases where configuration needed to differ from project to project running on the same server. In that case, the *deprecated* `Config_Parser` class would have been pulled out to cryptically differentiate between use cases. It was great that this was possible, but ultimately it lead to a great deal of confusion when actually trying to *read* the configuration INI itself. Not to mention, it could only be parsed by `Config_Parser`, and no other libraries.

The second limitation was adoption. Needing to manage configuration with a separate system created confusion and roadblocks. It makes bootstrapping just a little slower because all the config files need to be generated after the code is cloned.

## When is `Configuration` Still the Right Class?

`Configuration` is still the right class if you need to configure:

* Credentials and similar secret data
* System wide settings that don't need to be repeated in every project

# Setting up Your Project

In order to get started with project configurations,

1. The Git repository needs an `etc/` directory at its root. See [Bart's etc](https://github.com/box/bart/tree/master/etc) for example.
1. Put your appropriately named files in the `etc/` directory.
1. That's it! Everything else is the same as [[Configuration]] with the convenient exception that there is no need to configure a parent directory.

# Using a Project Configuration class

Instantiating a `ProjectConfiguration` class requires a `\Bart\Git\Commit` instance from which to load the file. Typically, this should just default to the `HEAD`.

## Be aware

Currently there is a limitation in which loading the same `ProjectConfiguration` class for different commits renders only the configuration from the commit used first. This is due to the way that the internal structure caches the parsed configurations. Pull requests welcome =)

