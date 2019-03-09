# Requirements: 

## Computer side:

### Switch Keys File:
a key file (keys.dat, prod.keys, keys.txt) is required to build the nsp. This file is to added to either
* ./Nro2Nsp/Resoures/ folder, or to 
* "DriveLetter":/Users/"username"/AppData/Roaming/Nro2Nsp/", or 
* defined in the "Custom Key Path" within the settings menu. 

The order of priority for loading keys file is:
1.Resources folder
2. Declared Custom Key path from settings
3. Appdata folder

The required keys are:
* master_key_0X - X is dependent on what Key Generation is set in Settings Menu (See key generation chart below)
* header_key
* key_area_key_application_source

```
Key Generation List:
* Keygen 1 (1.0.0 - 2.3.0) - master_key_00
* Keygen 2 (3.0.0)         - master_key_01
* Keygen 3 (3.0.1 - 3.0.2) - master_key_02
* Keygen 4 (4.0.0 - 4.1.0) - master_key_03
* Keygen 5 (5.0.0 - 5.1.0) - master_key_04
* Keygen 6 (6.0.0 - 6.1.0) - master_key_05
* Keygen 7 (6.2.0)         - master_key_06
* Keygen 8 (7.0.0 - 7.0.1) - master_key_07
```

### Windows Users:
- [.NetFramework](https://www.microsoft.com/en-ca/download/details.aspx?id=49981) - Usually installed by default

### Mac/Linux Users:
- [Mono](https://www.mono-project.com/)

## Switch Side:

### Custom Firmware:
Youll will need to be running a cfw in order to install these nsps, there is currently 3 cfw to choose from:
1. [Atmosphere](https://github.com/Atmosphere-NX/Atmosphere) - requires es and fs patches see below
2. [ReiNX](https://reinx.guide/) - does not currently support 7.x.x and newer
3. [Sxos](https://sx.xecuter.com/) - requires paid license and does not currently support 7.x.x and newer

### Patches:
You can grab the latest es, and fs patches for Atmoshpere from [here](https://github.com/Root-MtX/Nro2Nsp/tree/master/Patches), copy the atmosphere folder to the root of your sdcard and overwrite any conflicts. These are required to install these custom Nsps. 

### Title Installers:
