Syntax:
```
e.radar_wait(radar_args, wait_time);
```

Radar an object and waits when it appears if there is not object with corresponding parameters.

**radar_args: RadarArgs**

Radar parameters.

**wait_time: float (default value: nan)**

Maximum wait timeout. If nan, then guess appropriate timeout depending on item category.

**Return value: object**

Return found object.
Returns null if timeout is expired and objects still not found.