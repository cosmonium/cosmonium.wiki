## Add-ons

Cosmonium can load additional data, add-ons, from the default extra directory :

* On **Windows** : C:\Users\<username>\AppData\Local\cosmonium\extra
* On **Linux** : ~/.local/share/cosmonium/extra
* On **macOS** : ~/Library/cosmonium/extra

Cosmonium configuration can be loaded (.yaml file) as well as Celestia SSC, STC and DSC files.

Other extra directories or files can be added by editing the [[cosmonium.yaml configuration file|Configuration]] or using the ```--extra``` parameter on the [[command line|Installation]].

## Limitations

Currently an add-on can not modify or remove an existing body or object, it will be supported in a future version.
