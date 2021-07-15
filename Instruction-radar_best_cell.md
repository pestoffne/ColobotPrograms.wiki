Syntax:
```
e.radar_best_cell(angle, focus, min, max);
```

Radar most charged PowerCell or NuclearCell in the specified place.

**angle: int (default value: 0)**

Direction that the radar is facing, in degrees.
```
  0 -> radar is facing straight ahead
-90 -> radar is facing a quarter turn right
 90 -> radar is facing a quarter turn left
```

**focus: int (default value: 360)**

Opening angle of the radar, in degrees. 


**min: int (default value: 0)**

Minimum search distance.

**max: int (default value: 1024)**

Maximum search distance.

**Return value: object**

Found object.
