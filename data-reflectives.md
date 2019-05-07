## Reflective bodies 

* **type**: reflective|planet|moon|dwarfplanet|dwarfmoon|asteroid|comet|spacecraft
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
