# Desinstalar

Desde el paquete:

```powershell
powershell.exe -ExecutionPolicy Bypass -File ".\Desinstalar-PROX2-AutoSwitch.ps1"
```

O desde la instalación:

```powershell
powershell.exe -ExecutionPolicy Bypass -File "$env:LOCALAPPDATA\PROX2AutoSwitch\Desinstalar-PROX2-AutoSwitch.ps1"
```

El desinstalador elimina el proceso en ejecución, el inicio automático y los archivos de `%LOCALAPPDATA%\PROX2AutoSwitch\`.
