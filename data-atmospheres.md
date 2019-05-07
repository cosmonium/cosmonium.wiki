The atmosphere object is used to create the atmosphere layer of the body but also to configure the scattering of light on the various layers of the body.
Currently only 2 type of atmosphere are supported : oneil and celestia.

## O'Neil Atmosphere

O'Neil atmosphere is the direct implementation of the atmospheric scattering from Sean O'Neil.

### Parameters

* **type**: *oneil*
* **shape**: Shape of the atmospheric layer, optional, default is *icosphere* with subdivisions set to 5.
* **mie**: Mie coefficient, optional, default value is 0.0015
* **g**: Mie phase asymmetry, optional, default value is -0.99
* **rayleigh**: Rayleigh coefficient, optional, default value is 0.0025
* **power**: Sun power, optional, default value is 15.0
* **wavelength**: Wavelength of the sun illumination (3 components), optional, default value is [0.650, 0.570, 0.465]

### Example

```yaml
- planet:
    name: Earth
    radius: 6378.137
    ...
    atmosphere: oneil
```

## Celestia atmosphere

Yaml parser not implemented yet