* [I set some parameters in configuration file, but server ignores them](#i-set-some-parameters-in-configuration-file-but-server-ignores-them)
* [I have a conflict with other mods](#i-have-a-conflict-with-other-mods)
* [Where can I view the default configuration file?](#where-can-i-view-the-default-configuration-file)
* [Can I disable the general stamina or sleep mechanics separately?](#can-i-disable-the-general-stamina-or-sleep-mechanics-separately)

***

### I set some parameters in configuration file, but server ignores them

If there is an parse error in configuration file, the server will ignore all parameters from the configuration file and will use the default parameters.

If for some reason server ignores parameters from configuration file - check content of the config file using:

JSON validator: https://jsonlint.com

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

Naturally, to test compatibility, the wipe must be done on test server, since this will **DESTROY ALL PLAYERS DATA**.

### Where can I view the default configuration file?

If you've changed a parameter and want to revert it back without deleting the current configuration file, you can check the current configuration file with default values [here](Default-configuration-file). It gets updated after each modification update.

### Can I disable the general stamina or sleep mechanics separately?

You can do this in the config file, _StaminaGeneralOptions.IsActive => 0_ to disable the general stamina functionality, _StaminaSleepOptions.IsActive => 0_ to disable the sleep feature.

If the sleep stamina functionality is disabled, the sleepiness multiplier for the general stamina will always be "1".

If the functionality of the general stamina is disabled, the lack of sleep loses its meaning, since before that the lack of sleep lowered the regeneration rate of the general stamina.

Therefore, in case of disabling the functionality of the general stamina - lack of sleep imposes the following debuffs:
* Affects the speed of movement depending on the critical or low level of sleep
* Adds a chance to lose consciousness when the level of sleep is below the critical