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

## Common 

### Orbits

### Rotations

### Reference frames

### Surfaces 

## Procedural

### Noise 

### Detailed map

### Color map