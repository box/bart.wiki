# Overview
A class for use with phpunit stubs to ensure ordered calls of mocked methods with specific parameters

# How It Works
## Initialization
`\Bart\StrictReturnValueMap` expects an array of arrays. Each element of the **parent** array represents an invocation of a mocked method. The Elements of the **child** arrays are the parameters expected to be passed to the mocked method, **except** for the last element which is the value which should be returned by the mocked method.
