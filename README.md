# Lumen Pause — HUD & Android Bridge (`lumen-round2-hud-bridge`)

Puente Android y registro de validación en hardware para **Lumen Pause** (`app.lumenpause`, `versionName=0.1.3`, `versionCode=5`) sobre **Samsung Galaxy A16 (`SM-A165M`)**, operado desde Termux y ADB en el nodo local.

## Vinculación del ecosistema
- **Experiencia / narrativa previa:** `Thrumanshow/smartspectra-round2-experience`
- **Repositorio actual (APK + HUD bridge):** `Thrumanshow/lumen-round2-hud-bridge`
- **Espejo / documentación de artefactos:** `Thrumanshow/android-apk`

## Arquitectura y privacidad
- Procesamiento de cámara orientado a la APK nativa; GitHub Pages se reserva para documentación y no captura vídeo.
- `enableTelemetry = false` y `imageOutputEnabled = false`; sin almacenamiento de biometría cruda.
- Claves Presage fuera del repositorio (por ejemplo, `$HOME/.config/smart-spectra-round2/presage.properties`).

## Trazabilidad de artefactos (no mezclar hashes)
- **Snapshot `91acd1f` (`102627620` bytes):** `9830e7517aa0ad1b2aa965d1b3c67316a792867990381aea0b6490aabae550d2`
- **Debug local (`android/app/build/outputs/apk/debug/app-debug.apk`):** `a51d4e99e3693736b658aadfb84d8654675f0acaa501fc41ae6a883fa3f3774c`
- **Release `v0.1.2` (referencia histórica):** `bcd0b935663adf6d7d20e53fd831d5714689799b90c397878b62cb8304715bfb`

## Estado real y pendientes
- Validación de instalación/arranque vía ADB inalámbrico en `SM-A165M`.
- Pendiente estabilizar el flujo continuo de cámara/diagnóstico en `91acd1f` (se ha observado caída/ausencia de proceso activo tras el arranque) y la actualización desde la propia APK.
- Remotos independientes: GitHub (`hud-github` / `github` por SSH) y Gitea local (`http://127.0.0.1:3001` por HTTP).
