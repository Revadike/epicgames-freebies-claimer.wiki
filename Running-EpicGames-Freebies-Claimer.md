# Running EpicGames Freebies Claimer
- Holding the Shift key, right-click _on an empty background space_ inside of your EpicGames Freebies Claimer folder and choose _Open PowerShell window here_

![](https://i.imgur.com/XuzpIDX.jpg)

- Type _npm start_ to start EpicGames Freebies Claimer


***

### config.json (Optional)
- Can be edited with a text editor such as Notepad. As of V1.5.0, options include;
>"appriseUrl": "discord://webhook_id/webhook_token",

This is the Apprise-url to wich a message will be sent when claiming a game.   

>"delay": 1440,

This is the number (in minutes) which the script will check again for free games.

>"loop": true,

If set to false, the script will only run once.

>"notifyIfNoUnclaimedFreebies": true

If set to true, a message will be sent when there are no unclaimed freebies.

> Note: In V1.5.4, `config.json` has been moved to data folder.
***

## Easier Launching via Batch File (Optional)

- Open notepad and paste the following;

```winbatch
@ECHO OFF
CD /D %~dp0
:start
REM cls
call npm start
pause
GOTO start
```
- Save as _run.bat_ and place inside of your extracted EpicGames Freebies Claimer folder
- Open _run.bat_ 
- If the console says there is an update available, see the [Updating EpicGames Freebies Claimer page.](https://github.com/Revadike/epicgames-freebies-claimer/wiki/Updating-EpicGames-Freebies-Claimer)
***

## Running as background service using NSSM (optional)
This allows Epic Games Freebies Claimer to run in the background when Windows starts.

- **IMPORTANT**: Since you will no longer see the console and the Claimer [does not currently auto-update](https://github.com/Revadike/epicgames-freebies-claimer/wiki/Updating-EpicGames-Freebies-Claimer), it is recommended you _☆ Star this project_ to receive e-mail notifications on new releases, just in case Epic changes something that breaks functionality. The console's log is accessible by opening the _claimer.log_ file in your EpicGames Freebies Claimer folder.

- Download [NSSM](https://nssm.cc/download) and extract it to a folder (example: C:\Users\Tim Sweeney\Downloads\NSSM\)
- Open this folder and navigate to the win32 folder inside of it
- Open your Start Menu and type _cmd_ , then right-click on _Command Prompt_ and **Run As Administrator**
- Copy the following (with quotes), replacing the directory path with your own above path and press Enter;

###### In the following example, _EpicGamesFreebiesClaimer_ will be the name of the service. If you change the name from _EpicGamesFreebiesClaimer_ to something else, **do not** include any spaces in the name.

```
"C:\Users\Tim Sweeney\Downloads\NSSM\win32\nssm.exe" install EpicGamesFreebiesClaimer
```

- **IMPORTANT**: Before proceeding, ensure your Epic Games Freebies Claimer folder is in the location you wish for it to run from all the time. Consider creating it's own folder (ex: "C:\Program Files (x86)\Epic Games Freebies Claimer\"). You may not want to keep it in your "Downloads" folder, as the service and script will no longer run if the Epic Games Freebies Claimer folder is renamed, deleted or moved.
- In the "Application" tab, click the _…_ button to the right of _Path:_
- Navigate to your Epic Games Freebies Claimer folder and select [_run.bat_](https://github.com/Revadike/epicgames-freebies-claimer/wiki/Running-EpicGames-Freebies-Claimer#easier-launching-via-batch-file-optional) 
- Press _Install service_ (then press Yes if prompted from User Account Control)
- Restart your PC
- To check if the service was created properly or is currently running, launch "Services" from your Windows Start Menu and scroll down to what you named your service (ex: _EpicGamesFreebiesClaimer_)
- **IMPORTANT**: Deleting your the Epic Games Freebies Claimer folder will not remove the service. Windows will still try to launch _run.bat_ from your chosen location on Windows startup, even if that folder is deleted, until you remove the service using NSSM.

## Removing background service using NSSM
- Download [NSSM](https://nssm.cc/download) and extract it to a folder (example: C:\Users\Tim Sweeney\Downloads\NSSM\)
- Open this folder and navigate to the win32 folder inside of it
- Open your Start Menu and type _cmd_ , then right-click on _Command Prompt_ and **Run As Administrator**
- Copy the following line (with quotes), replacing the directory path with your own above path and press Enter;

```
"C:\Users\Tim Sweeney\Downloads\NSSM\win32\nssm.exe" remove EpicGamesFreebiesClaimer
```

- Select "Yes" to remove the service