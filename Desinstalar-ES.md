# 🗑️ Desinstalar

> Elimina el proceso, el inicio automático y los archivos por completo.

---

## Opción A — Desde el paquete

```powershell
powershell.exe -ExecutionPolicy Bypass -File ".\Desinstalar-PROX2-AutoSwitch.ps1"
```

## Opción B — Desde la instalación

```powershell
powershell.exe -ExecutionPolicy Bypass -File "$env:LOCALAPPDATA\PROX2AutoSwitch\Desinstalar-PROX2-AutoSwitch.ps1"
```

---

## 🔍 Qué elimina

| Elemento | Detalle |
|----------|---------|
| **Proceso** | AutoSwitch en ejecución |
| **Inicio automático** | Acceso directo en la carpeta de Inicio |
| **Archivos** | `%LOCALAPPDATA%\PROX2AutoSwitch\` completo |

> **Nota:** G HUB y el dongle no se ven afectados.
