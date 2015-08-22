# Overview

Dealing with configuration is always a challenge. I've gone through several iterations of what I feel works well. This is the latest.

## Concept

The basic concept behind this basic framework is that configuration groups must be well defined. So, a configuration group has an INI file with a well defined schema and a PHP class that models the INI file.

## Full Example

See [GerritConfig.php](https://github.com/box/bart/blob/master/src/Bart/Configuration/GerritConfig.php)

## See Also, `ProjectConfiguration`

The [[ProjectConfiguration]] class is a special implementation of `Configuration` based on the assumption that all configuration files are checked into the same project repository as the code using them.

# How It Works

## Initialization

`\Bart\Configuration\Configuration` expects all configuration files to be located in the same location. The idea behind this decision is to prevent the scatter of configuration files all over the system for a single application. This fits in cleanly with the RedHat standard of, for example, placing all configuration in `/etc/app-that-uses-bart/*.conf`.

You must initialize `Configuration` with the parent directory that holds the configuration files.

```php
<?php
\Bart\Configuration\Configuration::configure('/etc/my-app');
```

## Configuration Base Class

To use the framework, extend `\Bart\Configuration\Configuration`. The name of your class will be used to determine the file name on disk in which to find the INI configurations for your class, i.e. the configuration file for the `GerritConfig` class would be named `gerrit.conf`. This purpose of this convention is to enforce a single approach for how files are named.

The base class provides your class the following methods,
* `getValue()` - hands back the raw string value from the parsed INI
* `getNumeric()` - attempts to verify the numbery-ness of the raw string value parsed from the INI
* `getArray()` - Splits a comma-delimited string into an array
* `getBool()` - Returns literal boolean value `true` or `false`
* `getCurrentUsername()` - Returns string representation of the [effective username](http://www.lst.de/~okir/blackhats/node23.html).
* `getCurrentPassword()` - Prompts user for hidden input and returns string of the user entered value. Note that this is currently limited to one line of input (i.e. terminates on new line). The value is statically cached between any class that extends `Configuration`, such that user is prompted for their password only once.
* `getSecret()` - Prompts user for hidden input and returns string of the user entered value. Note that this is currently limited to one line of input (i.e. terminates on new line). The value is statically cached between *instances* of the specific `Configuration` implementation, such that the user is prompted only once for the specific secret.

### README
The `\Bart\Configuration\Configuration` class is the base of the Configuration system. It requires that implementations define one method `README()`. The idea here is that the README method provides the reader some hint of what the author was expecting to find in the configuration file.

In the following example, the `README()` method presents what the [GerritConfig.php](https://github.com/box/bart/blob/master/src/Bart/Configuration/GerritConfig.php) class expects to find in the `gerrit.conf` file.

```php
<?php
	/**
	 * @return string Sample of how configuration is intended to be defined
	 */
	public function README()
	{
		return <<<README
[gerrit]
; Required. The host running the service
host = gerrit.example.com

[www]
; Valid options: https (default), http
scheme = http
; default (empty)
port = 8080

[ssh]
; Defaults to 29418
port = 29418
; User and key file to use for ssh connections to the Gerrit server
; Generally, this user and key file should be managed via a tool like Puppet
user = gerrit
key_file = "/home/gerrit/.ssh/id_rsa"

README;
	}
```

## Testing that your README stays Up to Date

What's the biggest problem with documentation? The fact that it's always out of date! `=)`

One design decision behind the configuration class structure was to make sure that documentation stays up to date with reality. To accomplish this, we turned to unit tests. Specifically, the `ConfigurationTest` test class statically exposes a `assertREADME()` method to verify your configuration class' README is valid.

Behind the scenes, it actually writes the README method for a given configuration class to disk and then creates an instance of the class using the README's text as its actual configuration file. Using this instance, the test then iterates over each public method on the configuration class and asserts that it loads a value without raising an exception.

**Long story short**: it asserts that your README is a realistic representation of a config file's contents.

We made calling the method easy by wrapping it inside a trait. Mixin the `ConfigurationBaseTests` trait to your Test class, and it will add a single test method to your test class: `testReadme()`. The trait requires that you implement a single method named `configFileName()` (Sorry that it's not completely automated, but this reduces complexity). See the example below.

```php
class GerritConfigTest extends BaseTestCase
{
	// This adds a single test method to assert the README method on GerritConfigs
	// So now when you run `phpunit` this class will execute that test method.
	use ConfigurationBaseTests;

	private function configFileName()
	{
		return 'gerrit.conf';
	}
}
```

# Intended Deployment

This framework is intended to be used along with a system configuration tool like [Puppet](http://puppetlabs.com/about). All determination of configuration values per environment, role, or system name should be done therein, producing a clean, human consumable INI formatted configuration file.