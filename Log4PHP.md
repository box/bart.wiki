# Log4PHP

Bart uses [Pear log4php](http://logging.apache.org/log4php/docs/introduction.html) as its logging framework. This introduces a system dependency on the pear log4php package. We haven't found this to be to very prohibitive and hope this will the case for any other users.

# Initialization of Logging

Bart currently makes no effort to ensure that the log4php base `Logger` class is in your include path. It is recommended that you `require_once 'log4php/Logger.php';` in your top level script or bootstrap.

## Default Configuration

By default, log4php will print to your console at DEBUG level. This has nothing to do with Bart, but is the configuration of the log4php project. Please see their documentation.

## Using \Bart\Log4PHP Configuration

Bart provides a very basic wrapper for log4php, which will quickly configure the `Logger` class with some sane  defaults.

We use this in our unit test setup to turn all logging off.