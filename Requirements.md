# Requirements: 

## Switch Keys File:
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

## Windows Users:
- [.NetFramework](https://www.microsoft.com/en-ca/download/details.aspx?id=49981) - Usually installed by default

## Mac/Linux Users
- [Mono](https://www.mono-project.com/)
