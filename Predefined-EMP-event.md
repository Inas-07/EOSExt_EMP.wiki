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

