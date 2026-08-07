# FAQ

**### ¿Necesito administrador?**
No, el funcionamiento normal no requiere permisos de administrador.

**### ¿Puedo dejar el dongle conectado?**
Sí. El dongle LIGHTSPEED puede permanecer conectado; la señal se basa en el estado físico del auricular, no en la conexión USB.

**### ¿Cómo sabe el AutoSwitch si los auriculares están encendidos?**
Consulta el estado de batería del dispositivo en G HUB (`GET /battery/<deviceId>/state`): mientras está encendido devuelve `payload`; al apagarlo, no.

**### ¿Por qué hay un retraso al apagarlos?**
Se requieren dos comprobaciones consecutivas sin respuesta (~3 segundos) antes de cambiar a la salida alternativa, para evitar cambios falsos por una respuesta puntual de G HUB.

**### ¿Funciona con otros auriculares Logitech?**
No está garantizado: el patrón de batería se verificó con el PRO X 2 el 2026-08-07. El instalador busca automáticamente dispositivos que coincidan con "PRO X 2".

**### ¿Se puede configurar más de una salida alternativa?**
No. El instalador captura exactamente dos salidas: auriculares y alternativa.

**### Si actualizo G HUB y deja de funcionar, ¿qué hago?**
La API del WebSocket no es oficial y Logitech puede cambiarla. Revisa `AGENT.md` del repo para reconstruir el mecanismo, y abre un issue.
