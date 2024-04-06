

NOTE: implementation is based on `EEC.CustomAbility.EMP` in `EEC`.

https://github.com/GTFO-Modding/ExtraEnemyCustomization/tree/master/ExtraEnemyCustomization/CustomAbilities/EMP

***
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