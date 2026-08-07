# Seguridad

## API no oficial

El WebSocket de G HUB (`ws://localhost:9010`) **no es una API oficial de Logitech**. Es una interfaz local usada por proyectos de terceros. Logitech puede cambiarla en futuras versiones de G HUB. Si el AutoSwitch deja de funcionar tras una actualización, revisa `AGENT.md` del repo para conocer el mecanismo y cómo reconstruirlo.

## Descarga de NirSoft

El instalador descarga `svcl-x64.zip` desde NirSoft y **verifica su SHA-256** antes de ejecutarlo. Si NirSoft publica una versión nueva, el hash cambia y el instalador **falla de forma segura** (no ejecuta nada). No desactives esa comprobación.

Para reportar una vulnerabilidad: consulta `SECURITY.md` del repo.
