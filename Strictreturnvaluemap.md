# Overview
A class for use with phpunit stubs to ensure ordered calls of mocked methods with specific parameters

# How It Works
## Initialization
`\Bart\StrictReturnValueMap` requires the phpunit object to be passed in and also expects an array of arrays. Each element of the **parent** array represents an invocation of a mocked method. The Elements of the **child** arrays are the parameters expected to be passed to the mocked method, **except** for the last element which is the value which should be returned by the mocked method.

```
<?php

$phpu = $this;
$run_command_expects = new \Bart\StrictReturnValueMap($phpu, array(
	array("first command", 10, "first response"),
	array("second command", 10, "second response")
));
```

## Usage With Mocks
StrictReturnValueMap was made to be used within a callback in conjunction with `$this->will($this->returnCallback)`

