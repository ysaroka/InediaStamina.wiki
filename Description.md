# Introduction

Modification page in steam workshop: [InediaStamina](https://steamcommunity.com/sharedfiles/filedetails/?id=2990236173)

Video with description of the modification: [YouTube](https://www.youtube.com/watch?v=0BnwKqong8A)

The modification adds general (aerobic) stamina and sleep mechanics to the game.

The purpose of the modification is to make the character's stamina close to real life.

The vanilla stamina mechanic allows the character to run continuously for hundreds of kilometers without consequences, with the character sprinting most of the way.

In the new modified mechanics, sprinting is a valuable resource that must be used wisely in the right situations.

Short list of what consumes or affects rate of consumption of general stamina:
* Character movement type;
* Slope of terrain;
* Character load weight;
* Climbing, jumping, rolling;
* Stone, planks mining, logging;
* Building;
* Character is hot;
* Character sleep level;

Now in more detail...

# New types of stamina
Character stamina is now divided into 3 types:

### Special stamina, or anaerobic stamina (white bar)
It's the stamina we know as the game's vanilla stamina that has remained unchanged.

### General stamina, or aerobic stamina (orange bar)

Spent slowly, slowly restored.
With the default settings, the following moves will always consume general stamina (per second):
* Sprinting: \-0.7% (this is very costly, can't be used often and therefore sprinting becomes a valuable resource)
* Jogging: \-0.05%
* Crouch Run: \-0.15%

The following moves restore general stamina (per second):
* Walking: \+0.3% \*
* Crouched Walk: \+0.15% \*
* Crawling: \+0.15% \*
* No movement: \+0.3%
* Sitting and lying poses via menu: \+0.5%

\* Walking, crawling or crouching - only if weight does not exceed 50 kg (by default), otherwise it is reduced

You can change _InediaStaminaGeneralOptions.WalkingWeightDebuffBorderKg_ parameter in config.

If player load weight in kg exceeds this border, then when walking, the general stamina will decrease, and if the general stamina level is critical, continuing to move will eventually lead to loss of consciousness.

Climbing, jumping consumes general stamina: \-1% per attempt, light melee attack: \-0.5%, heavy melee attack: \-1.5%.

Stone mining and logging consume general stamina: \-3% per attempt for hard work (wooden logs, large stones) and (\-3% * 0.3) per attempt for light work (firelogs, small stones).

Planks mining consume general stamina: \-15% per attempt when mining from wooden log and \-3% per attempt when mining from pile of wooden planks.

Building consume general stamina: \-3% per attempt (assembly and disassembly).

Slope of terrain also affects the consumption of general stamina. Increases consumption on _InediaStaminaGeneralOptions.OneDegreeOfSlopeUpMultiplierPercent_ percent per one degree up and decreases consumption on _InediaStaminaGeneralOptions.OneDegreeOfSlopeDownMultiplierPercent_ percent per one degree down. Consumption cannot be increased by more than 400% up and decreased by more than 50% down. [Short video](https://www.youtube.com/watch?v=snjy6ojRAfc).

Naturally, the current loading weight of the character affects the rate of consumption of general stamina.

For example, a character with a current loading weight of 0 kg, having spent 90% of general stamina, can jog: 90% / 0.05% = 1800 seconds (half an hour), which, given the jogging speed in the game of 15 km/h, will give us a distance of 7.5 km.

But, if the character has, for example, a load weight of 15 kg, this distance will be reduced to 6.5 km, 20 kg \- 5 km, 25 kg \- 4 km, 30 kg \- 3 km, 40 kg \- 1.5 km.

A plot of jogging distance versus character's current load weight:
![JogDistance-CurrentWeight](https://github.com/ysaroka/InediaStamina/blob/main/JogDistance-CurrentWeight.jpg)

The weight of the character's load does not affect the rate of recovery of general stamina without movement in any way (the exception is stone mining and logging), but it affects the rate of recovery of general stamina when walking, crouching or crawling, and if loading weight exceeds 50 kg, these types of movements start to consume general stamina.

When general stamina falls below 20%, the character receives a small debuff to movement speed, while jogging stops recovering shock, and when sprinting, the character receives a decrease in shock level and at some point may lose consciousness.

When general stamina falls below 5%, the character receives a strong debuff to movement speed, when jogging, he receives a decrease in shock level, and when sprinting, a strong decrease in shock level and may pass out.

### Sleep stamina (blue bar)

Sleep mechanics - not much different from other modifications of this type, but there are some differences and a relationship with general stamina.

To go to sleep - you need to lie down through the in-game menu (button "." => "Poses" => "Lie down") and wait 10 seconds until the character falls asleep, or does not fall asleep, about which a corresponding message with the reason will be displayed.

Sleep is consumed continuously while the character is awake.

The cost depends on the type of movement the character has, as well as other actions they perform, such as fighting, jumping, chopping wood, or mining stone.

There are a number of conditions that reduce the maximum amount of sleep a character can get while sleeping:
* Sleeping outdoors: \-20%
* Sleep in a litle cold (heat comfort <-0.1, heat comfort will be discussed below): \-20%
* Sleep in a little heat (temperature indicator yellow, heat comfort > \+0.2): \-20%
* Daytime sleep: \-20%
* Sleeping in wet clothes: \-20%

That is, for example, if the character's current sleep level is 90%, then he will refuse to sleep during the day, but if the current sleep level is 70%, he will sleep during the day, but only up to 80% and if there are no other conditions that prevent him from doing this.

There are also several types of conditions that fix the level of maximum sleep at 10% and do not allow you to get more sleep regardless of other conditions:
* Sleep in extreme cold (temperature indicator blue, heat comfort < \-0.3)
* Sleeping in intense heat (temperature indicator red, heat comfort > \+0.5)

A few words about the character's heat comfort level. This is a vanilla indicator of the character in the game, the changes of which we can partially track by the thermometer icon.

It varies from \-0.9 to \+0.9 depending on how warm or cold the character feels.

With default server settings, this corresponds to:
* \<= \-0.5% - very cold, temperature icon blue
* \<= \-0.3 - cold, cyan temperature icon
* \>= \+0.2 - hot, temperature icon yellow
* \>= \+0.5 - very hot, temperature icon is red

Bonfires do not affect the sleep of the character in any way, only the level of thermal comfort, i.e. if the character is dressed and warm and comfortable, then he can sleep well without a fire, but on cold nights it will not be easy to achieve a thermal comfort level above "-0.1", so it is unlikely to do without a bonfire.

Lack of sleep will never kill a character or render him unconscious, however, it imposes certain debuffs:

If the sleep level is below 50%, then the character begins to receive a debuff to the speed of regeneration of general stamina (only regeneration, does not affect the speed of consumption).

A graph of general stamina recovery multiplier versus current sleep state in percent:
![GeneralStaminaRecoveryMultiplier-SleepStatePercent](https://github.com/ysaroka/InediaStamina/blob/main/GeneralStaminaRecoveryMultiplier-SleepStatePercent.jpg)

In a nutshell - a strong drop in the rate of regeneration of general stamina begins somewhere below 15% sleep, at 5% sleep - the restoration of general stamina is completely disabled, about which a warning is issued in the game. Thus, sleep deprivation may not kill you, but it will create big problems with movement, especially over long distances.

Naturally, the character will start to yawn when the sleep level decreases.

# Epinephrine

Epinephrine slows down rate of consumption of general stamina and sleep stamina.

You can change multipliers in configuration file, parameters _StaminaGeneralOptions.EpinephrineMultiplier_ and _StaminaSleepOptions.EpinephrineMultiplier_. Default is 0.2. This means that when consuming general stamina while running \-0.15% per second, under the effect of epinephrine it will decrease to \-0.15 \* 0.2 = -0.03%

# Morphine

Morphine increase rate of consumption of sleep stamina and does not affect general stamina.

You can change multipliers in configuration file, parameters _StaminaSleepOptions.MorphineMultiplier_ and _StaminaGeneralOptions.MorphineMultiplier_. For sleep default is 50. This means that when consuming sleep stamina while running \-0.005% per second, under the effect of morphine it will increase to \-0.005 \* 50 = -0.25%

# Heat

When player heat comfort level is above 0.2 (temperature icon is yellow), the general stamina consumption increases.

You can change multiplier in configuration file, parameter _StaminaGeneralOptions.HeatMultiplier_. It defaults to 2. This means that when consuming general stamina while running \-0.15% per second, under the heat-effect it will increase to \-0.15 \* 2 = -0.3%

# Stimulants

There are certain items in the game (stimulants) that increase or decrease the level of general stamina and sleep.

Stimulants are configured in the configuration file, parameter _StaminaStimulants_.

The default is:
* Nota Cola: +20% general Stamina, +10% sleep
* Pipsi Cola: +20% general stamina, +10% sleep

Example:

    "StaminaStimulants": [
        {

            "ItemClass": "SodaCan_Cola",
            "StaminaGeneralIncreasePercent": 20.0,
            "StaminaSleepIncreasePercent": 10.0
        },
        {
            "ItemClass": "SodaCan_Pipsi",
            "StaminaGeneralIncreasePercent": 20.0,
            "StaminaSleepIncreasePercent": 10.0
        }
    ]

The _StaminaStimulants.\*IncreasePercent_ parameters can take both positive and negative values, so the impact effects can be flexibly configured.

You also need to remember that for pills percentage is set for the stack, for vanilla pills - the stack is **12**.

That is, if you need one tablet to reduce sleep by **5%**, you need to set _StaminaStimulants.StaminaSleepIncreasePercent_ = **-60%** (i.e. \-5% \* 12)

# Comfortable places

This is places where general stamina or sleep is restored faster (or slower, configurable).

Places are configured in the configuration file, parameter _ComfortablePlaces_.

By default - only two tents are set, large and medium:

    "Comfortable Places": [
        {
            "ItemClass": "MediumTentClutterCutter",
            "StaminaSleepMultiplier": 2.0,
            "StaminaGeneralMultiplier": 1.0
        },
        {
            "ItemClass": "LargeTentClutterCutter",
            "StaminaSleepMultiplier": 2.0,
            "StaminaGeneralMultiplier": 1.0
        }
    ]

Multiplier - is the value by which the current regeneration value will be multiplied when player is near an object.

# Disabling the mechanics of general stamina or sleep separately

You can do this in the config file, _StaminaGeneralOptions.IsActive => 0_ to disable the general stamina functionality, _StaminaSleepOptions.IsActive => 0_ to disable the sleep feature.

If the sleep stamina functionality is disabled, the sleepiness multiplier for the general stamina will always be "1".

If the functionality of the general stamina is disabled, the lack of sleep loses its meaning, since before that the lack of sleep lowered the regeneration rate of the general stamina.

Therefore, in case of disabling the functionality of the general stamina - lack of sleep imposes the following debuffs:
* Affects the speed of movement depending on the critical or low level of sleep
* Adds a chance to lose consciousness when the level of sleep is below the critical

# Admin commands

Some admin commands to make it easier to test mod on your server.
* \setgs \<valuePercent\> - set current player general stamina to \<valuePercent\>
* \setss \<valuePercent\> - set current player sleep stamina to \<valuePercent\>
* \setplayergs \<playerName\> \<valuePercent\> - set general stamina for the specified player to \<valuePercent\>
* \setplayerss \<playerName\> \<valuePercent\> - set sleep stamina for the specified player to \<valuePercent\>

All commands work only for admin. Admin SteamID is set in config file, parameter _adminSteamId_. Server restart is required.

# Configuration file

You can change all the above parameters, including adding your own stimulants, comfortable places etc. in the configuration file (file will be created after first player joins on the server):

`%DayZserverDir%/profiles/Inedia/InediaStaminaConfig.json`

If for some reason the server ignores the parameters from the configuration file - check the server crash reports, there may be errors in the json file:
`%DayZserverDir%/profiles/crash_*.log`

# Special versions for other modifications

* Modification that correctly working with Syberia Project: [InediaStaminaSyberia](https://steamcommunity.com/sharedfiles/filedetails/?id=2992179239)

# Reporting bugs

You can do it [here](https://github.com/ysaroka/InediaStamina/issues) by creating a issue.

Or report to e-mail: [inedia49@gmail.com](mailto:inedia49@gmail.com)

# Support the author

[boosty.to](https://boosty.to/johnkind/donate)

[![support the author](https://github.com/ysaroka/InediaStamina/blob/main/johnkind-donate.png)](https://boosty.to/johnkind/donate)

# You can use this mod on your server, but repack and re-uploading is not allowed.

Copyright [johnkind](https://steamcommunity.com/id/johnkind/). This item is not authorized for posting on Steam, except under the Steam account [johnkind](https://steamcommunity.com/id/johnkind/).

-----------------------------------------------------------
    Steam description InediaStamina
-----------------------------------------------------------
This mod has version for Syberia Project: [url=https://steamcommunity.com/sharedfiles/filedetails/?id=2992179239]InediaStaminaSyberia[/url]

Don't report bugs in the comments, I won't be able to read it because I didn't find the ability to subscribe to comments in steam.
To report bugs - see section "Suggestions and reporting bugs".

[h1]Introduction[/h1]
    The modification adds general (aerobic) stamina and sleep mechanics to the game.

    The purpose of the modification is to make the character's stamina close to real life.
    The vanilla stamina mechanic allows the character to run continuously for hundreds of kilometers without consequences, with the character sprinting most of the way.
    In the new modified mechanics, sprinting is a valuable resource that must be used wisely in the right situations.

    Short list of what consumes or affects rate of consumption of general stamina:
    * Character movement type;
    * Slope of terrain;
    * Character load weight;
    * Climbing, jumping, rolling;
    * Stone, planks mining, logging;
    * Building;
    * Character is hot;
    * Character sleep level;

    Description in steam has limitations, so a very detailed description of the mod can be found on wiki page in github:
    [url=https://github.com/ysaroka/InediaStamina/wiki/Description]InediaStamina Wiki[/url]

[h1]New types of stamina[/h1]
    Character stamina is now divided into 3 types:

[h1]Special stamina, or anaerobic stamina (white bar)[/h1]
    It's the stamina we know as the game's vanilla stamina that has remained unchanged.

[h1]General stamina, or aerobic stamina (orange bar)[/h1]
    Spent slowly, slowly restored.
    The rate of consumption depends on the player current loading weight, sleep state, and other factors.

    Current character loading weight affects the rate of consumption of general stamina.
    For example, a character with a current loading weight of 0 kg, having spent 90% of general stamina, can jog: 90% / 0.05% = 1800 seconds (half an hour), which, given the jogging speed in the game of 15 km/h, will give us a distance of 7.5 km.

    But, if the character has, for example, a load weight of 15 kg, this distance will be reduced to 6.5 km, 20 kg - 5 km, 25 kg - 4 km, 30 kg - 3 km, 40 kg - 1.5 km. A plot of jogging distance versus character's current load weight can be seen in the attached images to the mod.

    Slope of terrain also affects the consumption of general stamina.

[h1]Sleep stamina (blue bar)[/h1]
    Sleep mechanics - not much different from other modifications of this type, but there are some differences and a relationship with general stamina.
    Sleep is consumed continuously while the character is awake.
    To go to sleep - you need to lie down through the in-game menu (button "." => "Poses" => "Lie down") and wait 10 seconds until the character falls asleep, or does not fall asleep, about which a corresponding message with the reason will be displayed.

    Lack of sleep will never kill a character or render him unconscious, however, it imposes certain debuffs:
        If the sleep level is below 50%, then the character begins to receive a debuff to the speed of regeneration of general stamina (only regeneration, does not affect the speed of consumption). A graph of the ratio of sleepiness coefficient and the current percentage of sleep can be viewed in the images attached to the mod. In a nutshell - a strong drop in the rate of regeneration of general stamina begins somewhere below 15% sleep, at 5% sleep - the restoration of general stamina is completely disabled, about which a warning is issued in the game. Thus, sleep deprivation may not kill you, but it will create big problems with movement, especially over long distances.
    Naturally, the character will start to yawn when the sleep level decreases.

    There are a number of conditions that reduce the maximum amount of sleep a character can get while sleeping:
        - Sleeping outdoors: -20%
        - Sleep in a litle cold: -20%
        - Sleep in a little heat: -20%
        - Daytime sleep: -20%
        - Sleeping in wet clothes: -20%

[h1]Stimulants[/h1]
There are certain items in the game (stimulants) that increase or decrease the level of general stamina and sleep.
Stimulants are configured in the configuration file, parameter [b]StaminaStimulants[/b].
The default is:
- Nota Cola: +20% general Stamina, +10% sleep
- Pipsi Cola: +20% general stamina, +10% sleep

[h1]Comfortable places[/h1]
This is places where general stamina or sleep is restored faster (or slower, configurable).
Places are configured in the configuration file, parameter [b]ComfortablePlaces[/b].

[h1]Disabling the mechanics of general stamina or sleep separately[/h1]
You can do this in the config file, [b]StaminaGeneralOptions.IsActive => 0[/b] to disable the general stamina functionality, [b]StaminaSleepOptions.IsActive => 0[/b] to disable the sleep feature.

If the sleep stamina functionality is disabled, the sleepiness multiplier for the general stamina will always be "1".

If the functionality of the general stamina is disabled, the lack of sleep loses its meaning, since before that the lack of sleep lowered the regeneration rate of the general stamina.

Therefore, in case of disabling the functionality of the general stamina - lack of sleep imposes the following debuffs:
- Affects the speed of movement depending on the critical or low level of sleep
- Adds a chance to lose consciousness when the level of sleep is below the critical

[h1]Admin commands[/h1]
Some admin commands to make it easier to test mod on your server.
- \setgs <valuePercent> - set current player general stamina to <valuePercent>
- \setss <valuePercent> - set current player sleep stamina to <valuePercent>
- \setplayergs <playerName> <valuePercent> - set general stamina for the specified player to <valuePercent>
- \setplayerss <playerName> <valuePercent> - set sleep stamina for the specified player to <valuePercent>

All commands work only for admin. Admin SteamID is set in config file, parameter [b]adminSteamId[/b]. Server restart is required.

[h1]Configuration file[/h1]
You can change all the above parameters, including adding your own stimulants, comfortable places etc. in the configuration file (file will be created [b]after first player joins[/b] on the server):
[b]%DayZserverDir%/profiles/Inedia/InediaStaminaConfig.json[/b]
If for some reason the server ignores the parameters from the configuration file - check the server crash reports, there may be errors in the json file:
%DayZserverDir%/profiles/crash_*.log

[h1]Suggestions and reporting bugs[/h1]
You can do it [url=https://github.com/ysaroka/InediaStamina/issues]here[/url] by creating a issue.
Or report to e-mail: inedia49@gmail.com

[h1]Support the author[/h1]
You can do it [url=https://github.com/ysaroka/InediaStamina/wiki/Description#support-the-author]here[/url].

[h1]You can use this mod on your server, but repack and re-uploading is not allowed.[/h1]

Copyright [url=https://steamcommunity.com/id/johnkind/]johnkind[/url]. This item is not authorized for posting on Steam, except under the Steam account [url=https://steamcommunity.com/id/johnkind/]johnkind[/url].