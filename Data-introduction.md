## Introduction

Cosmonium configuration and data are stored in files using YAML format. Each object is usually described by a YAML dict. To avoid lengthy configuration files, a configuration file can include other configuration files.

An object is created either as a flat dict :

```yaml
orbit:
    type: elliptic
    semi-major-axis: 0.3
    period: 0.3
``` 

Or as a named dict:

```yaml
- planet:
    name: Earth
    radius: 6378.137
```

Both constructions are equivalent.

## Inclusion

Inclusion is done using the **include** keyword, the included YAML file must contain either a single object as a dict or a list of objects.

```yaml
- system:
    name: Sol System
    orbit: kepler:sol-system
    children:
    - include: sun/sun.yaml
    - include: mercury/mercury.yaml
    - include: venus/venus.yaml
    - include: earth/earth.yaml
```

## Reference by name

A limited number of object can be used by other object using their registered name, currently only the following objects support this feature : orbit, rotation, star-surface, height map, surface-category, data-source.

```yaml
- rotation:
    name: unknown
    category: uniform
    type: uniform
    frame: mean-equatorial

- planet:
    rotation: unknown
```

## Units

Several object parameters can use different units to represent them, if the default unit is not adequate, another unit can be specified, usually by adding **-units** to the parameter.

```yaml
rotation:
    type: uniform
    period: 3.9155
    period-units: Hour
```

### Distance

* **km** : Kilometer
* **au** : Astronomical Unit
* **ly** : Light-Year
* **pc** : Parsec

### Time

* **hour**
* **day**
* **year**  : Julian year (365.25 days)

### Angle

* **deg** : Degree
* **hour** : Hour Angle
* **rad** : Radian

## Source attribution

All the textures and object shapes come from third party sources and as such must be properly attributed.
Data attribution are used to know the asset author, the copyright, the license and the source of the asset.

All references have a unique id which can be used where the asset is actually used.

### Parameters

**type**: *attributions*

For each entry :

* **name**: Name of the author of the asset, mandatory.
* **copyright**: Copyright of the asset, optional.
* **license**: License of the asset, optional.
* **url**: URL were the asset was found, or URL of the author, optional.

### Example

```yaml
attributions:
  stooke:
    name: Phil Stooke
    copyright: Stooke, P., Stooke Small Bodies Maps V3.0. MULTI-SA-MULTI-6-STOOKEMAPS-V3.0. NASA Planetary Data System, 2015.
    license: Public Domain
    url: https://sbn.psi.edu/pds/resource/stookemaps.html
```
