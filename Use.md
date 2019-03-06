## How to run:
### Windows 
- Run Nro2Nsp.exe

### Mac/Linux 
- Open terminal.app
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
## Use:
## Standard Nro Forwarder

- Add you nsp details 

ex: 
```
     AppName:  TestApp
     Title Id: 05000F2300000000 *Must be 16 Characters long in hex form and start with 05*    
     Made by:  MtX         	
     Version:  1.0.0
```
- Import your icon by clicking the icon box 
- You have two choices for paths

  sdmc: For loading an nro from an sd path *Nsp does not contain the nro, it only points to it*

ex: 
```
sdmc: /switch/tinfoil/tinfoil.nro    
```
  *Please note that paths must be exact (case sensitive) and will throw a system error if theres no mathing .nro*
 
  romfs: For building nro internally of thr nsp, pick your nro and it should do the rest 
  *Does not need tinfoil on the sd card*
ex: 
```
romfs: /tinfoil.nro 
```

## Retroarch Rom Forwarder 

- Add you nsp details 
ex: 
```
     AppName:  Super Mario World
     Title Id: 05000F2300000000 *Must be 16 Characters long in hex form and start with 05    
     Made by:  Retroarch          	
     Version:  1.0.0
 ```

- Core Path: Path to the core to load for the rom
ex:
```
sdmc:  /retroarch/cores/snes9x_libretro_libnx.nro
```
- Rom Path: Path to the Rom to load  
ex: 
```
sdmc:  /Roms/Snes/Super Mario World.smc
```
- Click the compile Button
- Wait for compiling to finsh
- If successful then the NSP should be built in the ./Nro2Nsp folder as Appname_[TitleId].nsp
