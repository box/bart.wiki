# Git Hooks

The Git Hook framework is a tool for managing [Git Hooks](http://git-scm.com/book/en/Customizing-Git-Git-Hooks). Driven by straightforward configuration, they provide the ability to power hooks for all of your Git projects.

# Components & Terminology

The key components to the Git Hooks are
* The configuration, `\Bart\GitHook\GitHookConfig`, which is where the hooks per project are specified
* The controller, `\Bart\GitHook\GitHookController`, which coordinates running any given hook
* The runners, implementing `\Bart\GitHook\GitHookRunner`, which represent the actual "Git Hook" concept and group together each of the unique actions to take during a Git Hook run
* The actions, implementing `\Bart\GitHook\GitHookAction`, which perform the actual work

A `GitHookAction` is akin to an atomic function run during a Git Hook. Using `GitHookAction` classes allows users to cleanly separate the concerns of each Git hook. For example, if during a `post-receive` run, a user wants to close a code review and send an email. Then both of those would be individual `GitHookAction` classes configured to run by the `\Bart\GitHook\PostReceiveRunner`.

# Getting Started

In order to get started, the `GitHookController` needs to be instantiated with the information about the Git repository and the hook name. The suggested way to do this is to link a PHP script from the `.git/hooks` directory of the repository, which will know the repository and hook information. See an example script at [bart:///bin/git-hook-runner](https://github.com/box/bart/blob/master/bin/git-hook-runner). It's not the exact script that we use, but it's close.

## Setting up the configurations

The `GitHookController` will need to know some basic info about the repository. This information is managed by the [[ProjectConfiguration]] class, `\Bart\GitHook\GitHookConfig`. This means the project will need to have a `.conf` file checked into the repository at path `./etc/githook.conf`. See the `README()` method of `GitHookConfig` for an example.

Currently Bart supports `pre-receive` and `post-receive`. This is mainly due to the fact that there hasn't been demand for any other runner types.

### Global Configurations

* `general.valid_refs` (required) specifies a list of Git refs which should be handled by the Controller. All other refs will be ignored.
* `notifications.emergency_notification_email` (optional) If there is an emergency detected in a commit message, then email the address specified by this configuration. If this configuration has no value, then no email is sent.
* `notifications.subject` (optional) Used for the email subject for the emergency notifications
* `notifications.body` (optional) Used for the email body for the emergency notifications

## Emergencies

In the case of emergency, it might be undesirable to run the Hooks. In such a case, set the *very first* characters of the commit message to `EMERGENCY`. This will signal the `GitHooController` to skip all the hooks.

If the configuration is set to send a notification email, then an email will be sent.

# Hooking up an action to a hook runner

An action is associated with a type of Git Hook (i.e. a `GitHookRunner`), by listing the [FQCN](http://php.net/manual/en/language.namespaces.rules.php) of the `GitHookAction` in the project configuration file. See below for an example of running `GerritApproved` during the Git pre-receive hook and two hooks during post-receive.

```ini
[pre_receive]
hook_actions = '\Bart\GitHook\GerritApproved'

[post_receive]
hook_actions = '\Bart\GitHook\JiraComment', '\Bart\GitHook\GerritAbandon'
```

# Available GitHookAction classes

## Gerrit Approved?

`GerritApproved` validates the commit has a [[Gerrit Code Review|Gerrit]] and that the review is approved & verified. Otherwise, the hook raises an exception.

*Please NOTE* `GerritApproved` relies on the configuration outlined in [[Gerrit]].

## Gerrit Abandon

`GerritAbandon` will abandon any review linked to a `Change-Id` in the commit message. It does not fail if there are no `Change-Id`'s found. This is useful if you use Gerrit as only a code review tool, and not your Git management tool.

*Please NOTE* `GerritAbandon` relies on the configuration outlined in [[Gerrit]]. 

## Jira Comment

`JiraComment` will post a comment on any ticket mentioned in a commit message. 

*Please NOTE* `JiraComment` relies on two types of configuration:

1. The system configuration outlined in [[JiraClient]]
1. `GitHookConfig` configuration defined for `jira.comment_template`

## Code Freeze

A Code Freeze is when users are requested to refrain from pushing new code. This is often done during maintenance or critical business windows. When using the Bart Git Hooks framework, enforcing a Code Freeze is straightforward.

To use the hook, follow two steps,

1. Define your `githooksystem.conf` file on disk (snippet below). This file will define which repositories are frozen and, optionally, which users are exempt from the freeze. For an entire breakdown of the configuration file, see:
  1. The `README()` method in the [CodeFreeze](/box/bart/blob/master/src/Bart/GitHook/CodeFreeze.php) class itself.
  1. The documentation on Bart [[Configuration]] classes.
1. Add the `\Bart\GitHook\CodeFreeze` class to your `pre-receive` hook list.  

```ini
; githooksystem.conf snippet
[frozen]
repo_names = 'all'
super_users = clouseau, dreyfus
```

## Adding Custom Hook Actions

The Git Hook framework is designed to provide a large deal of flexibility to the implementer. When we designed the system, we had two requirements:

1. It should be easy for adopters of the framework to implement custom hooks
1. Custom hooks should not be required to be merged into Bart

We accomplished both of these. In order to create a custom hook, create a derived class that extends `GitHookAction`. Your custom hook class will be required to implement the following method:

```php
	/**
	 * Run the action
	 * @param \Bart\Git\Commit $commit commit to verify
	 * @throws GitHookException if requirement fails
	 */
	public abstract function run(Commit $commit);
```

There are no requirements about the derived class's namespace or location on disk. It simply needs to be available to the autoloader or already loaded.

Finally, all that's left is to list the hook action in the appropriate section of the project's `./etc/githook.conf` configuration.

### An Example of Adding a Custom Hook Action

Let's say we have a project called `battleship` and we want to add a hook action to validate a build passed in Travis CI prior to merging. Our steps will be as follows,

1. Create a derived class from `GitHookAction` called, e.g., `\My\Namespace\TravisCIPassing`
1. Implement the `run()` method
1. Write some unit tests to make sure `TravisCIPassing` works
1. Deploy the new code to the Git server
1. Update the `./etc/githook.conf` file in the `battleship` repository so that it lists `\My\Namespace\TravisCIPassing` for the `pre-receive.hook_actions` setting.

Incidentally, if someone actually does create this hook, please submit a pull request to add it to Bart. =)

# History and deprecation

The Git Hook code was some of the first code contributed to the Bart codebase and was finally upgraded in the 2.0.0-beta release. Several of the existing hooks were deprecated at that time and the majority framework was incompatibly replaced. This was primarily due to the change from system-wide configuration to [[ProjectConfiguration]].

## Commit Message Flags

A commit message flag was a way for the commit author to communicate with the build & hook system. A commit message flag is part of the commit message text and is identified by the following form,
* `{name}`, or
* `{name:details}`

Some examples were `{nobuild:This commit bumps a version number}` or `{buildfix}`. The Git Hook framework previously parsed the flags so they could be used individually by each of the Hooks. However, none of the existing hooks require the functionality. It's remains a useful convention that has potential to be picked up again.
       
