Once Calvin is installed, preferably in a [virtualenv](Installation), there are some additional tricks that can may be useful. Please note that changing the configuration should not be necessary for normal operation.

Say that I'm working on an application in some project directory and as part of that project I need to develop a couple of new actors. Since they are not quite ready for the world yet, I'd like to keep them in a separate directory with my application. 

Let's have a look at Calvin's config system to find out how to solve that problem

## Some basics

Calvin uses [JSON][2] as config format, and the default built-in config looks like this (actual contents is subject to change, but not the structure):

    {
        "global": {
            "comment": "User definable section",
            "actor_paths": [
                "systemactors",
                "devactors"
            ],
            "framework": "twistedimpl",
            "remote_coder_negotiator": "static",
            "static_coder": "json"
        },
        "testing": {
            "comment": "Test settings",
            "unittest_loops": 2
        },
        "developer": {
            "comment": "Experimental settings"
        }
    }

It is divided into _sections_ (`global`, `testing`, and `developer`), and we allow the use of a special key `comment` to add any kind of text as the value (`comment` keys will be skipped by the config reader). The `global` section is the one to use for general changes, whereas the `testing` section is read by the testing frameworks and the `developer` section is a place to store information that would typically only be used by you during development. **N.B.** The name `global` has nothing to do with the scope of the settings, it is just a name. 

A config file should be named `calvin.conf` or `.calvin.conf` and Calvin will look for config files in the following places (in the listed order): 

1. Calvin's install directory
2. Users home directory
3. All directories between the current working directory and users home directory
4. The current working directory

If the current working directory is outside of users home directory, e.g `/opt/local/calvin/test/`, only (1), (2) and (4) are searched.
The last seen config file will have the highest priority, and what happens depends on the kind of value read. Simple values (numbers, booleans, strings, and null) are overwritten by later configs, whereas lists are _prepended_ by later configs.

## Configuring actor search paths

By default Calvin will look for actors in `systemactors/` and `devactors/` inside its install directory. We can add more actor search paths to Calvin by creating one or more _config files_.


Thus, if I wan't add my local actors I can simply drop a `calvin.conf` file with the following content in my development directory (e.g. `/home/fuzzbar/source/testing`) :

    {
      "global": {
        "actor_paths": ["./actors"]
      }
    }

The effect is that Calvin will now look for actors in `/home/fuzzbar/source/testing/actors`, `systemactors`, `devactors`, in that order.

Actor search paths can be specified in three ways:

1. relative to the install, e.g. `systemactors` or `devactors`, and is generally not useful outside the default config,
2. relative to the location of the config file, e.g. `./actors`, which is useful in the example case above, and
3. as absolute paths, e.g. `/opt/local/shared_actors`, which is useful for a config file residing in a home directory and applies to all Calvin projects.

## Configuring transports plugins (currently only on the develop branch)

By default Calvin registers calvinip as an possible transport interface, additional interfaces to register can be specified with "transports" in calvin.conf:

    {
      "global": {
        "transports": ["calvinbt"]
      }
    }

## Configuring a Control API proxy (currently only on the develop branch)

A remote Calvin runtime can be used as an proxy for the Control API by specifying the uri in calvin.conf:

    {
      "global": {
        "control_proxy": "calvinbt://E8:B1:FC:F1:87:AD:1"
      }
    }

## Configuring a storage proxy

A remote Calvin runtime can be used as an storage proxy by specifying the uri in calvin.conf:

    {
      "global": {
        "storage_proxy": "calvinbt://E8:B1:FC:F1:87:AD:1"
      }
    }

# Overriding configs temporarily
 
Sometimes, e.g. when debugging, it is useful to override the normal config setup and there are three independent ways of doing so: 

1. The environment variable `CALVIN_CONFIG_PATH` can be set to a colon-separated list of paths that
    will be searched after the default directories (1) through (4) above.

2. In order to _completely bypass_ the standard config paths, the environment variable `CALVIN_CONFIG`
    can be set to point to a `config file` that will be taken as the **only** configuration file,
    disregarding even the built-in settings.

3. Using _wildcard environment variables_ on the form `CALVIN_<SECTION>_<OPTION>` overrides
    options read from defaults or config files. `<SECTION>` must be one of `GLOBAL`, `TESTING`, `DEVELOPER`, or `ARGUMENT`,
    e.g. `CALVIN_TESTING_UNITTEST_LOOPS=42`

## Getting configuration information
When running a script with loglevel set to `DEBUG` or higher Calvin will show a great deal of information: the configuration, the paths searched for config files, the paths where config files where found, and all wildcard environment variables. 


[2]: https://en.wikipedia.org/wiki/JSON "JSON"