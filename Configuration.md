Cosmonium uses several configuration files to load the data and configure the application.
These files are stored in the application data directory of the user.

* On **Windows** : C:\\Users\\\<username>\\AppData\\Local\\cosmonium
* On **Linux** : ~/.config/cosmonium
* On **MacOS** : ~/Library/Preferences/cosmonium

### cosmonium.yaml

This optional file can be used to customize the data loaded by Cosmonium at startup

* **common** : Path to the file containing the definition of common objects, default is `data/defaults.yaml`
* **main** : Path to the main data file, default is `data/cosmonium.yaml`
* **script** : Path to the script to execute when Cosmonium is started, default is `null`
* **default** : Body to select and follow when Cosmonium is started, default is `Earth`
* **extra** : List of extra data to load when Cosmonium is started, default is the app data dir of the platform.
* **prc** : Path to the Panda3D extra configuration file, default is `config.prc` in the app data dir of the platform.

Celestia specific :

* **celestia** : Flag to enable Celestia data loading. If set to a path it specify the root dir of the celestia data.
* **celestia-data** : List of paths where the Celestia data are stored, default is `../Celestia`, `/Applications/Celestia.app/Contents/Resources/CelestiaResources` (Mac only), `C:\\Program Files\\Celestia` (Windows only), `/usr/share/celestia` (Linux only)
* **ssc** :
* **stc** :
* **dsc** :
* **stars** :
* **asterisms** :
* **boundaries** :
* **script** :

### config.yaml

This file contains the runtime settings of Cosmonium.

### cosmonium.prc

This file is optional and is used only to change the configuration of the Panda3D engine, either for debugging or to adapt to a specific hardware.

The list of all the configuration variables for Panda3D is available here : https://www.panda3d.org/manual/?title=List_of_All_Config_Variables
