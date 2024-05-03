* [I set some parameters in configuration file, but server ignores them](#i-set-some-parameters-in-configuration-file-but-server-ignores-them)
* [Where can I view the default configuration file?](#where-can-i-view-the-default-configuration-file)
* [How to make the impact of weight on stamina consumption more casual or hardcore?](#how-to-make-the-impact-of-weight-on-stamina-consumption-more-casual-or-hardcore)
* [How does character's load weight affect stamina consumption?](#how-does-characters-load-weight-affect-stamina-consumption)
* [Can I disable the general stamina or sleep mechanics separately?](#can-i-disable-the-general-stamina-or-sleep-mechanics-separately)

***

### I set some parameters in configuration file, but server ignores them

If there is an parse error in configuration file, the server will ignore all parameters from the configuration file and will use the default parameters.

If for some reason server ignores parameters from configuration file - check content of the config file using:

JSON validator: https://jsonlint.com

Just copy contents of the file, paste it into text area and click "Validate JSON" button, the validator will output errors if there are any.

Also be sure to check the server crash report, as the online validator cannot detect parameter type mismatch errors:

    %DayZserverDir%/profiles/crash_*.log

***

### Where can I view the default configuration file?

If you've changed a parameter and want to revert it back without deleting the current configuration file, you can check the current configuration file with default values [here](Default-configuration-file). It gets updated after each modification update.

***

### How to make the impact of weight on stamina consumption more casual or hardcore?

This can be achieved with just one parameter, [StaminaGeneralOptions.WeightOverloadThresholdKg](Description#staminageneraloptionsweightoverloadthresholdkg).

For more details on the influence of the character's load weight on general stamina consumption, as well as the direct impact of this parameter, you can read [here](#how-does-characters-load-weight-affect-stamina-consumption).

***

### How does character's load weight affect stamina consumption?

Percentage of stamina consumed is simply multiplied by the character's load weight multiplier.

For example, if during a certain movement the character's stamina per second consumption value specified in config is -0.15%, and the character's load weight multiplier is 1.7, then the character will spend: -0.15% * 1.7 = -0.255% stamina per second

Player's weight multiplier is determined by the formula:

`WEIGHT_MULTIPLIER = 1 + (CURRENT_WEIGHT_KG/OVERLOAD_THRESHOLD)^3`

Where **CURRENT_WEIGHT_KG** is the character's current load weight, and ^3 means to third power.

As for **OVERLOAD_THRESHOLD**, it is a cornerstone in influencing the impact of weight on the consumption of general stamina. This is the player's weight overload threshold in kilograms, after which the player will start experiencing certain difficulties, i.e., stamina consumption will rapidly and exponentially increase. In simpler terms, the higher the value of this parameter, the easier it will be for the character to run with excess weight. Or the higher the value of the parameter - the more casual the mechanics of how the load weight affects stamina, the lower - the more hardcore it is. The default value is "25" kg and it is the closest to real life in terms of its impact.

This parameter can be adjusted in the configuration through the option [StaminaGeneralOptions.WeightOverloadThresholdKg](Description#staminageneraloptionsweightoverloadthresholdkg). If you don't want to bother with adjusting a multitude of parameters in the configuration to decrease or increase the difficulty of this mod, this parameter is what you need. By default, its value is set to "25" kg.

Please note that regardless of the character's weight `CURRENT_WEIGHT_KG`, the weight multiplier `WEIGHT_MULTIPLIER` cannot exceed the value of _StaminaGeneralOptions.WeightOverloadMultiplierMax_. By default, the value of this parameter is set to 10. This means that regardless of the current load weight of the character, the general stamina consumption will not increase by more than a factor of 10.

***

### Can I disable the general stamina or sleep mechanics separately?

You can do this in the config file, _StaminaGeneralOptions.IsActive => 0_ to disable the general stamina functionality, _StaminaSleepOptions.IsActive => 0_ to disable the sleep feature.

If the sleep stamina functionality is disabled, the sleepiness multiplier for the general stamina will always be "1".

If the functionality of the general stamina is disabled, the lack of sleep loses its meaning, since before that the lack of sleep lowered the regeneration rate of the general stamina.

Therefore, in case of disabling the functionality of the general stamina - lack of sleep imposes the following debuffs:
* Affects the speed of movement depending on the critical or low level of sleep (parameter _StaminaSleepOptions.MovementSpeedReductionWhenLessLowIsActive_ will be forcibly enabled);
* Adds a chance to lose consciousness when the level of sleep is below the critical (parameter _StaminaSleepOptions.LossOfConsciousnessWhenLessCriticalIsActive_ will be forcibly enabled);

***
