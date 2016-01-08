# Jenkins Jobs

`\Bart\Jenkins\Job` provides a light client for the [Jenkins JSON API](https://wiki.jenkins-ci.org/display/JENKINS/Remote+access+API).

With it you can,

* Check build health
* Start jobs
* Query job status


## Method Breakdown

* `isHealthy()` - Checks the health of the Jenkins project by checking if the last completed build was successful.
* `start(array $buildParams = [])` - Starts a new build, with the set of build parameters (`$buildParams`).
* `queryStatus()` - Checks the status of the latest build.
* `waitUntilComplete($pollPeriod = 1, $timeoutAfter = 45)` - Polls Jenkins every `$pollPeriod` **seconds**, until the latest build is complete, or if the timeout is reached. The `$timeoutAfter` is set in **minutes**.

## Example

In order to create a Jenkins `Job`, a `\Bart\Jenkins\Connection` class needs to be instantiated. If the Jenkins instance doesn't allow anonymous connections, authentication can be set via the `setAuth()` method.
```php
$domain = 'jenkins.example.com';
$connection = new \Bart\Jenkins\Connection($domain);
```

Now the `Job` class can be instantiated with a specific project path.
```php
// This path is just a copy-paste from your Jenkins web UI
$projectPath = 'job/BaseProject/job/SubProject';
$job = new \Bart\Jenkins\Job($connection, $projectPath);
```
To start a new build, it is as simple as calling the `start()` method with a set of build parameters.
```php
$buildParams = [
  "key" => "value",
];
$job->start($buildParams);
```

# Jenkins Connection

`\Bart\Jenkins\Connection` provides an interface between the remote Jenkins REST API and client code. This class also allows the specification of a protocol, i.e. HTTP or HTTPS, along with the port that the Jenkins instance is running on.

## Method Breakdown

* `setAuth($user, $token)` - If your Jenkins instance doesn't allow anonymous connections, authentication must be set via this method.

# Jenkins Git Hooks

`Job` plays a large part in the [[Git Hooks]] classes.

**NOTE** The `\Bart\Git_Hook` namespace is part of the [[Old Bart]].

## Stop the Line

Stop the line is the concept that if the build is broken, all work should stop until the root cause is determined. In other words, new commits should be allowed to a repo only when the repo is healthy. The `Bart\Git_Hook\Stop_The_Line` hook can be configured to enforce just this behavior for a given repository.

`Stop_The_Line` will check the health of the build for the given repository and will _only_ allow a commit through if one of the following is true,

* The build is healthy
* The commit specifies the `{buildfix}` flag. See [[Git Hooks]] for information on commit message flags.

## Firing Off Builds Post Git Receive

For continuous integration environments, it can be immensely useful to have a new build fire off for each commit checked into your source control. In this way, you don't need to rely on timers or pull processes in your build system.

The `Bart\Git_Hook\Build_In_Jenkins` hook can be configured to start new Jenkins jobs as a post receive task of each commit. It supports a few commit message flags. See [[Git Hooks]] for an explanation of commit message flags.

* `nobuild:<explanation>` - This flags the hook to exit early and not start a new job. It will log the $explanation.
* `deploy` - If the `deploy` flag is specified, `Build_In_Jenkins` will alternately start a job configured as the `deploy-job` instead of the normal build. This is intended to be used as a way for a developer jump start the deployment process for a given build (assuming that it passes the tests!).

