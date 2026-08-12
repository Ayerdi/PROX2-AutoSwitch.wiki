# ❓ FAQ

> Respuestas rápidas a las preguntas más comunes.

---

### 🛡️ ¿Necesito administrador?

**No.** El funcionamiento normal no requiere permisos de administrador. Solo el toggle de **Audio Enhancements** pide una elevación UAC puntual.

### 🔌 ¿Puedo dejar el dongle conectado?

**Sí.** El dongle LIGHTSPEED puede permanecer conectado; la señal se basa en el **estado físico del auricular**, no en la conexión USB.

### 🧠 ¿Cómo sabe el AutoSwitch si los auriculares están encendidos?

Depende del **DetectionMode** elegido al instalar:

- **WindowsEndpoint (universal)** — lee el estado del endpoint del auricular en Windows (`Active` encendido, `Unplugged`/ausente apagado). Sin software del fabricante.
- **LogitechGHub (PRO X 2)** — consulta el estado de batería en G HUB (`GET /battery/<deviceId>/state`): encendido → devuelve `payload`, apagado → no.

### 🎧 ¿Funciona con cualquier auricular inalámbrico?

**Funciona con cualquier auricular cuyo estado de conexión lo exponga Windows** (p. ej. Jabra Evolve 65, verificado `Active ↔ Unplugged`). Para auriculares que Windows no ve físicamente (como el PRO X 2), se necesita un proveedor específico (hoy, G HUB).

### ⏱️ ¿Por qué hay un retraso al apagarlos?

Se requieren **dos lecturas OFF consecutivas** (~3 segundos) antes de cambiar a la salida alternativa, para evitar cambios falsos por una lectura puntual.

### 🔀 ¿Se puede configurar más de una salida alternativa?

**No.** El instalador captura exactamente **dos salidas**: auriculares y alternativa.

### 🖥️ ¿Qué puedo hacer desde la bandeja?

Ver líneas de información (**Headset / Fallback / Next switch**), pausar/reanudar AutoSwitch (**AutoSwitch: Enabled/Disabled**), **reconfigurar** el auricular/fallback con el asistente de detección (ON→OFF→ON, sin reinstalar), **deshabilitar/habilitar los Audio Enhancements del auricular** (UAC) y **salir**.

### 🔄 Si actualizo G HUB y deja de funcionar, ¿qué hago?

La API del WebSocket no es oficial y Logitech puede cambiarla. Revisa `AGENT.md` del repo para reconstruir el mecanismo y abre un issue.

### 📦 ¿Dónde está el log?

En `%LOCALAPPDATA%\PROX2AutoSwitch\autoswitch.log`.

### 🔁 ¿Puedo reinstalar sobre una instalación existente?

**Sí.** El instalador detiene la instancia anterior, vuelve a capturar los Item ID actuales y reemplaza la configuración. Además omite volver a descargar `svcl.exe` si ya está instalado.
