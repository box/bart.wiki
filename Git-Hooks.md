# Git Hooks

Bart provides an extensible git hook framework. The framework can be used to power the hooks for all of your git projects.

## Configuration

The framework is driven from a configuration file that defines the relevant hooks to run each project.

All the configuration lives in `$bart_home/conf/hooks.conf`

## The Pre-Receive Hook

The pre-receive hook is designed to be symlinked from your upstream repo to a local checkout of bart on disk. It gathers repository information from the path and sends that to a pre-receive script which has been generalized to work for all of your repositories. It then runs all configured hooks for the repo.


### Setup

```shell
    cd /usr/local/lib/bart
    
    # Create the symlink to the pre-receive script
    # ...which will, in this case, verify received commits for repository "your proj"
    cd /git/projects/your-proj
    ln -s /etc/bart/hooks/pre-receive ./hooks/pre-receive
```

## The Post-Receive Hook

The post receive hooks functions identically to the pre-receive hook.

# Available Checks to Run in a Hook
## Stop The Line

This hook checks the health of a jenkins job. See below for example configuration.


    [jenkins]
    class = Stop_The_Line
    host = jenkins.example.com
    
    ; By default, the job name is inferred from the name of the repo
    ; Otherwise, use this config to override
    job_name = 'the-build'
    
    ; Show progress as hook runs
    verbose = yes

    enabled = yes


Will check the current health of the the "the-build" on the jenkins server at `jenkins.example.com`. If the job is currently unhealthy, the 
commit will be rejected unless the commit message contains the key "{buildfix}"

## Gerrit Approved?

This hook will verify the commit being pushed has been approved in [[Gerrit Code Review|Gerrit]]. See below for example configuration.


    // BART_DIR/etc/php/hooks.conf
    [gerrit]
    ; Show progress as hook runs
    verbose = yes
    enabled = yes


You will also be required to provide a configuration file for the `GerritConfig` class. See [[Gerrit]].


       
