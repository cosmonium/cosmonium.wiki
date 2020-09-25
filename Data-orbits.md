The orbit object defines the displacement (or the absence of displacement) of a body around its parent. Currently only fixed position orbit and keplerian orbits are supported.

## Fixed Orbit

A fixed orbit is used to place a body at a fixed position relative to the reference frame, this is mainly used to place fixed stars and systems.

There are two ways to specify a fixed orbit, spherical coordinates or rectangular coordinates.

### Spherical coordinates parameters

* **type**: *fixed*
* **ra**: The right ascension of the object relative to the reference frame, mandatory.
* **ra-units**: Right ascension units, optional, default is **deg**.
* **de**: The declination of the object relative to the reference frame, mandatory.
* **de-units**: Declination units, optional, default is **deg**.
* **distance**: Distance to the reference frame origin, mandatory.
* **distance-units**: Distance units, optional, default is **pc**.
* **frame**: Reference frame, optional, default is **J2000Equatorial**. 

### Rectangular coordinates parameters

* **type**: *fixed*
* **position**: The position of the object relative to the reference frame, mandatory.
* **global**: The position is to be stored in the global part of the position object, optional, default value is **true**.
* **frame**: Reference frame, optional, default is **J2000Ecliptic**. 

### Example

Spherical coordinates :

```yaml
- star:
    name: [Polaris, ALF UMi, 1 UMi, HR 424, ADS 1477 AB, HIP 11767, HD 8890, SAO 308]
    orbit:
        type: fixed
        ra: 37.9461
        de: 89.2641
        distance: 132.626
        distance-units: pc
```

Rectangular coordinates :

```yaml
  - star:
      name: ["ADS 102 A", "WDS J00093+7943A", "CCDM J00093+7943A"]
      orbit:
          type: fixed
          global: False
          position: [1.21673e+09, 8.14004e+08, -6.01314e+08]
      magnitude: 1.00404
      spectral-type: 'A6IV'
```

## Global fixed orbit

A global fixed orbit is used to place a body at a fixed position relative to the reference frame, this is mainly used to place fixed stars and systems.

### Parameters

* **type**: *global*
* **position**: The position of the object relative to the reference frame, mandatory.
* **position-units**: The units of the position, optional, default value is **pc**.
* **frame**: Reference frame, optional, default is **J2000Ecliptic**. 

### Example

```yaml
- orbit:
    type: global
    category: manual
    position: [0, 0, 0]
    frame: J2000Ecliptic
```

## Elliptical orbit

Elliptical orbit are simple keplerian orbits

### Parameters

* **type**: *elliptic*
* **semi-major-axis**: Orbit semi major axis, mandatory, unless pericenter distance is specified.
* **semi-major-axis-units**: Semi major axis units, optional, default **AU**.
* **pericenter-distance**: Distance to the orbit pericenter, optional, unless semi major axis is not specified.
* **pericenter-distance-units**: Pericenter distance units, default **AU**.
* **period**: Orbit period, mandatory, unless radial speed is specified.
* **period-units**: Period units, optional, default is **Year**.
* **eccentricity**: Orbit eccentricity, optional, default is 0. Cannot be equal or greater than 1.
* **inclination**: Orbit plane inclination in degrees, optional, default is 0.
* **ascending-node**: Orbit ascending node in degrees, optional, default is 0.
* **arg-of-periapsis**: Orbit argument of periapsis in degrees, optional, default is 0.
* **long-of-pericenter**: Orbit longitude of pericenter in degrees, optional, default is 0, ignored if argument of periapsis is specified.
* **mean-anomaly**: Orbit mean anomaly in degrees, optional, default is 0.
* **time-of-perihelion**: Time of perihelion in julian days, optional, default is 0.
* **mean-longitude**: Orbit mean longitude in degrees, optional, default is 0, ignored if mean-anomaly is specified.
* **epoch**: Epoch of the orbit parameters in julian days, optional, default is **J2000.0**.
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
        frame: mean-quatorial
```
