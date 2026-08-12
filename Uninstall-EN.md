# Uninstall — English

<!-- autoswitch-v124-simple-flow:start -->
## Recommended uninstall (v1.2.4+)

In the extracted release folder, double-click **`Uninstall.cmd`**.

`Uninstall.cmd` only launches the included PowerShell uninstaller; it removes the AutoSwitch process, autostart entry, and installed files using the same documented project logic.
<!-- autoswitch-v124-simple-flow:end -->


Run the uninstaller from the installed directory or the release ZIP:

```powershell
powershell.exe -ExecutionPolicy Bypass -File "$env:LOCALAPPDATA\PROX2AutoSwitch\Desinstalar-PROX2-AutoSwitch.ps1"
```

It attempts to:

1. Stop the user's AutoSwitch processes.
2. Remove the autostart shortcut.
3. Delete `%LOCALAPPDATA%\PROX2AutoSwitch\`.
4. Report whether cleanup was complete, partial or there was nothing installed.

If the uninstaller itself is running from the directory it needs to remove, final deletion is scheduled safely after it exits.

It does not uninstall Logitech G HUB or modify unrelated devices/programs.

If you only want to change headset/fallback, **do not uninstall**: use tray → **Reconfigure...**.
