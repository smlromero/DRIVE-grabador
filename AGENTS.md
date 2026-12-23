# AGENTS.md - DRIVE-grabador (Fase 1)

## 1. Reglas obligatorias
- Responder siempre en **espanol claro y natural**.
- **Antes de cada llamada a herramienta que pida permiso** (terminal/shell), explicar en mensaje visible que se solicita y para que sirve.
- Nunca subir `config.json`, `rclone.conf`, `*.exe`, `*.log`, `*.mp4`, `*.csv`, `*.env`, `client_secret*.json` ni credenciales.
- El contrato de carpetas, nombres MP4 y CSV con el analizador (`Negocio-IA`) esta en `docs/CONTRATO_ARCHIVOS.md`; no modificar sin coordinar ambos repositorios.

## 2. Entorno de produccion (laptop de tienda)
- **Hardware:** AMD Ryzen 3 3250U, **4 GB RAM** (`3.4 GB` utilizables), disco `D:` con almacenamiento temporal (`~296 GB` libres).
- **SO / usuarios:** Windows 10 Pro con `samuel` (admin) y `Tienda` (operacion diaria). Mantener consumo ultraligero.
- **Ruta desplegada:** `D:\Grabaciones_Negocio\_app\` (compilado con `build.ps1` en `.NET Framework 4` WinExe).

## 3. Componentes y reglas invariables
- **`TapoGrabador.exe`** (`TapoGrabador.cs` + `TapoCommon.cs`):
  - Mutex global multiusuario `Global\TapoNegocioGrabadorMutex` (permiso `Everyone`).
  - Evita suspension con `SetThreadExecutionState(ES_CONTINUOUS | ES_SYSTEM_REQUIRED)`.
  - `ffmpeg.exe` (`9.0.2-essentials_build`): copia directa `-c:v copy` (H.264 2K `2304x1296`) + `AAC 16 kHz` (`64k`).
  - Horario `AUTO`: Lun-Vie `05:30-22:30`; Sab-Dom `24 h`. Bloques de `30 min` (`1800s`, `-segment_atclocktime 1`).
- **`TapoPanel.exe`** (`TapoPanel.cs` + `TapoCommon.cs`):
  - Panel en espanol (`AUTO`, `FORCE_ON`, `FORCE_OFF`), VLC `--live` y `--live-lite` (`stream2` sin afectar la grabacion `2K`).
  - Inicio automatico en carpeta `Startup` de ambos usuarios.
- **`rclone.exe`** (`v1.76.1`):
  - Prioridad `BelowNormal`, flags ligeros (`--transfers 1 --checkers 1 --drive-chunk-size 16M --buffer-size 8M`) hacia `gdrive:Grabaciones_Negocio/YYYY-MM-DD/` (`scope=drive.file`).
  - Actualiza `subido_drive` (`PENDIENTE` -> `SI`) y limpia `.mp4` > **7 dias** solo si `subido_drive == "SI"` (emergencia: `20 GB` libres).