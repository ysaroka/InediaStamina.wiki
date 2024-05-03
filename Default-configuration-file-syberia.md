# InediaStaminaSyberiaConfig.json
    {
        "ShowStaminaWidgetInVehicle": 1,
        "AllowOpenInventoryWhileResting": 1,
        "StaminaGeneralOptions": {
            "IsActive": 1,
            "RespawnValuePercent": 100.0,
            "WeightOverloadThresholdKg": 25.0,
            "WeightOverloadMultiplierMax": 10.0,
            "CostPerSecondRestPercent": 0.6000000238418579,
            "CostPerSecondNoMovementPercent": 0.30000001192092898,
            "CostPerSecondNormalWalkingPercent": 0.30000001192092898,
            "CostPerSecondCrouchWalkingPercent": 0.15000000596046449,
            "CostPerSecondProneWalkingPercent": 0.15000000596046449,
            "CostPerSecondJogPercent": -0.05000000074505806,
            "CostPerSecondCrouchSprintPercent": -0.15000000596046449,
            "CostPerSecondSprintPercent": -0.5,
            "CostPerRollPercent": -0.5,
            "CostPerJumpPercent": -1.0,
            "CostPerVaultPercent": -1.0,
            "CostPerClimbPercent": -2.0,
            "CostPerMeleeAttackPercent": -0.30000001192092898,
            "CostPerPushCarApplyForcePercent": -0.05000000074505806,
            "CostPerMinePercent": -3.0,
            "CostPerMinePlanksFromPileOfWoodenPlanksPercent": -3.0,
            "CostPerMinePlanksFromWoodenLogPercent": -15.0,
            "CostPerBuildPercent": -3.0,
            "WalkingWeightDebuffBorderKg": 50.0,
            "MovementRestrictionWeightLimitKg": 100.0,
            "OneDegreeOfSlopeUpMultiplierPercent": 10.0,
            "OneDegreeOfSlopeDownMultiplierPercent": 5.0,
            "SurfaceRoadMultiplier": 0.8999999761581421,
            "SurfaceGrassMultiplier": 1.0,
            "SurfaceGrassTallMultiplier": 1.100000023841858,
            "SurfaceForestMultiplier": 1.100000023841858,
            "SurfaceStoneMultiplier": 1.0,
            "SurfaceSandMultiplier": 1.5,
            "SurfaceWaterMultiplier": 2.0,
            "AMSEnergyPillsMultiplier": 0.5,
            "HeatMultiplier": 2.0,
            "ShockPerSecondJogCritical": -1.0,
            "ShockPerSecondSprintCritical": -4.0,
            "ShockPerSecondJogLow": 0.0,
            "ShockPerSecondSprintLow": -2.0,
            "TremorLevelAtCritical": 1.0,
            "TremorLevelAtLow": 0.30000001192092898,
            "CriticalThresholdPercent": 5.0,
            "LowThresholdPercent": 20.0,
            "SyberiaAthleticsSkillImpactBeginPercent": 100.0,
            "SyberiaAthleticsSkillImpactPercent": 20.0,
            "SyberiaStrengthSkillImpactBeginPercent": 100.0,
            "SyberiaStrengthSkillImpactPercent": 0.0
        },
        "StaminaSleepOptions": {
            "CriticalThresholdPercent": 5.0,
            "LowThresholdPercent": 20.0,
            "SleepinessThresholdPercent": 50.0
        },
        "StaminaStimulants": [
            {
                "ItemClass": "SodaCan_Cola",
                "StaminaGeneralIncreasePercent": 20.0,
                "StaminaSleepIncreasePercent": 0.0
            },
            {
                "ItemClass": "SodaCan_Pipsi",
                "StaminaGeneralIncreasePercent": 20.0,
                "StaminaSleepIncreasePercent": 0.0
            }
        ],
        "StaminaLiquidStimulants": [
            {
                "LiquidId": 2048,
                "StaminaGeneralIncreasePerLiterPercent": 100.0,
                "StaminaSleepIncreasePerLiterPercent": -50.0
            }
        ],
        "ComfortablePlaces": [
            {
                "ItemClass": "MediumTentClutterCutter",
                "StaminaGeneralMultiplier": 1.0,
                "StaminaSleepMultiplier": 2.0
            },
            {
                "ItemClass": "LargeTentClutterCutter",
                "StaminaGeneralMultiplier": 1.0,
                "StaminaSleepMultiplier": 2.0
            }
        ],
        "Clothes": [
            {
                "ItemClass": "RadarCap_ColorBase",
                "StaminaGeneralMultiplier": 1.0,
                "StaminaSleepMultiplier": 1.0
            }
        ],
        "HumanPoweredVehicles": [
            {
                "ItemClass": "Bicycle_Base",
                "StaminaGeneralCostPerSecondPercent": -0.10000000149011612,
                "StaminaGeneralCostPerSecondAccelerationPercent": -0.5
            }
        ]
    }
