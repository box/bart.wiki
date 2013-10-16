# Overview

Dealing with configuration is always a challenge. I've gone through several iterations of what I feel works well. This is the latest.

## Concept

The basic concept behind this basic framework is that configuration groups must be well defined. So, a configuration group has an INI file with a well defined schema and a PHP class that models the INI file.

# How It Works

## Initialization

`\Bart\Configuration\Configuration` expects all configuration files to be located in the same location. The idea behind this decision is to prevent the scatter of configuration files all over the system for a single application. This fits in cleanly with the RedHat standard of, for example, placing all configuration in `/etc/app-that-uses-bart/*.conf`.

You must initialize `Configuration` with the path.

```php
<?php
\Bart\Configuration\Configuration::configure('/etc/my-app');
```

## Configuration Base Class

To use the framework, extend `\Bart\Configuration\Configuration`. The name of your class will be used to determine the file name on disk in which to find the INI configurations for your class. This purpose of this convention is to enforce a single approach for how files are named.

This provides your class the following methods,

### README
The `\Bart\Configuration\Configuration` class is the base of the Configuration system. It requires that implementations define one method `README()`. The idea here is that the README method provides the reader some hint of what the author was expecting to find in the configuration file.

In the following example, the README() method presents what the `GerritConfig` class expects to find in the `gerrit.conf` file.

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

# Intended Deployment

This framework is intended to be used along with a system configuration tool like [Puppet](http://puppetlabs.com/about).