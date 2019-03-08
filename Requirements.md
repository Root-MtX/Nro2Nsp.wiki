# Requirements: 

## Switch Keys File:
a key file (keys.dat, prod.keys, keys.txt) is required to build the nsp. This file is to added to the ./Nro2Nsp/Resoures/ folder, or added to "DriveLetter":/Users/"username"/AppData/Roaming/Nro2Nsp/", or defined in the "Custom Key Path" within the settings menu. The order of priority for loading keys file is:
1.Resources folder
2. Declared Custom Key path from settings
3. Appdata folder

The required keys are:
* master_key_0X - X is dependent on what Key Generation is set (See key generation chart below)
* header_key
* key_area_key_application_source

```

## Windows Users:
- [.NetFramework](https://www.microsoft.com/en-ca/download/details.aspx?id=49981) - For Windows

- [Mono](https://www.mono-project.com/) - for Mac or Linux 
