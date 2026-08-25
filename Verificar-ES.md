# Verificar funcionamiento — Español

<!-- autoswitch-v124-simple-flow:start -->
## Verificación recomendada (v1.4.0+)

En la carpeta extraída de la release, haz doble clic en **`Verify.cmd`**. Es el lanzador recomendado para ejecutar los diagnósticos incluidos.

Después haz una prueba real: enciende/conecta el auricular y comprueba que Windows lo selecciona; apágalo/desconéctalo y comprueba que, cuando Windows refleje la desconexión y AutoSwitch la confirme, vuelve a la salida alternativa.

El log está en `%LOCALAPPDATA%\\PROX2AutoSwitch\\autoswitch.log`.
<!-- autoswitch-v124-simple-flow:end -->


## Diagnóstico automático

Desde la carpeta extraída de la release o usando el script instalado:

```powershell
powershell.exe -ExecutionPolicy Bypass -File "$env:LOCALAPPDATA\PROX2AutoSwitch\Verificar-PROX2-AutoSwitch.ps1"
```

Comprueba la configuración, el modo de detección, los endpoints y el estado de Audio Enhancements.

## Prueba manual normal

1. Enciende/conecta el headset.
2. Espera unos segundos. Algunos Bluetooth tardan más después de reconectar.
3. Windows debe seleccionar el headset.
4. Apágalo/desconéctalo.
5. Cuando Windows refleje la desconexión y dos comprobaciones consecutivas la confirmen, debe cambiar al fallback.
6. Vuelve a encenderlo y verifica que regresa al headset.

El runtime exige dos lecturas OFF consecutivas para evitar cambios por una lectura puntual incorrecta.

## Prueba de Reconfigure

Después de cambiar headset o modo desde **Reconfigure...**:

1. Completa el ciclo `ON → OFF → ON` del wizard.
2. Comprueba que el menú muestra el headset/fallback nuevos.
3. Haz `OFF → ON` una vez más en uso normal.
4. Pulsa **Exit**, vuelve a iniciar AutoSwitch y repite `OFF → ON`.
5. Revisa `config.json`: el `DetectionMode` debe ser coherente (`WindowsEndpoint` o `LogitechGHub`).

Este flujo se validó físicamente con **familia PRO X → Jabra Evolve 65**, recarga del worker, reinicio y nuevo OFF/ON.

## Log en vivo

```powershell
Get-Content "$env:LOCALAPPDATA\PROX2AutoSwitch\autoswitch.log" -Wait -Tail 40
```

Entradas útiles:

```text
Reconfigure wizard: ON=Connected OFF=Disconnected ON=Connected (...)
Reconfigured: headset=... fallback=... mode=WindowsEndpoint
Config reloaded (reconfigure).
Output changed -> ...
```

Si hay timeout, el diagnóstico moderno registra el último estado y los endpoints/IDs visibles en la enumeración de Core Audio.

## Si no cambia de salida

- Confirma que AutoSwitch está **Enabled** en la bandeja.
- `WindowsEndpoint`: comprueba que Windows realmente cambia `Active ↔ Unplugged/ausente`.
- Familia Logitech PRO X: confirma que G HUB está abierto y reconoce el auricular.
- Ejecuta `Reconfigure...` si Windows ha recreado/cambiado el endpoint.
- No edites GUIDs a mano salvo diagnóstico avanzado.


## Captura del menú de bandeja

![Real AutoSwitch tray menu](https://raw.githubusercontent.com/wiki/Ayerdi/PROX2-AutoSwitch/tray-menu.png)

Ejemplo real con un Logitech PRO X configurado. Los nombres del auricular y del fallback dependen de cada equipo.
