# What is Dependency Injection?

Dependency injection comes in many forms in many languages. In Bart, it's primary use is to provide a way to control the instantiation of class instances. In other words, we replace every use of the `new` operator with dependency injection, so that we can inject our own process into the creation of any object. This process is often referred to as Inversion of Control (IoC).

## Why Is This Useful?

The most immediate benefit of injecting `Diesel` into the creation of new objects, is that it provides us the ability to inject stubs or mock objects during test time.

# Diesel

`\Bart\Diesel` is an IoC container. All dependency configuration is **managed by code** that you write. This is in contrast to other systems that require external configuration files, such as XML, which very quickly become unmanageable and introduce version control conflicts and overall headache. 

The class itself at its core is a simple registry of class names to instantiation configurations. With `Diesel` in place, you will no longer create classes using `new`, instead you will use `Diesel::create()`.

## Instantiating New Objects

To create a new object using Diesel, you use the `create()` method. This is best demonstrated via code.

```php
<?php
namespace Bart;

// A new instance of the Shell class
/** @var Shell shell */
$shell = Diesel::create('\Bart\Shell');

// A new instance of Curl($baseUri, $port)
/** @var Curl curler */
$curler = Diesel::create('\Bart\Curl', $baseUri, $port);

```

In the code above, `$shell` will be an instance of `Bart\Shell` and `$curler` will be an instance of `Bart\Curl`. In both of the examples, the instance returned will either be a pre-configured instance or simply the result of `new \Bart\Shell()` or `new \Bart\Curl($baseUri, $port)` respectively.

The `Curl` example demonstrates that the parameters passed to `create()` are passed along to the instantiation method.

## Configuring Dependencies

Diesel configuration is most often used during testing. And most of that configuration is simply to register PHPUnit mock objects with `Diesel` so that they will be used *instead* of real instances of the requested class.

The following code will register a mock [[Shell]] object with Diesel to be used in a test.

```php
<?php
namespace Bart;

$mockShell = $phpunit->getMock('\Bart\Shell');
$mockShell->expects(...)
  ... // configure expectations

Diesel::registerInstantiator('\Bart\Shell', function() use ($mockShell) {
    return $mockShell;
});

// Now, when some class asks for Shell, it will get this mock instance instead
```

The [[Base Unit Test|Unit Testing]] provides a convenience method to register a instance with `Diesel`. It is highlighted in the snippet below.

```php
<?php
// From within your unit test
$this->registerDiesel('\Bart\Shell', $mockShell);
```

## Why Diesel?

The name "Diesel" comes from the backronym, Dependency Injection Epic Structured Extreme Language.

# More Discussion

* http://asheepapart.blogspot.com/2012/02/introduction-diesel-php-dependency.html
* http://asheepapart.blogspot.com/2012/07/php-dependency-injection-part-2.html