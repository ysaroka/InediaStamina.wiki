### I set some parameters in configuration file, but server ignores them

If there is an parse error in configuration file, the server will ignore all parameters from the configuration file and will use the default parameters.

If for some reason server ignores parameters from configuration file - check content of the config file using:

[JSON validator](https://jsonlint.com): https://jsonlint.com

Just copy contents of the file, paste it into text area and click "Validate JSON" button, the validator will output errors if there are any.

You can also check server crash reports, there may be errors in json files:

`%DayZserverDir%/profiles/crash_*.log` or `%DayZserverDir%/profiles/script_*.log`

### I have a conflict with other mods

Usually, after installing new mods, admins wipe the server, because the game gets access to context variables on a sequential basis. When installing new mods, the sequence is broken and mods may either break or behave strangely.

If you don't wipe server, then it's lottery. If you're lucky, nothing will break.

You need to test compatibility after wiping the server. And if the problem is reproduced after the wipe, then you can claim that the problem is exists.

Why can’t we say anything about incompatibility without making server wipe?

Because in the game all mods use the same context with context variables. And access to them occurs according to the principle of sequence. Accordingly, if a new mod is added or an old one is removed, the sequence is broken. One mod starts using the variables of another - it's absolute randomness, everything will break, or certain functions will break, or nothing will break.
This is architecture of the game, nothing can be done about it.

Server wipe clears the context variables, after which each mod creates new ones in correct sequence without conflicts.

To wipe, you need to delete the directory:

`%DayZserverDir%\mpmissions\map.name\storage_1`

Naturally, the wipe must be done on test server, as this will **DESTROY ALL PLAYERS DATA**.