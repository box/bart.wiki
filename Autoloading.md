# What is Autoloading?

Autoloading is PHP's approach to handling `Class Not Found` exceptions. It supplies you an opportunity to load  class files on demand rather than spending time `require_once`-ing all your class files and messing with `include_path`. See the full details at http://php.net/manual/en/language.oop5.autoload.php

# The Bart Autoloader

Projects today may have several source roots, especially when they rely on open source projects bundled within  them or in system level directories. This becomes even more true when you consider classes that only apply to test environments, which should definitely not be in scope in production.

Bart has two classes, `Autoloader` and `AutoloaderPHP4` which give you a way to hook up all the source roots for your code. `Autoloader` is for code that uses PHP namespaces and `AutoloaderPHP4` is for code that uses the classic underscore notation.

Both classes function almost identically with the exception being in how they break apart your class names to find the class files. The algorithm is to break apart the class name into pieces that represent the path on disk to the class file. Read more about it at http://developers.blog.box.com/2011/10/27/php-autoloader-building-your-own-register/

## Adding a Source Root

Once `Autoloader` has broken down the path to the class file, it will iterate through each of the source roots in which it has been configured to look until it finds a match. If no match is found, it returns null signaling PHP to move on to any other registered autoloaders.

Order matters here. `Autoloader` will look through source root directories in the order in which they were registered. If you are using namespaces, it's unlikely you run into a conflict, but with the classic underscore approach, it's possible you could have a collision.

## Example

When the Bart unit tests startup, we want to add the test root as an autoload path so that other tests can reference each other.

```php
<?php
// Add test root to autoload register
// This lets test classes reference other test classes
\Bart\Autoloader::register_autoload_path("$bartCheckoutRoot/test");
```