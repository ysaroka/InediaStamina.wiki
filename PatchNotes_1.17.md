### ☑️ 1) Added support for TerjeMods (Syberia 2.0).
Added compatibility with "TerjeSkills" and "TerjeMedicine" (Syberia 2.0).

As in "Syberia Project", the restrictions of "InediaStamina" are affected only by the strength and athletics skill levels, and no perks have any impact.

The configuration parameters _StaminaGeneralOptions.SyberiaProjectAthleticsImpactFrom/To_, _StaminaGeneralOptions.SyberiaProjectStrengthImpactFrom/To_ and _InediaMovementOptions.SyberiaProjectStrengthImpactFrom/To_ have been removed, their values are now hardcoded in the code and cannot be changed.

### ☑️ *) Fixes:
- The "Cant find variable m_sybstats" issue causing the server crash has been fixed.
- Fixed an issue where the Chinese Simplified language was not activated.
