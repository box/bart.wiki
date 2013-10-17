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
StrictReturnValueMap was made to be used in PHPUnit tests within a callback in conjunction with `$this->will($this->returnCallback)`

```
<?php
$ssh_mock = $this->getMockBuilder('\Foo\Ssh')->getMock();
$ssh_mock->expects($this->any())
	->method('run_command')
	->will($this->returnCallback(
		function(\PHPUnit_Framework_MockObject_Invocation $invocation) use ($run_command_expects)
		{
			return $run_command_expects->checkInvocation($invocation->parameters);
		}
	));

// Now continue with your test as normal, when completed use the 
// verify() method to ensure all expected invocations were run

$run_command_expects->verify();

```

# Class Methods
**__construct** (_\Bart\BaseTestCase_ $phpu, _Mixed[]_ $requests): `$map = new \Bart\StrictReturnValueMap($phpu, $invocations);`


**checkInvocation** (_Mixed[]_ $parameters): `$map->checkInvocation($actualParameters);`
Supply an array of parameters for the next expected invocation, if it matches the expected values the test will pass and the associated return value will be returned. If the parameters **DO NOT MATCH** the test will fail, however the scheduled return value **will still be returned.** If invocations are executed out of order the tests will fail.

**verify** (): `$map->verify()`
After all tests are complete, run verify() to ensure ALL expected invocations were run. If 10 expected invocations are supplied but only the first 5 are run **all tests will pass.** To ensure ALL 10 are run as expected, run the verify() method