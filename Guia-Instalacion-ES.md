# 🚀 Guía de instalación

> Cambia la salida de audio de Windows al encender o apagar tus **Logitech PRO X 2 Lightspeed**.

---

## ✅ Requisitos

| Requisito | Detalle |
|-----------|---------|
| **Windows** | 10/11 **x64** |
| **Logitech G HUB** | Instalado, **abierto** y reconociendo los PRO X 2 |
| **Internet** | Solo durante la instalación (descarga `svcl.exe` de NirSoft) |
| **PowerShell** | 5.1 o superior |

> **Nota:** no debería requerir permisos de **administrador**.

---

## ⚡ Instalación en un clic

Abre **PowerShell** y pega:

```powershell
powershell.exe -ExecutionPolicy Bypass -Command "irm https://raw.githubusercontent.com/Ayerdi/PROX2-AutoSwitch/main/install.ps1 | iex"
```

> Descarga la **última versión**, **verifica su SHA-256** contra el checksum publicado y ejecuta el instalador completo automáticamente.

---

## 📦 Instalación manual

1. Instala **Logitech G HUB** y comprueba que detecta los **PRO X 2**.
2. Descarga el ZIP de la última versión desde [GitHub Releases](https://github.com/Ayerdi/PROX2-AutoSwitch/releases).
3. Extrae **todo el ZIP** a una carpeta normal. **No ejecutes desde dentro del ZIP**.
4. Si Windows bloqueó los scripts descargados:

```powershell
Get-ChildItem . -Filter *.ps1 | Unblock-File
```

5. Ejecuta:

```powershell
powershell.exe -ExecutionPolicy Bypass -File ".\Instalar-PROX2-AutoSwitch.ps1"
```

---

## 🛠️ Qué hace el instalador

1. Descarga **SoundVolumeCommandLine** desde NirSoft y **verifica su SHA-256** antes de ejecutarlo.
2. Conecta con **G HUB** (`ws://localhost:9010`) y **localiza el PRO X 2**.
3. Te pide seleccionar los **auriculares** y la **salida alternativa** como predeterminadas.
4. Captura los **Item ID reales del Windows actual** y **prueba ambos cambios de verdad**.
5. Copia el runtime, crea un **inicio automático invisible** (`wscript.exe`) y arranca AutoSwitch.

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
