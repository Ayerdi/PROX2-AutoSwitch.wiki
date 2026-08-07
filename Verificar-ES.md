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

---

## 🧪 Prueba manual

| Paso | Acción | Resultado esperado |
|------|--------|--------------------|
| 1 | **Enciende** los PRO X 2 | — |
| 2 | Espera **~1–2 segundos** | Windows selecciona los **auriculares** |
| 3 | **Apágalos** | — |
| 4 | Espera **~3 segundos** (2 comprobaciones) | Windows selecciona la **salida alternativa** |

> Se requieren **dos respuestas vacías consecutivas** antes de considerar los auriculares apagados, para evitar cambios falsos por una respuesta puntual de G HUB.

---

## 📄 Log

```
%LOCALAPPDATA%\PROX2AutoSwitch\autoswitch.log
```

**Ejemplo esperado:**

```text
PRO X 2 AutoSwitch iniciado.
PRO X 2 detectado por G HUB: PRO X 2 Lightspeed Gaming Headset (dev...)
Conectado con G HUB.
Salida cambiada -> ...
```
