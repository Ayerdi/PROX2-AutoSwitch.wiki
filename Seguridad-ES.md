# Seguridad — Español

## Modelo de privilegios

- El runtime normal se ejecuta **sin privilegios de administrador**.
- Cambiar la salida predeterminada no necesita elevación.
- Cambiar Windows Audio Enhancements lanza un helper puntual con **UAC**, realiza el cambio, verifica el resultado y termina.

## Descargas

El instalador obtiene SoundVolumeCommandLine (`svcl.exe`) desde NirSoft. El ZIP se valida contra un SHA-256 esperado antes de instalarlo. Si NirSoft publica otra versión y cambia el hash, el instalador **falla de forma segura**: no desactives esa comprobación sin verificar primero el hash oficial.

El instalador de una línea descarga la última release y exige también el asset `.sha256` correspondiente antes de extraerla.

## Logitech G HUB

El modo PRO X 2 utiliza un WebSocket local:

```text
ws://localhost:9010
```

No es una API pública/oficial de Logitech y puede cambiar en futuras versiones de G HUB. La conexión está limitada por timeouts y un fallo se trata como estado desconocido, no como “auricular apagado”.

## IDs y datos locales

`config.json` contiene `Item ID` de endpoints de audio del **equipo actual**. Son identificadores locales necesarios para apuntar a una salida, no secretos, y no deben copiarse entre máquinas.

El `deviceId` volátil de G HUB no se persiste; se vuelve a descubrir.

El repositorio y las releases no deberían contener GUIDs, tokens ni credenciales específicos de un usuario.

## Política fail-safe

Ante un estado `Unknown`, export CSV inválido, G HUB inaccesible o lectura no fiable, AutoSwitch **no cambia la salida**. Es preferible no actuar a interpretar un fallo como desconexión.

Consulta también [SECURITY.md](https://github.com/Ayerdi/PROX2-AutoSwitch/blob/main/SECURITY.md).
