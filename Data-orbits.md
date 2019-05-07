## Fixed Orbit
* **type**: fixed
* **ra**: Right ascension, mandatory.
* **ra-units**: Right ascension units, optional, default is **deg**.
* **de**: Declination, mandatory.
* **de-units**: Declination units, optional, default is **deg**.
* **distance**: Distance to the parent origin, mandatory.
* **distance-units**: Distance units, optional, default is **pc**.
* **frame**: Reference frame, optional, default is **J2000Equatorial**. 

## Elliptical orbit

* **type**: elliptical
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
