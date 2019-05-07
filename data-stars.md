Stars are emissive bodies, illuminating the other bodies of the parent system.

### Parameters

* **type**: *star*
* **name**: list of names of the star,  mandatory. 
* **orbit**: orbit of the star, mandatory. 
* **rotation**: rotation of the star,  mandatory.
* **radius**: radius of the star, optional, in kilometers, if not set it is calculated from the effective temperature.
* **temperature**: effective temperature in Kelvin of the surface of the star, optional, if not set it is calculated from the spectral type of the star.
* **magnitude**: absolute magnitude of the star, mandatory.
* **spectral-type**: spectral type of the star,  mandatory. 

Custom surface factory and appearance will be added later.

### Example

```yaml
- star:
    name: [Polaris, ALF UMi, 1 UMi, HR 424, ADS 1477 AB, HIP 11767, HD 8890, SAO 308]
    orbit:
        type: fixed
        ra: 37.9461
        de: 89.2641
        distance: 132.626
        distance-units: pc
    magnitude: -3.59314
    spectral-type: 'F8Ib'
```
