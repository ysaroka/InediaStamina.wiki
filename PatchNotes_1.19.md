### ☑️ 1) Fixes to the shock damage logic when stamina is low.
- Fixed an issue where the mod inflicted excessive shock damage when used alongside other mods that affect periodic shock damage, causing the character to lose consciousness extremely quickly when stamina was low. The intended behavior is for the character to be able to keep running for at least another `60` seconds after starting to take shock damage.
- Changed the logic for displaying the unconsciousness warning when continuing to move. The warning is now triggered not when shock damage starts being applied, but approximately `~10` seconds before the character loses consciousness, giving the player time to understand when they need to stop without being misled by the warning appearing at the beginning of shock damage, when unconsciousness is still a long way off.
- The shock damage values (_StaminaGeneralOptions.ShockPerSecond*_ parameters) have been slightly rebalanced (shock damage has been reduced). These values will need to be changed `manually` in configs that have `already been generated`:
```json
{
    ...
    "StaminaGeneralOptions": {
        ...
        "ShockPerSecondJogCritical": -0.5,
        "ShockPerSecondSprintCritical": -2.0,
        "ShockPerSecondSprintLow": -1.0,
        ...
    },
    ...
}
```

### ☑️ 2) InediaMovement: The character's collision logic with bushes has been updated.
- The character should no longer slow down when colliding with `small` bushes (at least, I’ve tried to make it work that way, but it still needs to be thoroughly tested).
- Improved character slowdown caused by various non-bush plants (spruce trees and other trees).
- The character's collision box has been slightly reduced, allowing the character to move a bit further into a bush before slowing down. In other words, lightly brushing against the outer branches of a bush will no longer cause the character to slow down.

The _InediaMovementOptions.BushClasses_ parameter has been removed, as it didn't serve much purpose (the same objects in the game could have different sizes).

### ☑️ *) Fixes:
- `DayZ 1.30`: In the paths to JSON configuration files in the scripts, backslashes have been replaced with forward slashes (just in case, as there is a suspicion that they might cause issues on some hosting platforms).

---

You can always check what has changed in the [Default configuration file](Default-configuration-file), which is updated after each modification update. You can also view the configuration file DIFF between the latest versions [here](https://www.diffchecker.com/qeqeVkyJ/).
