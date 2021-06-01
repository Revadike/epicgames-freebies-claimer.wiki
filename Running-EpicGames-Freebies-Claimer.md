# Running EpicGames Freebies Claimer
- Holding the Shift key, right-click _on an empty background space_ inside of your EpicGames Freebies Claimer folder and choose _Open PowerShell window here_

![](https://i.imgur.com/XuzpIDX.jpg)

- Type _npm start_ to start EpicGames Freebies Claimer


***

### config.json (Optional)
- Can be edited with a text editor such as Notepad. As of V1.5.0, options include;
>"delay": 1440,

This is the number (in minutes) which the script will check again for free games.

>"loop": true

If set to false, the script will only run once.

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

***

## Running as background service using NSSM (optional)
This allows Epic Games Freebies Claimer to run in the background on startup.

- Download [NSSM](https://nssm.cc/download) and extract it to a folder (example: C:\Users\Tim Sweeney\Downloads\NSSM\)
- Open this folder and navigate to the win32 folder inside of it
- Open your Start Menu and type _cmd_ , then right-click on _Command Prompt_ and **Run As Administrator**
- Copy the following (with quotes), replacing the directory path with your own above path and press Enter;

**NOTE: In the following example, _EpicGamesFreebiesClaimer_ will be the name of the service. If you change the name from _EpicGamesFreebiesClaimer_ to something else, do not include any spaces in the name.**

```
"C:\Users\Tim Sweeney\Downloads\NSSM\win32\nssm.exe" install EpicGamesFreebiesClaimer
```

- In the "Application" tab, click the _…_ button to the right of _Path:_
- Navigate to your Epic Games Freebies Claimer folder and select [_run.bat_](https://github.com/Revadike/epicgames-freebies-claimer/wiki/Running-EpicGames-Freebies-Claimer#easier-launching-via-batch-file-optional)
- Press _Install service_

## Removing background service using NSSM
- Download [NSSM](https://nssm.cc/download) and extract it to a folder (example: C:\Users\Tim Sweeney\Downloads\NSSM\)
- Open this folder and navigate to the win32 folder inside of it
- Open your Start Menu and type _cmd_ , then right-click on _Command Prompt_ and **Run As Administrator**
- Copy the following line (with quotes), replacing the directory path with your own above path and press Enter;

```
"C:\Users\Tim Sweeney\Downloads\NSSM\win32\nssm.exe" remove EpicGamesFreebiesClaimer
```

- Select "Yes" to remove the service