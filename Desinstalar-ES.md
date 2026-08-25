# Desinstalar — Español

<!-- autoswitch-v124-simple-flow:start -->
## Desinstalación recomendada (v1.4.0+)

En la carpeta extraída de la release, haz doble clic en **`Uninstall.cmd`**.

`Uninstall.cmd` solo lanza el desinstalador PowerShell incluido; elimina el proceso de AutoSwitch, el inicio automático y los archivos instalados usando la misma lógica documentada del proyecto.
<!-- autoswitch-v124-simple-flow:end -->


Ejecuta el desinstalador incluido en la carpeta de instalación o en el ZIP de la release:

```powershell
powershell.exe -ExecutionPolicy Bypass -File "$env:LOCALAPPDATA\PROX2AutoSwitch\Desinstalar-PROX2-AutoSwitch.ps1"
```

El desinstalador intenta:

1. Detener las instancias de AutoSwitch del usuario.
2. Eliminar el acceso directo de inicio automático.
3. Borrar `%LOCALAPPDATA%\PROX2AutoSwitch\`.
4. Informar si la limpieza fue completa, parcial o si no había nada instalado.

Si el propio desinstalador se está ejecutando desde el directorio que debe borrar, programa la eliminación final de forma segura tras salir.

No desinstala Logitech G HUB ni modifica otros dispositivos/programas.

Si solo quieres cambiar auricular o fallback, **no hace falta desinstalar**: usa bandeja → **Reconfigure...**.
