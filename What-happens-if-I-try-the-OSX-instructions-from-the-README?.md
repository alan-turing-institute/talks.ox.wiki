The instructions after updating brew are:

    `eval $(docker-machine env default)`
    `docker-machine start default`

**Issues:**

The above commands either complain that the machine doesn't exist or isn't running

Attempted:
- `docker-machine create default` which gives an error ending:
      `Error creating machine: Error in driver during machine creation: Error setting up host only network on machine start: The host-only adapter we just created is not visible. This is a well known VirtualBox bug. You might want to uninstall it and reinstall at least version 5.0.12 that is is supposed to fix this issue`
- **Note:** I already had a version of VirtualBox that should have worked, but I tried reinstalling it at versions 5.x and 6.x and got the same output
- Looked at https://github.com/docker/machine/issues/4066 and tried restarting machine - same result


Started a docs PR at [#1](https://github.com/alan-turing-institute/talks.ox/pull/1)