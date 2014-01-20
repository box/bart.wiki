# The Base of All Tests

The `\Bart\BaseTestCase` class is the base of all Bart unit tests. We also use it as the base of all of our unit tests in our internal applications. It provides helpful methods for testing, as well as an intelligent test `setUp()`.

## Testing for Exceptions

The `assertThrows()` method takes an anonymous function as input and then runs it and asserts that the type of the thrown exception matches the expected. It will also assert the exception message contains a supplied string.

## Dealing with Temp Files and Dirs

Both `doStuffToTempFile()` and `doStuffWithTempDir()` will create either temporary files or folders for your test to use and then ensure they are removed after the test completes.

They each accept anonymous functions as a parameter. The expected signature for the method is `(BaseTestCase, String) => ()`. Once the temp resource is created, the function is invoked and passed the current test case (i.e. `$this`) and the string name of the file or directory.

## Dealing with Echo

Testing that a given method outputs a given string can be achieved with `captureOutputBuffer()`, which will run a provided anonymous function and then return any text output to the buffer. 

In general, this sort of testing can probably be accomplished by using better [[Logging|Log4PHP]] or combining more granular testing with extracted methods that produce the strings being echoed.


# PHPUnit Extensions

* [[StrictReturnValueMap]]

# Testing Specific Classes

## Mock Shell

`MockShell` provides the ability to mock and stub PHP methods like `exec()` and `passthru()` which make use of pass-by-reference parameters. See documentation at [[Bart Shell]].

## Reflection Helper

The `Reflection_Helper` provides an easy to use interface to the basic needs of [PHP Reflection](http://php.net/manual/en/book.reflection.php). Using Reflection in your tests can often be a solution to an otherwise nasty problem of exposing private class state for manipulation during test cases.

# PHPUnit Improvement

See [[box/shmock|https://github.com/box/shmock]]