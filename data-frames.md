## Reference frames

Reference frames are used to transform position and orientation of bodies into the global reference frame of Cosmonium.

### J2000 Ecliptic

Ecliptic reference plane at J2000.0 epoch. The frame center is the parent of the body.

* **type** : *J2000Ecliptic*

### J2000 Equatorial

Earth equatorial reference plane at J2000.0 epoch. The frame center is the parent of the body.
 
* **type** : *J2000Equatorial*

### Mean equatorial

Mean equatorial reference frame of the parent of the body.

* **type** : *mean-equatorial*

### Fixed

Synchronous reference frame of the parent of the body.

* **type** : *fixed*

### Surface

Fixed reference frame located on the surface of the parent of the body.

* **type** : *surface*
* **long** : Longitude on the surface
* **long-units** : Units of the longitude parameters, optional, default is Deg
* **lat** : Latitude on the surface
* **lat-units** : Units of the latitude parameters, optional, default is Deg

