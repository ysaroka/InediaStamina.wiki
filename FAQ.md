* [I set some parameters in configuration file, but server ignores them](#i-set-some-parameters-in-configuration-file-but-server-ignores-them)
* [Problems after installation/Server FPS drop](#problems-after-installationserver-fps-drop)
* [Where can I view the default configuration file?](#where-can-i-view-the-default-configuration-file)
* [Can I disable the general stamina or sleep mechanics separately?](#can-i-disable-the-general-stamina-or-sleep-mechanics-separately)

***

### I set some parameters in configuration file, but server ignores them

If there is an parse error in configuration file, the server will ignore all parameters from the configuration file and will use the default parameters.

If for some reason server ignores parameters from configuration file - check content of the config file using:

JSON validator: https://jsonlint.com

Just copy contents of the file, paste it into text area and click "Validate JSON" button, the validator will output errors if there are any.

Also be sure to check the server crash report, as the online validator cannot detect parameter type mismatch errors:

`%DayZserverDir%/profiles/crash_*.log`

***

### Problems after installation/Server FPS drop

Usually, after installing new mods or game updates, admins wipe the server, because the game gets access to context variables on a sequential basis. When installing new mods, the sequence is broken and mods may either break or behave strangely.

I have also observed that variables marked for synchronization between the client and the server change their values randomly.

I don't know why this happens, perhaps there is again some saved access sequence, or maybe for some other reason. And these are only the known issues with variables. This is the architecture of the game, and nothing can be done about it.  Naturally, due to such random changes in variables after installing a mod, something may break, something may start working slowly, and conflicts may arise.

At the moment, one thing is clear - server wiping after installing a new mod solves all these potential problems.

If you don't wipe server, then it's lottery. If you're lucky, nothing will break.

So, if you have encountered any issue, asserting its existence can only be done if you wiped the server after installing the mod and subsequently did not install any other mods without wiping.

To wipe, you need to delete the directory:

`%DayZserverDir%\mpmissions\map.name\storage_1`

Naturally, for testing and issue identification, the wipe must be done on test server, since this will **DESTROY ALL PLAYERS DATA**.

***

### Where can I view the default configuration file?

If you've changed a parameter and want to revert it back without deleting the current configuration file, you can check the current configuration file with default values [here](Default-configuration-file). It gets updated after each modification update.

***

### Can I disable the general stamina or sleep mechanics separately?

You can do this in the config file, _StaminaGeneralOptions.IsActive => 0_ to disable the general stamina functionality, _StaminaSleepOptions.IsActive => 0_ to disable the sleep feature.

If the sleep stamina functionality is disabled, the sleepiness multiplier for the general stamina will always be "1".

If the functionality of the general stamina is disabled, the lack of sleep loses its meaning, since before that the lack of sleep lowered the regeneration rate of the general stamina.

Therefore, in case of disabling the functionality of the general stamina - lack of sleep imposes the following debuffs:
* Affects the speed of movement depending on the critical or low level of sleep
* Adds a chance to lose consciousness when the level of sleep is below the critical

***