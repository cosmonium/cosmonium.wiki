The rotation object defines the rotation axis and rotation (or the absence of rotation) of the body around this axis. Currently only fixed rotation and uniform rotations are supported.

## Fixed rotation

A fixed orbit is used to orient a body relative to the reference frame, this is mainly used to orient non rotating bodies.

### Parameters

* **type**: *fixed*
* **axis**: Rotation axis, three components vector, optional, default value is the Up() vector
* **angle**: Rotation angle around the defined axis in degrees.

### Example

```yaml
    rotation:
        type: fixed
        axis: [0.4372, -0.7548, -0.4891]
        angle: 99.6995
```

## Uniform rotatiopn

### Parameters

* **type**: *uniform*
* **synchronous**: *true* if the rotation is synchronous (tidally locked) with the parent of the body, optional, default value is *false*.
* **period**: Rotation period, mandatory, unless radial speed or synchronous is specified.
* **period-units**: Period units, optional, default is **Year**.
* **radial-speed**: Rotation radial speed, optional, unless period and not synchronous are not specified.
* **ra**: Rotation axis right ascension in degrees, optional unless inclination is not specified, default is 0.
* **de**: Rotation axis declination in degrees, optional, default is 0.
* **inclination**: Rotation plane inclination in degrees, optional, ignored if right ascension is specified, default is 0.
* **ascending-node**: Rotation ascending node in degrees, optional, ignored if right ascension is specified, default is 0.
* **median**: Rotation prime meridian angle in degrees, optional, default is 0.
* **epoch**: Epoch of the rotation parameters, optional, default is **J2000.0**.
* **frame**: Reference frame of the rotation, optional, default is **J2000Ecliptic**.

### Example

```yaml
spacecraft:
    name: ISS
    rotation:
        type: uniform
        synchronous: true
        inclination: 51.6394
        ascending-node: 307.6103
        frame: Equatorial
```