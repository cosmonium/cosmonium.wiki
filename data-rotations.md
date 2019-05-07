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

## Elliptical orbit

### Parameters

* **type**: *elliptic*
* **semi-major-axis**: Orbit semi major axis, mandatory, unless pericenter distance is specified.
* **semi-major-axis-units**: Semi major axis units, optional, default **AU**.
* **pericenter-distance**: Distance to the orbit pericenter, optional, unless semi major axis is not specified.
* **pericenter-distance-units**: Pericenter distance units, default **AU**.
* **period**: Orbit period, mandatory, unless radial speed is specified.
* **period-units**: Period units, optional, default is **Year**.
* **radial-speed**: Orbit radial speed, optional, unless period is not specified.
* **eccentricity**: Orbit eccentricity, optional, default is 0. Cannot be equal or greater than 1.
* **inclination**: Orbit plane inclination in degrees, optional, default is 0.
* **ascending-node**: Orbit ascending node in degrees, optional, default is 0.
* **arg-of-periapsis**: Orbit argument of periapsis in degrees, optional, default is 0.
* **long-of-pericenter**: Orbit longitude of pericenter in degrees, optional, default is 0, ignored if argument of periapsis is specified.
* **mean-anomaly**: Orbit mean anomaly in degrees, optional, default is 0.
* **mean-longitude**: Orbit mean longitude in degrees, optional, default is 0, ignored if mean-anomaly is specified.
* **epoch**: Epoch of the orbit parameters, optional, default is **J2000.0**.
* **frame**: Reference frame of the orbit, optional, default is **J2000Ecliptic**.

### Example

```yaml
spacecraft:
    name: ISS
    orbit:
        type: elliptic
        semi-major-axis: 6788
        semi-major-axis-units: Km
        eccentricity: 0.0001380
        epoch: 2458590.049479
        period: 1.545866464
        period-units: Hour
        inclination: 51.6394
        ascending-node: 307.6103
        arg-of-periapsis: 201.3746
        mean-anomaly: 158.7348
        frame: Equatorial
```
