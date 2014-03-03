# Git Hooks

Bart provides an extensible git hook framework. The framework can be used to power the [git hooks](http://git-scm.com/book/en/Customizing-Git-Git-Hooks) for all of your git projects.

## Code Heterogeneity

The Git Hook code was some of the first code contributed to the Bart codebase and hasn't been given the love it deserves as the rest of the codebase evolved. This manifests in two places:

1. The naming convention is not FIG compliant
1. The configuration system still uses the classic `Bart\Config_Parser` syntax and hard-coded file location

Newer code developed in the module adheres to new standards, in the hope of incremental improvement.

# Introduction

The heart of the Git Hook framework is the `GitHookController` class, which fires off a `GitHookRunner` to run each of the `GitHookAction` *classes* configured for the given *git* hook. 

For example, imagine you have a post-receive hook that needs to both start a build in Jenkins and also needs to update a review status in Gerrit. There are two git hook classes that provide this functionality, respectively `Bart\Git_Hook\Build_In_Jenkins` and `Bart\Git_Hook\GerritMerge`. To hook these up to run when your hook runs, you would configure `hooks.conf` (described below) to run both of these classes for the `post-receive` hook runner.

## System Configuration

The `git-hook-runner` is designed to be a generic script such that it can be reused for any git project repository. The intended use is that the literal hooks in each of your git repositories are symlinks to the bart `git-hook-runner` script, or your own wrapper script for it.

This will require a little bit of system configuration on your part. See below for an example.

The following system configuration assumes you have may have existing executable hooks collected in a `$hookName.d` directory, e.g. `pre-receive.d` holds all the scripts to run for the git `pre-receive` hook. This makes it possible to adopt the Bart Git Hooks without having to wholesale replace your existing hooks. See [[https://gist.github.com/asheepapart/9282466]] for an example script to do this.

```shell
# Let's assume this is your upstream git repository
cd /var/lib/gitosis/repositories/your-proj.git

# Hook up a pre-recieve hook to run the Bart git hooks
# Ideally, your system configuration tool would do this for you.
ln -s /usr/local/lib/bart/bin/git-hook-runner ./hooks/pre-receive.d/bart-git-hook-runner
```

## Runtime Configurations

The framework is driven from a configuration file that defines the relevant hooks to run each project.

All the configuration lives in `$bart_home/conf/hooks.conf`.

The main section of the configuration defines the relevant hook classes to run for each git hook type.

```ini
[pre-receive]
; List the hooks to run for pre-receive hooks
; Run the git hook class defined in the `stop-the-line` section below
names = stop-the-line

[post-receive]
; List the hooks to run for post-receive hooks
; Run the git hook classes defined in the `move-the-line` and `gerrit-merge` sections below
names = move-the-line, gerrit-merge

; ... you'd list any other hooks here, e.g. [pre-commit]

;; The remaining sections match with the names defined above
;; Some samples follow


[stop-the-line]
; Configures `Bart\Git_Hook\Stop_The_Line` as the class to run the stop-the-line hook
class = Stop_The_Line
enabled = yes

;; E.g. configuration for name = stop-the-line
[move-the-line]
; Configures `Bart\Git_Hook\Build_In_Jenkins` as the class to run the move-the-line hook
class = Build_In_Jenkins
enabled = yes
; Disables the hook for the git repository named `some-project` 
enabled<some-project> = no

```


# Available GitHookAction classes
## Stop The Line

This hook checks the health of a jenkins job. See below for example configuration. See [[Jenkins]] for details of the class.

```ini
    ;; configuration snippet from BART_DIR/etc/php/hooks.conf
    [jenkins]
    class = Stop_The_Line
    host = jenkins.example.com
    
    ; By default, the job name is inferred from the name of the repo
    ; Otherwise, use this config to override
    job_name = 'the-build'
    
    ; Show progress as hook runs
    verbose = yes

    enabled = yes
```

It will check the current health of the the "the-build" on the jenkins server at `jenkins.example.com`. If the job is currently unhealthy, the commit will be rejected unless the commit message contains the key "{buildfix}"

## Gerrit Approved?

This hook will verify the commit being pushed has been approved in [[Gerrit Code Review|Gerrit]]. See below for example configuration.

```ini
    ;; configuration snippet from BART_DIR/etc/php/hooks.conf
    [gerrit]
    ; Show progress as hook runs
    verbose = yes
    enabled = yes
```

You will also be required to provide a configuration file for the `GerritConfig` class. See [[Gerrit]].

## Gerrit Merge

If you are like us, then you may not want to rely on the replication plugin of the Gerrit code review system. In this case, you're stuck with manually merging your changes with `git push` and then abandoning your commits in Gerrit.

To get around this manual labor, we wrote a `GitHookAction` that will update the Gerrit database with the merged commit.

```ini
;; configuration snippet from BART_DIR/etc/php/hooks.conf
[gerrit-merge]
;; NOTE that a separate configuration for underlying Gerrit service is located in gerrit.conf
class = GerritMerge
enabled = yes
```

See [[Gerrit]] for explanation about how we configure Bart for interacting with Gerrit.

# Commit Message Flags

A commit message flag is a way for the commit author to communicate with the build & hook system. A commit message flag is part of the commit message text and is identified by the following form, `{name}` or `{name:details}`. Some examples are `{nobuild:This commit bumps a version number}` or `{buildfix}`. The Git Hook system will parse the flags and they are used individually by each of the Hooks.
       