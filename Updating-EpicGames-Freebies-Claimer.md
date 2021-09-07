# Updating EpicGames Freebies Claimer and its dependencies
As of v1.5.0, a full uninstallation and reinstallation of the required libraries and this repo are required to update.

### Updating epicgames-client library
- Holding the Shift key, right-click _on an empty background space_ inside of your EpicGames Freebies Claimer folder and choose _Open PowerShell window here_

![](https://i.imgur.com/XuzpIDX.jpg)

- Inside the Powershell window, you should see the path to your EpicGames Freebies Claimer folder.
- Type `npm uninstall epicgames-client` and press Enter. 
- Wait for uninstall to complete. Once finished, the PowerShell window will display your EpicGames Freebies Claimer directory again and allow you to type.
- Type `npm install epicgames-client@Revadike/node-epicgames-client#develop` and press Enter. 

### Updating or reinstalling EpicGames Freebies Claimer
- In your EpicGames Freebies Claimer folder, remove all files except [device_auths.json](https://github.com/Revadike/epicgames-freebies-claimer/wiki/Installation-(Prerequisites)#deviceauthgenerator) and [config.json](https://github.com/Revadike/epicgames-freebies-claimer/wiki/Running-EpicGames-Freebies-Claimer#configjson-optional)
- Download the [latest release](https://github.com/Revadike/epicgames-freebies-claimer/releases/)
- Extract latest release files to EpicGames Freebies Claimer folder containing device_auths.json and config.json
- If you are updating from V1.5.3 and below to V1.5.4 and above, you need to move your [device_auths.json](https://github.com/Revadike/epicgames-freebies-claimer/wiki/Installation-(Prerequisites)#deviceauthgenerator) and [config.json](https://github.com/Revadike/epicgames-freebies-claimer/wiki/Running-EpicGames-Freebies-Claimer#configjson-optional) to data folder

# Checking current version
- Open _package.json_ with Notepad and check "version:"

![package.json](https://i.imgur.com/f4qVt43.jpg)