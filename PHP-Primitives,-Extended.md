Out of the box, PHP has a lot of support for wrangling primitive values, but still leaves a bit to be desired. The `Bart\Primitives` namespace has a few classes to help fill the gaps. If you agree that it's a pain to need to remember the names of all the global methods and glue them together to achieve basic operations, then this namespace is for you! 

# Numbers

* `Numbers::castToNumeric()` helps convert string into a number. It tries a few of the commonly accepted best practices and then throws a `PrimitivesException` if it can't win. Check out some use cases in the [Numbers test class](https://github.com/box/bart/blob/master/test/Bart/Primitives/NumbersTest.php).

# Strings

* `Strings::endsWith($fullString, $subString)` and `Strings::startsWith($fullString, $subString)` - Never again remind yourself how to deal with the edge cases of these simple questions
* `Strings::summarize()` shortens a string for display when space is limited
* `Strings::titleize()` makes strings more appropriate for use in titles (i.e. capitalizes first letters)
* `Strings::isNullOrEmpty()` makes client code much easier to read
* `Strings::stringOrEmpty()` helps client code worry less about null values

# Arrays

* `Arrays::hashToS()` - Save yourself the trouble of iterating over key value hashes

## Value Exists?

One of the most common array methods I find myself is calling is `array_key_exists()`. Not only do I have trouble remembering the name of the method, I also have trouble remembering the [order of the parameters](https://gist.github.com/salathe/1672543).

* `Arrays::vod()` - Returns a value or a **default**. It makes dealing with missing keys much cleaner. I also enjoy it as a simple alternative to needing to ever use `array_key_exists()` again.
* `Arrays::vof()` - Returns a value or raises a `PrimitivesException`. Say goodbye to distracting `if (array_key_exists())` guards!