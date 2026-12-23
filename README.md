# DRIVE-grabador

Grabador ligero en C# (`.NET Framework 4`) para Windows 10 pensado para equipos modestos (4 GB RAM). Captura video H.264 2K y audio AAC desde una camara **TP-Link Tapo C210** mediante `ffmpeg`, ordena los bloques en carpetas por fecha y los respalda automaticamente en **Google Drive** con `rclone`.

Este proyecto corresponde a la **Fase 1** y se integra con **`Negocio-IA`** (analizador en Python/OCI ARM) unicamente a traves de Google Drive segun `docs/CONTRATO_ARCHIVOS.md`.

## Contenido del repositorio
- `TapoCommon.cs` - Logica compartida de configuracion, rutas e indices.
- `TapoGrabador.cs` - Proceso en segundo plano sin consola (`TapoGrabador.exe`).
- `TapoPanel.cs` - Panel visual de estado, control de modo y acceso a VLC (`TapoPanel.exe`).
- `build.ps1` - Script de compilacion local con `.NET Framework 4`.
- `config.example.json` - Plantilla de configuracion sin credenciales.
- `docs/CONTRATO_ARCHIVOS.md` - Contrato de carpetas, nombres MP4 y columnas CSV con `Negocio-IA`.
- `AGENTS.md` - Contexto operativo y reglas del proyecto.

## Requisitos en Windows
- `.NET Framework 4` (incluido en Windows 10).
- `ffmpeg.exe` (`9.0.2-essentials_build`).
- `rclone.exe` (`v1.76.1`) configurado con acceso a Google Drive (`scope=drive.file`).
- `VLC` (opcional, para vista en vivo desde `TapoPanel.exe`).

## Compilacion y configuracion basica
1. Copia `config.example.json` a `config.json` y completa los datos de tu camara y rutas locales (nunca subas `config.json` ni `rclone.conf` a Git).
2. Ejecuta `.\build.ps1` desde PowerShell para compilar `TapoGrabador.exe` y `TapoPanel.exe`.