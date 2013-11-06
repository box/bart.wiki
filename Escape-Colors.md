# Let There Be Color!

If you're dealing with PHP and the command line, using color in your output can drastically improvement the end user experience. `\Bart\EscapeColors` comes to the rescue.

```php
<?php
namespace Bart;

// Red is more likely to catch attention
echo EscapeColors::red('WARNING! Something is wrong.');

// Green is more likely make someone feel good
echo EscapeColors::green('Build successful!');

// Cyan is likely to stand out from other log information
echo EscapeColors::cyan('Phase one completed.');

// You can even do background color
echo EscapeColors::bg_color('yellow', 'Missing required dependency');

echo EscapeColors::bg_color('green', 'The answer is 42');
```

See all the possibilities by running `EscapeColors::all_fg()` in your console.
