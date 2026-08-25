# Preguntas frecuentes — Español

## ¿Funciona solo con Logitech PRO X 2?

No. Soporta tres vías de detección. `WindowsEndpoint` funciona con auriculares cuyo endpoint de salida de Windows refleja el estado físico; se validó con un **Jabra Evolve 65** (`Active` al conectar, `Unplugged` al apagar).

La **familia Logitech PRO X** (PRO X, PRO X 2, PRO X Wireless) usa el fallback `LogitechGHub` porque Windows mantiene su endpoint visible incluso cuando el auricular físico está apagado. El **Arctis Nova 5/5X** usa `SteelSeriesNova5`, leído directamente por HID.

## ¿Es universal para cualquier auricular inalámbrico?

No se promete eso. Es compatible cuando:

- Windows expone un cambio de estado útil, o
- existe un provider específico soportado (actualmente la familia Logitech PRO X vía G HUB, y el Arctis Nova 5/5X de SteelSeries por HID).

Si el wizard no puede demostrar un método compatible, no inventa uno.

## ¿El Arctis Nova 5/5X necesita SteelSeries GG?

No. AutoSwitch lee el estado físico del receptor por HID, así que no se requiere SteelSeries GG ni software de terceros.

## ¿Por qué Reconfigure tarda varios segundos?

Bluetooth/Core Audio puede tardar en reflejar `Active`/`Unplugged`, especialmente al volver a encender un dispositivo. El wizard usa polling con timeouts acotados en vez de una única lectura rápida.

## ¿Puede cambiar el Item ID de mi auricular?

Sí. Es un identificador local de Windows y no debe considerarse permanente. Puede cambiar tras drivers, reinstalación o recreación del endpoint Bluetooth.

## ¿Puedo copiar config.json a otro PC?

No. Contiene IDs de endpoints del equipo actual.

## ¿Necesita administrador?

No para el runtime ni para cambiar salidas. El toggle de Windows Audio Enhancements solicita UAC porque esa operación sí necesita elevación.

## ¿Qué pasa si G HUB está cerrado?

En `LogitechGHub` el estado se considera desconocido y AutoSwitch no debe cambiar la salida basándose en una lectura que no puede confirmar.

## ¿Qué significa Unknown?

`Unknown` significa que el estado no es fiable: error de lectura de Core Audio, endpoint `Disabled`, estado inesperado, fallo de G HUB, etc. La política es **no cambiar nada**.

## ¿Por qué hacen falta dos lecturas OFF?

Es debounce. Una única lectura vacía o transitoria no debe mandar el audio a los altavoces por error.

## ¿Puedo cambiar de auricular sin reinstalar?

Sí: bandeja → **Reconfigure...**. El wizard vuelve a seleccionar headset/fallback, valida `ON → OFF → ON`, determina el modo y recarga el worker.

## ¿Dónde está el log?

```text
%LOCALAPPDATA%\PROX2AutoSwitch\autoswitch.log
```

## ¿Qué versión debería usar?

Para usuarios normales, la última release estable de GitHub (actualmente v1.4.0).
