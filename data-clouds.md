Clouds object is similar to the surface object but with much more limited parameters

### Parameters

* **shape**: Shape of the clouds layer, optional, default is *patched-sphere*.
* **appearance** : Appearance of the clouds, optional.
* **height** : Height of the clouds layer in Kilometre, mandatory
* **attribution**: Source of the surface assets, optional.

### Example

```yaml
- planet:
    name: Earth
    radius: 6378.137
    clouds:
      appearance:
        texture: textures/earth-clouds-visible-nasa/earth-clouds-visible-nasa.ctx
        transparency: true
      height: 7
      attribution: nasa-visible-earth
```