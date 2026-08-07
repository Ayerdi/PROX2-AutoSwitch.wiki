# Comprobar que funciona

## Verificador

```powershell
powershell.exe -ExecutionPolicy Bypass -File ".\Verificar-PROX2-AutoSwitch.ps1"
```

O la copia instalada:

```powershell
powershell.exe -ExecutionPolicy Bypass -File "$env:LOCALAPPDATA\PROX2AutoSwitch\Verificar-PROX2-AutoSwitch.ps1"
```

## Prueba manual

1. Enciende los PRO X 2.
2. Espera ~1–2 segundos. Windows debería seleccionar los auriculares.
3. Apágalos.
4. Tras dos comprobaciones consecutivas (~3 segundos), Windows debería seleccionar la salida alternativa.

Se requieren dos respuestas vacías consecutivas antes de considerar los auriculares apagados, para evitar cambios falsos por una respuesta puntual de G HUB.

## Log

```
%LOCALAPPDATA%\PROX2AutoSwitch\autoswitch.log
```

Ejemplo esperado:

```
PRO X 2 AutoSwitch iniciado.
PRO X 2 detectado por G HUB: PRO X 2 Lightspeed Gaming Headset (dev...)
Conectado con G HUB.
Salida cambiada -> ...
```
