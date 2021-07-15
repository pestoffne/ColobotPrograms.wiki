Syntax:
```
e.radar_item(radar_args, radar_ground, radar_slots, radar_loads);
```

**radar_args: RadarArgs**

Radar arguments.

**radar_ground: bool (default value: true)**

A flag that determines whether an object placed on the ground should be returned.

**radar_slots: bool (default value: true)**

A flag that determines whether an object inserted into slot should be returned.

**radar_loads: bool (default value: false)**

A flag that determines whether an grabbed object should be returned.

**Return value: object**

Found object.