# All the information for the computer vision systems


## Installing the necessary software

### Method 1 (preferred)
[Follow this guide!](https://singleboardbytes.com/647/install-opencv-raspberry-pi-4.htm)
This is by far the fastest method. If you want to speed up the process, copy all the commands listed in the guide and paste them into a script file (.sh), then just run your script file so you don’t have to manually run like thirty commands. This method works by just using pip, which means no compilation (which is a lot faster). Only downside is that it takes ~30 min to install the dependencies needed to actually use pip properly. 

*This **should** work on any Raspberry Pi 4.*

### Method 2
[Follow this guide!](https://qengineering.eu/install-opencv-4.5-on-raspberry-pi-4.html)
This takes a large amount of time, roughly ~1.5 hours of being connected to wifi, because this method actually compiles the c code locally.

Note that this requires a specific version of the Raspberry Pi 4. You’ll know if you have the wrong version if running free -h in terminal yields fewer 6gb. You need at least 6.5gb to use this method.

### Method 3
Use Ubuntu Headless (ask Mr. Gordon for how to set this up). This will work, but it takes a while to set up and you will have to use your keyboard to edit everything in what is essentially Vim, **so best of luck**.

<img width="52" alt="image" src="https://user-images.githubusercontent.com/50377130/168822593-c03f7373-f498-459d-95d0-2db759eefd26.png">
