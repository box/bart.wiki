# What is Gerrit?

Gerrit is a web based code review system, facilitating online code reviews for projects using the Git version control system.

It was originally developed at Google for the Android project. See the homepage https://code.google.com/p/gerrit/

The name itself is a play on words of the project, Rietveld, that originally inspired Gerrit.

# A Gerrit API

Gerrit plays a part in our automation and we use the `\Bart\Gerrit\Api` class to assist with those efforts. Currently, the `Api` class provides two methods.

1. `getApprovedChange()` will query Gerrit for a `Change-Id` with a matching `commit hash` and an _approved_ code review. Otherwise, it will return null.
1. `review($commitHash, $score, $comment)` will add a code review to the change set that contains the `commitHash`. The review will have score `$score` and the comment will be the text supplied in `$comment`.

# Configuration

`Api` uses `GerritConfig` for its configurations. The `GerritConfig` class is a subclass of [[Configuration]]. the `README()` for the class currently returns,

```INI
[gerrit]
; Required. The host running the service
host = gerrit.example.com

[www]
; Valid options: https (default), http
scheme = http
; default (empty)
port = 8080

[ssh]
; Defaults to 29418
port = 29418
; User and key file to use for ssh connections to the Gerrit server
; Generally, this user and key file should be managed via a tool like Puppet
user = gerrit
key_file = "/home/gerrit/.ssh/id_rsa"
```
