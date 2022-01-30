##  Setup Prerequisites

### DeviceAuthGenerator
- Download and run [DeviceAuthGenerator.exe](https://github.com/jackblk/DeviceAuthGenerator/releases), signing in and linking your Epic Games account when prompted. 
- This will generate a file called _device_auths.json_ (generated in the same directory where you ran DeviceAuthsGenerator.exe).
- **Do not share this file or the contents of it with anyone (see blurred sensitive information in screenshot below).** 

![DeviceAuthGenerator](https://i.imgur.com/UmRRvpZ.jpg)

- Once your _device_auths.json_ file has been saved, you may close DeviceAuthGenerator.exe
> If you are running V1.5.3 and before, the _device_auths.json_ file should be moved to the same folder where claimer.js in. 
> If you are running V1.5.4 and after, the _device_auths.json_ file should be moved to the data folder.

### Git
- Download and install [Git](https://git-scm.com/downloads), proceeding with default installation options in the Setup Wizard.

### Node.js
- Download the [Node.js](https://nodejs.org/en/) setup (LTS or Current version), **making note to check the box for installing build tools when running the setup (unchecked by default)**;

![Node.js Build Tools](https://i.imgur.com/HF0nfng.jpg)

- After clicking _Finish_ during the setup wizard, you will be presented with a "Install Additional Tools for Node.js" prompt (shown below). **Do not close this window.** It is recommended to close all _other_ running programs before proceeding. 

![Install Additional Tools for Node.js](https://i.imgur.com/picfGFP.jpg)

- Inside of the "Install Additional Tools for Node.js" prompt, press any key as instructed and **wait** for the Windows PowerShell script to finish running. This will take a while - completion is indicated by "Type ENTER to exit:" at the bottom of the PowerShell window, at which point you can close the window.

![](https://i.imgur.com/gxTHbuD.jpg)