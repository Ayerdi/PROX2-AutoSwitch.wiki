# Verify operation — English

<!-- autoswitch-v124-simple-flow:start -->
## Recommended verification (v1.4.0+)

In the extracted release folder, double-click **`Verify.cmd`**. This is the recommended launcher for the included diagnostics.

Then run a real test: power on/connect the headset and confirm Windows selects it; power it off/disconnect it and confirm that, once Windows reflects the disconnect and AutoSwitch confirms it, output returns to the configured fallback.

The log is at `%LOCALAPPDATA%\\PROX2AutoSwitch\\autoswitch.log`.
<!-- autoswitch-v124-simple-flow:end -->


## Automatic diagnostics

Run the installed verifier:

```powershell
powershell.exe -ExecutionPolicy Bypass -File "$env:LOCALAPPDATA\PROX2AutoSwitch\Verificar-PROX2-AutoSwitch.ps1"
```

It checks configuration, detection mode, endpoints and Audio Enhancements state.

## Normal manual test

1. Power on/connect the headset.
2. Wait a few seconds. Some Bluetooth devices take longer after reconnecting.
3. Windows should select the headset.
4. Power it off/disconnect it.
5. Once Windows reflects disconnect and two consecutive runtime checks confirm it, Windows should select the fallback.
6. Power it on again and verify the headset is selected again.

The runtime requires two consecutive OFF readings to avoid switching on a one-off bad reading.

## Reconfigure test

After changing headset/mode through **Reconfigure...**:

1. Complete the wizard's `ON → OFF → ON` cycle.
2. Confirm the tray shows the new headset/fallback.
3. Perform another normal `OFF → ON` cycle.
4. Choose **Exit**, start AutoSwitch again and repeat `OFF → ON`.
5. Inspect `config.json`: `DetectionMode` should match the selected path (`WindowsEndpoint` or `LogitechGHub`).

This exact flow was hardware-validated with **PRO X family → Jabra Evolve 65**, worker config reload, process restart and another OFF/ON cycle.

## Live log

```powershell
Get-Content "$env:LOCALAPPDATA\PROX2AutoSwitch\autoswitch.log" -Wait -Tail 40
```

Useful entries:

```text
Reconfigure wizard: ON=Connected OFF=Disconnected ON=Connected (...)
Reconfigured: headset=... fallback=... mode=WindowsEndpoint
Config reloaded (reconfigure).
Output changed -> ...
```

On timeout, current diagnostics log the last observed state and the endpoints/IDs visible in the Core Audio enumeration.

## If switching does not happen

- Confirm AutoSwitch is **Enabled** in the tray.
- `WindowsEndpoint`: verify Windows really exposes `Active ↔ Unplugged/absent`.
- Logitech PRO X family: verify G HUB is open and recognizes the headset.
- Run `Reconfigure...` if Windows recreated/changed the endpoint.
- Do not hand-edit GUIDs except for advanced diagnostics.


## Tray menu screenshot

![Real AutoSwitch tray menu](https://raw.githubusercontent.com/wiki/Ayerdi/PROX2-AutoSwitch/tray-menu.png)

Real example with a Logitech PRO X headset configured. Headset and fallback names vary from system to system.
