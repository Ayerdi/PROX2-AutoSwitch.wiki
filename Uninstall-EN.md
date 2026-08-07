# Uninstall

From the package:

```powershell
powershell.exe -ExecutionPolicy Bypass -File ".\Desinstalar-PROX2-AutoSwitch.ps1"
```

Or from the installation:

```powershell
powershell.exe -ExecutionPolicy Bypass -File "$env:LOCALAPPDATA\PROX2AutoSwitch\Desinstalar-PROX2-AutoSwitch.ps1"
```

The uninstaller removes the running process, the autostart entry and the files under `%LOCALAPPDATA%\PROX2AutoSwitch\`.
