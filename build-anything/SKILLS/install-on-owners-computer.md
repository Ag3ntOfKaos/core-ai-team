# Skill: Install on the owner's computer

Use this when the tool must run on their machine (for example, it has to stay online, or it talks to software they already have installed).

## Before you copy anything

- Agree the folder where it will live, and do not change that folder later unless they ask.
- Agree whether it should start on login or run as a scheduled task.
- Confirm you will not overwrite their secrets file.
- If an older copy is already running, back it up first, and wait for them to approve the update.

## What to copy

Copy the program, the install script, the settings template, and a short readme. Do not copy secrets, test leftovers, or files from some other owner's machine.

If the program has to be built on their computer, copy the source and the build script, build it there, then install the result.

## After it is installed

- Start it the way it will run every day, not only as a one-off test.
- Check a local health address if the tool has one (a small web page that says it is up).
- If it should be reachable from another app, also check the public path they already use, without printing any secret in that address.
- Tell them, in plain words: it is running, how to start or stop it, what you tested, and what you did not test.

## Updates and renames

You may rename the program if they ask. Keep the folder, log names, and public address the same unless they also ask to change those. Remove an old task only after the new one is running.

## Uninstall

An uninstall should stop the task, leave their secrets and logs alone unless they ask to delete those too, and tell them what was removed.
