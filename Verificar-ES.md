# ✅ Comprobar que funciona

## 🔍 Verificador

Ejecuta desde el paquete:

```powershell
powershell.exe -ExecutionPolicy Bypass -File ".\Verificar-PROX2-AutoSwitch.ps1"
```

O usa la **copia instalada**:

```powershell
powershell.exe -ExecutionPolicy Bypass -File "$env:LOCALAPPDATA\PROX2AutoSwitch\Verificar-PROX2-AutoSwitch.ps1"
```

Comprueba el directorio de instalación, el runtime, el módulo de lógica, la config, `svcl.exe`, el acceso directo de inicio, el proceso en ejecución, la accesibilidad de G HUB (modo Logitech), y muestra el **DetectionMode** actual, el estado del endpoint del auricular y el estado de los enhancements.

---

## 🧪 Prueba manual

| Paso | Acción | Resultado esperado |
|------|--------|--------------------|
| 1 | **Enciende / conecta** el auricular | — |
| 2 | Espera **~1–2 segundos** | Windows selecciona los **auriculares** |
| 3 | **Apágalo / desconéctalo** | — |
| 4 | Espera **~3 segundos** (2 comprobaciones) | Windows selecciona la **salida alternativa** |

> Se requieren **dos lecturas OFF consecutivas** antes de considerar el auricular desconectado, para evitar cambios falsos por una lectura puntual. Un estado **desconocido** nunca cambia la salida.

---

## 🖥️ Bandeja

- **Headset / Fallback / Next switch** — líneas de información (se refrescan cada 5 s).
- **AutoSwitch: Enabled / Disabled** — pausar/reanudar.
- **Disable / Enable Audio Enhancements** — activa/desactiva el auricular configurado (UAC), la etiqueta solo se actualiza tras un cambio verificado.
- **Reconfigure...** — vuelve a ejecutar el asistente de detección (ON→OFF→ON) para cambiar auricular/fallback y modo sin reinstalar.
- **Exit** — detiene la bandeja y el worker de polling.

---

## 📄 Log

```
%LOCALAPPDATA%\PROX2AutoSwitch\autoswitch.log
```

**Ejemplo esperado:**

```text
PRO X 2 AutoSwitch started (mode WindowsEndpoint).
Tray configured; message pump active.
Worker started (mode WindowsEndpoint).
Output changed -> 2- Jabra Evolve 65 — Auriculares
Output changed -> High Definition Audio Device — Altavoces AMAZON
```
