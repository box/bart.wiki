# SSH

The `SshWrapper` class provides a straightforward way to perform remote SSH commands. At its core it creates a  safe [[Shell Command|Shell]] using the system's `ssh` client.

## Automation

The `SshWrapper` class is especially useful for automation scripts that will run without an active ssh agent. Use the `SshWrapper::setCredentials($user, $keyFile)` method to set the user and key file to be used for the ssh connection.

An example of this is the [[Gerrit\Api|Gerrit]] class, which needs to authenticate to a Gerrit ssh daemon as an automation user for git hooks in a headless environment. 