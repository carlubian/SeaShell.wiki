SeaShell environments are a mechanism similar to Python venvs or Anaconda virtual environments. They allow a local set of libraries completely separate from one another and from the global system environment.

## Create an environment

Open a SeaShell terminal and run the <code>Environment /Info</code> command. It should state that there is no active virtual environment, as new sessions open in the global environment.

Now create an empty directory somewhere locatable (with <code>Change-Directory D:\Files > Create-Directory /Name SeaShellTest > Change-Directory</code>) and run the <code>Environment /Create</code> command.

This will create an empty environment in the directory. As part of this process, a SeaShell.Environment.ini file is created:

```ini
[Environment]
Name = VirtualEnv
Description = Description of your virtual environment here.
```

This file can be used to customize the environment.

## Load the environment

While on the same directory, run the <code>Environment /Load</code> command. This will activate the environment.

From now on, Otter will operate on the environment, installing libraries in the local directory and preventing pollution on the global environment.

TODO: Explain priority/overwrite mechanisms.

## Unload the environment

Run the <code>Environment /Unload</code> to return to the global environment.