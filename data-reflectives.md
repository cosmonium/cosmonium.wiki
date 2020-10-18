Reflective bodies are all the other bodies you can find in a stellar system, by definition they do not emit light.

Currently the body class is purely informative and does not change the behavior or the rendering of the body.

### Parameters

* **type**: *reflective|planet|moon|dwarfplanet|dwarfmoon|asteroid|comet|spacecraft*
* **name**: list of names of the body,  mandatory. 
* **body-class**: Body category, optional, unless 'reflective' class has been used.
* **radius**: radius of the body, mandatory, in kilometers.
* **diameter**: diameter of the body, optional, in kilometers, ignored if radius is specified.
* **axes**: Three axes diameter of the body, optional, in kilometers, ignored if radius or diameter is specified.
* **ellipticity** : Oblateness of the body, optional, default value is 0, ignored if axes is specified.
* **orbit**: orbit of the star, mandatory, see the [[orbits|data-orbits.md]] page.
* **rotation**: rotation of the star,  mandatory, see the [[rotations|data-rotations.md]] page.
* **albedo** : Geometric albedo of the body, optional, default value is 0.5.
* **point-color** : Color of the body when seen as point source, optional, default value is [1, 1, 1].
* **surfaces** : List of the surfaces of the body, mandatory, see the [[surfaces|data-surfaces.md]] page.
* **atmosphere**: Atmosphere of the body, optional, see the [[atmospheres|data-orbits.md]] page.
* **clouds** : Clouds of the body, optional, see the [[clouds|data-clouds.md]] page.
* **rings** : Rings of the body, optional, see the [[rings|data-rings.md]] page.

### Examples

#### Planet

```yaml
- planet:
    name: Earth
     radius: 6378.137
     ellipticity: 0.0033528
     albedo: 0.367
     rotation: earth
     point-color: [0.85, 0.85, 1.0]
     surfaces:
        - category: visible
          resolution: vt:8
          attribution: solarsystemscope
          appearance:
              texture: textures/earth-visible-solarsystemscope/earth-visible-solarsystemscope.ctx
              night-texture: textures/earth-night-nasa.png
              normalmap: textures/earth-normal-solarsystemscope/earth-normal-solarsystemscope.ctx
              specularmap: textures/earth-specular-solarsystemscope/earth-specular-solarsystemscope.ctx
              specular-color: [0.8, 0.8, 0.85, 1]
              shininess: 100
     clouds:
         appearance:
             texture: textures/earth-clouds-visible-nasa/earth-clouds-visible-nasa.ctx
             transparency: true
         height: 7
         attribution: nasa-visible-earth
     atmosphere: oneil
```

### Spacecraft

```yaml
spacecraft:
    name: Hubble
    radius: 0.007
    shape:
        mesh: models/hst.3ds
    orbit:
        type: elliptic:
        semi-major-axis: 6767
        semi-major-axis-units: Km
        eccentricity: 0.0012082
        epoch: 2452028.18381755
        period: 0.06903
        period-units: Day
        inclination: 28.4675
        ascending-node: 51.0100
        arg-of-periapsis: 27.0378
        mean-anomaly: 333.0836
        frame: mean-quatorial
```
