# Welcome to the bart wiki!

# Purpose
Bart is a PHP project. It originally began its life as a collection of Build and Release Tools used internally at Box. Over time, it's grown into a collection of critical pieces of our PHP frameworks.

# Using It
 We use [Composer](http://getcomposer.org) to bundle Bart into our other projects. Below is the quick `composer.json` snippet.

```javascript
     "require": {
        "box/bart" : "dev-master"
     }
```

Then we'll typically have a bootstrap file that requires Bart's bootstrap file.

```php
<?php
$bart_src = self::root() . '/vendor/box/bart/src';
$bart_common = "$bart_src/Bart/bart-common.php";

if (!file_exists($bart_common))
{
	echo <<<HELP
Cannot find required Bart code in the local path.
Have you run `composer install`?

See documentation on Bart and Composer

HELP;

	exit(1);
}

require_once $bart_common;

\Bart\Autoloader::register_autoload_path($bart_src);
```

# Key Classes
Bart is structured using PHP Namespaces. All classes in Bart are defined within the parent `Bart` namespace.

* [[Autoloading]]
* [[Dependency Injection|Diesel]]
* [[PHP Global System Method Wrappers|Shell]]
* [[SSHWrapper]]
* [[Configuration]]
* [[Curl]]

## Logging
Bart initially used a home grown class called [[Witness]] to deal with reporting output back to standard out. It was a sad attempt and we eventually decided to replace it with pear's [Log4PHP](http://logging.apache.org/log4php/docs/introduction.html). See [[Logging]] for some enhancements Bart provides to Log4PHP, as well as a sample configuration.