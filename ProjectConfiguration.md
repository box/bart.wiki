# Project Configurations

The abstract `\Bart\Configuration\ProjectConfiguration` class extends the [[Configuration]] class. It parses the content of configuration files the same way (i.e. INI formatted files exposed by methods in PHP classes), but differs significantly in that it expects the configuration root to be the `etc` directory of the project running the code itself.