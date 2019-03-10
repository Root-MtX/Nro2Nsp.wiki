## How to run:
### Windows:
- Double click the Nro2Nsp.exe executable

### Mac/Linux:
- Open terminal
- cd to folder location

ex:
```
cd Desktop/Nro2Nsp
```
- Then type
```
sudo mono --arch=32 ./Nro2Nsp.exe 
```
- Linux users report that --arch=32 is not supported and not needed
- Mono will take some time to build the first time, just be patient 

## Use:
</p>
<p align="center"> 
<img src="https://github.com/Root-MtX/Nro2Nsp/blob/master/Images/mainScreen.JPG?raw=true">
</p>
You should now have the app launched and should be greeted like the image above. Check out the settings button on the lower right to configure  the settings to your needs. See [Settings](https://github.com/Root-MtX/Nro2Nsp/wiki/Settings) for information on what everything does.

Now that you have you settings configured we will start at the top. We will refer to the top as the "Meta Information" which consists of.
## Meta information
* App Name - The Name that youd like displayed for the app.
* Title Id - This is the application id and needs to be different per each application with the format of 05XXXXXXXXXX0000
* Author - Fill this in with the name of the author 
* Version - Fill this with what you want the version to show
* Icon - This will be what you see on the switch, see below for format options

ex: 
```
     AppName:  TestApp
     Title Id: 05000F2300000000 *Must be 16 Characters long in hex form and start with 05*    
     Made by:  MtX         	
     Version:  1.0.0
```

### Icons
* Above the icon you will see "Icon Database" this will link you to a github folder of icons from the [community](https://github.com/Root-MtX/Nro2Nsp/wiki/Credits)
* To import your own click the icon box and select the icon, you can even load an .nro from here to extract the icon from there

Icons will need to be 256x256 .jpg/.jpeg images, the app will convert them if needed but can cause some quality loss. If youd like to avoid conversion then make sure its that format.
  
## Forwarding Section 
you have two options here, either standard forwarder or retroarch forwarder 
* Standard forwarders are for use with homebrew applications (.nros)
* Retroarch forwarders are for use with retroarch game roms for losing through the retroarch emulator core. 

### Standard Nro Forwarder
You'll be procided with have two choices for paths, sdmc, or romfs. Please note that paths must be exact (case sensitive) and will throw a system error if theres no mathing .nro/rom

* sdmc: - For loading an nro from an sd path, Nsp does not contain the nro, it only points to it. 
ex: 
```
sdmc: /switch/tinfoil/tinfoil.nro    
```
 
* romfs: For building nro internally of thr nsp, pick your nro and it should do the rest. This option does not need tinfoil on the sd card but this option has limited compatibility  at this time.
ex: 
```
romfs: /tinfoil.nro 
```

### Retroarch Rom Forwarder 
For this you'll need to fill out both boxes, Core Path and Rom Path. There is a predefined list for retroarch cores and rom paths. You can edit these to add cores or change your rom paths, see [XML Editing](https://github.com/Root-MtX/Nro2Nsp/wiki/Xml-Editing)

* Set core path - Path to the core to load for the rom, 
ex:
```
sdmc:  /retroarch/cores/snes9x_libretro_libnx.nro
```
- Rom Path: Path to the Rom to load  
ex: 
```
sdmc:  /roms/Snes/Super Mario World.smc
```

## Final step

* Click the compile Button
* Wait for compiling to finish
If successful then the NSP should be built in the ./Nro2Nsp folder as Appname_[TitleId].nsp, if the build failed please see [Troubleshooting](https://github.com/Root-MtX/Nro2Nsp/wiki/Troubleshooting) for help.
