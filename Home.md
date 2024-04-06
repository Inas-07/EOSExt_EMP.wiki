

NOTE: implementation is based on `EEC.CustomAbility.EMP` in `EEC`.

https://github.com/GTFO-Modding/ExtraEnemyCustomization/tree/master/ExtraEnemyCustomization/CustomAbilities/EMP

***
# Predefined EMP event

## EMP Instant Shock

Perform an instant EMP shock (like the one in EEC).

All EMP-able targets will be EMP-ed if being in the specified range.

From version 1.1.0 on, EMP shock disables map.

```
{
  "Trigger": 0,
  "Type": 300, // EMP Instant Shock
  "Delay": 0.0, 

  "Position": { // world position of this EMP shock
    "x": 0.0,
    "y": 0.0,
    "z": 0.0
  },

  "FogTransitionDuration": 16.0, // range of this EMP shock

  "Duration": 16.0 // EMP effect duration 
},
```

## Toggle Persistent EMP state

Turn on/off pEMP.

```
{
  "Trigger": 0,
  "Type": 301, // Toggle pEMP state
  "Count": 0, // pEMPIndex
  "Enabled": true, // enable / disable this pEMP
  "Delay": 0.0 
},
```

# Template with detailed explanation
```
{
  "MainLevelLayout": 0,   

  // Persistent EMP: define constantly EMP-ed region.
  // pEMP's initial state is 'Disabled', 
  // meaning that you'll have to activate it later, by predefined warden events.
  "Definitions": [
    {
      // non-negative pEMPIndex
      "pEMPIndex": 0, 
      
      // World position of this pEMP,
      // origin coordinate of this pEMP sphere.
      "Position": { 
        "x": 255.9319,
        "y": 0.1161,
        "z": 382.1424
      },

      // Radius of this pEMP sphere
      "Range": 32.0,

      // When player is in the pEMP sphere,
      // EMP the following items 
      "ItemToDisable": {
        "BioTracker": true, // If true, BioTracker will be unavailable.
        "PlayerHUD": true, // If true, player will not be able to see his/her HP, AMMO, stamina, etc...
        "PlayerFlashLight": true, // If true, player's flashlight will be turned off.
        "EnvLight": true, // If true, all environment lights (LG_Light) in this pEMP sphere will be turned off.
        "GunSight": true, // If true, Gear sight will be disabled (will disable thermal sight as well)
        "Sentry": true, // If true, sentry will be undeployable, deployed sentry will be turned offline.
        "Map": true, // If true, map will be disabled.
      }
    }
  ]
}
```