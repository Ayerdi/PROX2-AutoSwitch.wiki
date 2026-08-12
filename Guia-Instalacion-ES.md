# 🚀 Guía de instalación

> Cambia la salida de audio de Windows al conectar o desconectar tu **auricular inalámbrico** (funciona con cualquier auricular que Windows vea, y con **Logitech PRO X 2** vía G HUB).

---

## ✅ Requisitos

| Requisito | Detalle |
|-----------|---------|
| **Windows** | 10/11 **x64** |
| **Para el modo universal** | Ninguno — basta con que Windows vea el endpoint del auricular (p. ej. Jabra Evolve 65) |
| **Para Logitech PRO X 2** | Logitech G HUB instalado, **abierto** y reconociendo los PRO X 2 |
| **Internet** | Solo durante la instalación (descarga `svcl.exe` de NirSoft — se omite si ya está instalado) |
| **PowerShell** | 5.1 o superior |

> **Nota:** no se requieren permisos de **administrador** para el funcionamiento normal. Solo el toggle de **Audio Enhancements** pide una elevación UAC puntual.

---

## ⚡ Instalación en un clic

Abre **PowerShell** y pega:

```powershell
powershell.exe -ExecutionPolicy Bypass -Command "irm https://raw.githubusercontent.com/Ayerdi/PROX2-AutoSwitch/main/install.ps1 | iex"
```

> Descarga la **última versión**, **verifica su SHA-256** contra el checksum publicado y ejecuta el instalador completo automáticamente.

---

## 📦 Instalación manual

1. Descarga el ZIP de la última versión desde [GitHub Releases](https://github.com/Ayerdi/PROX2-AutoSwitch/releases).
2. Extrae **todo el ZIP** a una carpeta normal. **No ejecutes desde dentro del ZIP**.
3. Si Windows bloqueó los scripts descargados:

```powershell
Get-ChildItem . -Filter *.ps1 | Unblock-File
```

4. Ejecuta:

```powershell
powershell.exe -ExecutionPolicy Bypass -File ".\Instalar-PROX2-AutoSwitch.ps1"
```

---

## 🛠️ Qué hace el instalador

1. Descarga **SoundVolumeCommandLine** desde NirSoft **solo si no está instalado** y **verifica su SHA-256** antes de ejecutarlo.
2. Lista los **dispositivos de salida de Windows** y te deja elegir el **auricular** y la **salida alternativa (fallback)**.
3. Comprueba si Windows refleja el estado físico del auricular (te pide apagarlo y encenderlo):
   - si Windows muestra `Active → Unplugged → Active`, elige el modo **universal (WindowsEndpoint)** automáticamente;
   - si no, y el auricular es un **Logitech PRO X 2**, conecta con **G HUB** (`ws://localhost:9010`), lista solo candidatos PRO X 2 y usa el payload de batería;
   - si nada funciona, **aborta** en lugar de instalar algo que no puede funcionar.
4. Captura los **Item ID reales del Windows actual** y **prueba ambos cambios de verdad**.
5. Ofrece **deshabilitar los Audio Enhancements del auricular** (una ventana UAC).
6. Copia el runtime, crea un **inicio automático invisible** (`wscript.exe`) y arranca AutoSwitch.

---

## 🖥️ Icono de bandeja

En ejecución, aparece un icono en la bandeja del sistema:

- **Headset / Fallback / Next switch** — líneas de información con los dispositivos configurados y a qué salida cambiaría AutoSwitch ahora mismo (se refrescan cada 5 s).
- **AutoSwitch: Enabled / Disabled** — pausar o reanudar el cambio sin salir.
- **Disable / Enable Audio Enhancements for <auricular>** — activa/desactiva los enhancements de Windows del auricular configurado (aparece una ventana UAC; el menú solo se actualiza si el cambio se verifica).
- **Reconfigure...** — vuelve a ejecutar el asistente de detección sin reinstalar: eliges un nuevo auricular/fallback, apagas y enciendes el auricular, y vuelve a determinar el modo (WindowsEndpoint o LogitechGHub con coincidencia vía G HUB). Si no encuentra un método compatible, la config no se toca.
- **Exit** — detener AutoSwitch.

---

## ⚠️ Importante

- Los `Item ID` de audio de Windows **no se reutilizan** entre instalaciones. **No copies `config.json` de otro equipo.**
- El `dev000000XX` de G HUB tampoco se persiste: el runtime guarda el `extendedDisplayName` y descubre el `deviceId` al arrancar.

---

## 📁 Dónde se instala

```
%LOCALAPPDATA%\PROX2AutoSwitch\
```

**Autostart:** `%APPDATA%\Microsoft\Windows\Start Menu\Programs\Startup\PRO X 2 AutoSwitch.lnk`

> El acceso directo ejecuta `wscript.exe` → PowerShell oculto. **No queda consola visible** al iniciar sesión.
