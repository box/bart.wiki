# Overview

The `Bart\Curl` class provides a simpler, more intuitive client on top of the PHP `curl_init()` method group.

## HTTP APIs

For more complex uses of HTTP resources, the [[Http API Client]] does a great job providing the common tools you need. For anything more than a one-off curl request, this will probably be the class you want.

## Unit Testing

Aside from the improvement in readability and use, using a class to manage your external curl execution provides an immediately benefit in unit testing. See [[Diesel]] and [[Unit Testing]] for more discussion on the basics of unit testing with Bart.

# HTTP Methods

As of this writing, `Curl` provides basic HTTP methods `get()`, `post()`, and `put()`. As of yet, we haven't had a need for the others, however I'm in full support of adding more!

## Return Values

Gets, posts, or puts will return an array with headers, curl info, and the response body.

```php
<?php
return array(
   'info' => curl_getinfo(),
   'headers' => // array of headers
   'content' => // the body of the response
);
```

### Headers

By default, headers are parsed and returned. This can be disabled via `setPhpCurlOpts(array(CURLOPT_HEADER => false))`.

The headers will be returned as an array matching the format specified by http://php.net/manual/en/function.http-parse-headers.php .

## Bad Requests

An `Exception` is thrown if any errors are encountered. Future work plans to add a `CurlException` but that hasn't happened yet.

## Authorization

If your curl request uses HTTP authorization, set the username, password, and auth method with `Curl::setAuth()`.

## Any Other Curl Options?

As a fall back, use `Curl::setPhpCurlOpts()` to specify any options not explicitly exposed by the class. `setPhpCurlOpts()` accepts a key-value array of PHP Curl Flags to their Values. These are set directly on the curl resource handle during execution of the request.

E.g. Set the connection timeout and request timeout,

```php
<?php
$curl = new \Bart\Curl($uri);
$curl->setPhpCurlOpts(array(
    CURLOPT_CONNECTTIMEOUT => $timeout,
    CURLOPT_TIMEOUT => $timeout,
));
```

See the full list of curl options, http://www.php.net/manual/en/function.curl-setopt.php

# Under The Hood

Under the hood, all the http methods use the private `request()` method, which deals with the fun of creating a curl handle, setting the options, mucking with HTTP methods, parsing the return content, and checking for errors.

# Known Limitations

## Multi-part forms

Out of the box, PHP curl does not play nice with uploading files.

Furthermore, due to the fashion by which form parameters are provided to the HTTP methods, a HTTP form parameter can be specified only once. So, if you have a form that expects multiple values for a given field, then you currently would be unable to use the `\Bart\Curl` class. There are epic plans in the works to address this (potentially by adopting http://blog.srcmvn.com/multiple-values-for-the-same-key-and-file-upl/). 