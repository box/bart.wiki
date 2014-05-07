# PHP Global Shell and System Methods

PHP comes with a bevy of global functions for interacting with the system. The `\Bart\Shell` class wraps many of these up into a single, cohesive class along with some added functionality.

## Testing

One major advantage of wrapping the behavior in a class is the increased convenience in testing (since it's pretty impossible to stub the results of global functions).

If you replace all your calls to the PHP global shell methods with invocations to the `Shell` class, you can create a mock `Stub` class and control the behavior of the methods called on the stub. The stub can then be passed in via the constructor to the dependent class, or instantiated on demand using [[Diesel]].

# Shelling Out with `Command`

Bart provides a dedicated class named `\Bart\Shell\Command` for executing shell commands. It is intended as a replacement for `shell_exec()` and `exec()`.

The `Command` class will shell escape your main command and each argument so you can be confident your command won't have unintended side effects. Failed commands will raise exceptions. Successful command output can be returned as arrays or a single string.

## Creating a new Command

The easiest way to create a new command is via the `Shell::command()` method. `Shell::command()` accepts a variable number of arguments. The first argument is the command string itself, in `printf` format. The remaining arguments are any shell arguments to the command itself.

The individual arguments will each be escaped and then substituted into the command string.

**NOTE** Since each command argument is shell escaped, each shell argument will be interpolated by `printf` as a string. So this effectively means you can only use `%s` as a placeholder in your command string.

See some discussion at http://asheepapart.blogspot.com/2013/05/say-goodbye-to-php-shellexec-and-php.html

## A Note on Exec

If you absolutely must use `exec()` and you are interested testing the code that uses it, then check out the `\Bart\MockShell` class (defined in the `./test` directory), which will let you setup mock expectations on method parameters as well as stub the output parameter references. See more discussion at http://asheepapart.blogspot.com/2012/10/testing-shell-methods-with-phpunit.html

# Reading from STDIN

You have two options to read data from STDIN.

 * `Shell::std_in()` which will continue reading from STDIN until it reaches an empty line
 * `Shell::std_in_secret()` which will prompt the user for input and not echo back the typed characters. This is useful for prompting for secrets or passwords. If you _are_ prompting for things like passwords, you may consider using the [\Bart\Configuration](https://github.com/box/bart/wiki/Configuration) class.


# Other Fun Methods

* `get_effective_user_name()`
* `ls()` List a file or directory if it exists. Directory listings will exclude . and ..
* `mktempdir()` Makes a temp directory
* `rmdir()` Recursively removes a directory
* `gethostname()` Always returns the FQDN


