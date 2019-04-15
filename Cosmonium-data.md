Cosmonium configuration and data are stored in files using YAML format.

# Introduction 

# Data

## Systems

### system

* **name**: list of names of the system,  mandatory. 
* **orbit**: orbit of the system, mandatory. 
* **rotation**: rotation of the system,  mandatory. 
* **children**: list of the children of the system. The first child is the primary body of the system,  mandatory. 

### barycenter

Identical to system,  except there is no primary object. 

## Bodies 

### star

* **name**: list of names of the star,  mandatory. 
* **orbit**: orbit of the star, mandatory. 
* **rotation**: rotation of the star,  mandatory.
* **radius**: radius of the star, optional, in kilometers.
* **temperature**: temperature in Kelvin of the surface of the star, optional.
* **magnitude**: absolute magnitude of the star, mandatory.
* **spectral-type**: spectral type of the star,  mandatory. 

## Reflective bodies 

### reflective|planet|moon|dwarfplanet|dwarfmoon|asteroid|comet|spacecraft

* **name**: list of names of the star,  mandatory. 
* **body-class**: Body category, optional, unless 'reflective' class has been used.
* **radius**: radius of the body, mandatory, in kilometers.
* **diameter**: diameter of the body, optional, in kilometers, ignored if radius is specified.
* **axes**: Three axes diameter of the body, optional, in kilometers, ignored if radius or diameter is specified.
* **ellipticity** : Oblateness of the body, optional, default value is 0, ignored if axes is specified.
* **orbit**: orbit of the star, mandatory. 
* **rotation**: rotation of the star,  mandatory.
* **albedo** : Geometric albedo of the body, optional, default value is 0.5.
* **point-color** : Color of the body when seen as point source, optional, default value is [1, 1, 1].
* **surfaces** : List of the surfaces of the body, mandatory.
* **atmosphere**: Atmosphere of the body, optional.
* **clouds** : Clouds of the body, if any.
* **rings** : Rings of the body, if any.

## Common 

### Units

#### Distance

* **km** : Kilometer
* **au** : Astronomical unit
* **ly** : Light-year
* **pc** : parsec

#### Time

* **hour**
* **day**
* **year**  : Julian year (365.25 days)

#### Angle

* **deg** : degree
* **hour** : hour angle
* **rad** : radian

### Surfaces 

#### surface

* **name**: Name of the surface, optional.
* **category**: Category of the surface, optional.
* **resolution**: Resolution of the surface texture, optional.
* **source**: Source of the surface assets, optional.
* **shape**: Shape of the surface, optional.
* **heightmap**: Heightmap of the surface, optional.
* **appearance**: Appearance of the surface, optional.
* **lighting-model**: Lighting model of the surface, optional.
* **control**: Heightmap based appearance control, optional.

#### shape


##### Static shape

###### sphere

No parameters

###### icosphere

* **subdivisions** : Number of subdivisions, optional, default is 3.

##### Patched shape

No parameters

###### patched-sphere

No parameters

###### cube-sphere

No parameters
 
###### sqrt-sphere

No parameters

##### mesh

* **model**: Path to the mesh model, mandatory.
* **create-uv**: Generate cylindrical mapping UV map, optional, default is **false**.

#### appearance

todo

#### heightmap

todo

##### lighting-model

todo

#### control

todo

### Orbits

#### fixed

* **ra**: Right ascension, mandatory.
* **ra-units**: Right ascension units, optional, default is **deg**.
* **decl**: Declination, mandatory.
* **decl-units**: Declination units, optional, default is **deg**.
* **distance**: Distance to the parent origin, mandatory.
* **distance-units**: Distance units, optional, default is **pc**.
* **frame**: Reference frame, optional, default is **J2000Equatorial**. 

#### elliptical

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

### Rotations

### Reference frames

* **J2000Ecliptic** : Ecliptic reference plane at J2000.0 epoch
* **J2000Equatorial** : Earth equatorial reference plane at J2000.0 epoch
* **equatorial** : Mean equatorial reference plane of the parent's body.

## Procedural

### Noise 

### Detailed map

### Color map