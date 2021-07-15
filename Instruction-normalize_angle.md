# Instruction normalize_angle

Syntax:

```
normalize_angle(angle);
```

Normalizes angle to range from -180 to 180. This function is needed to make the shortest turn. 

**angle: float**

Angle in degrees. Any number.

**Return value: float**

Angle in degrees in range from -180 to 180.

Examples:
* 179 ==> 179
* 181 ==> -179
* -179 ==> -179
* 360 * -11 + 30 = -3930 ==> 30
* 360 * 4 + 30 = 1470 ==> 30