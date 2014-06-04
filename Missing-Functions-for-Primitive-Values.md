# PHP Primitives, Extended

Out of the box, PHP has a lot of support for wrangling primitive values, but still leaves a bit to be desired. The `Bart\Primitives` namespace has a few classes to help fill the gaps.

# Numbers

See `Numbers::castToNumeric()` for help converting a string into a number. It tries a few of the commonly accepted best practices and then throws a `PrimitivesException` if it can't win.

# Arrays

## Value Exists?

One of the most common array methods I find myself is calling is `array_key_exists()`. Not only do I have trouble remembering the name of the method, I also have trouble remembering the order of the parameters.

`Arrays` has a few methods to help with this.

### Value or Default

`Arrays::vod(array $array, $key, $default = null)` returns the value for `$key` in `$array` or the `$default` value provided. This can be helpful simply for checking if the key exists since `null` loosely evaluates to `false`.

### Value or Fail

`public static function vof(array $array, $key)` returns the value for `$key` in `$array`. If `$array` has no such key, it will raise a `PrimitivesException`. Say goodbye to distracting `if (array_key_exists())` guards!
