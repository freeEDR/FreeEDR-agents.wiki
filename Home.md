Welcome to the FreeEDR-agents wiki!

# Standalone Mode
This mode provides standalone protection for your Windows host without connecting to any backend!

```
start-process -verb runas -Filepath powershell -ArgumentList "-ExecutionPolicy Bypass", '-Command "$standAlone=1; $site=''https://raw.githubusercontent.com/jymcheong/FreeEDR-agents/main/install.ps1'';[scriptblock]::Create((New-Object System.Net.WebClient).DownloadString($site)).Invoke();pause;"'
```
1. Move mouse towards the above command, click once on the copy icon  

![](https://www.dropbox.com/s/87d1n6s54g6907l/Screenshot%202021-12-20%20at%201.42.51%20PM.png?raw=1) 

2. Press WinKey + R, type `powershell` then press enter to start a powershell session 
3. Paste the command into powershell, press ENTER (you will need local admin rights)

## Using Install.exe
1. Alternatively, download https://github.com/freeEDR/installHelper/blob/main/install.exe.zip?raw=true
1. Unzip to any folder
1. Locate & right-click `install.exe` 
1. Unblock the file since it is not signed
1. Double-clicked `install.exe` to run

![](https://github.com/freeEDR/installHelper/blob/main/unblock.png?raw=true)

# Full Mode
Please refer to https://github.com/freeEDR#demo