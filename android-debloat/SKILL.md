---
name: android-debloat
description: >-
  Limpia bloatware preinstalado en Android (especialmente Samsung One UI) via ADB
  sin root, repara launchers rotos y deja el teléfono eficiente. Usar cuando el
  usuario pide limpiar un teléfono Android, quitar apps de fábrica, desinstalar
  Galaxy Store/Samsung Pass, optimizar con ADB USB, o preparar un celular para
  un adulto mayor.
---

# Android Debloat (ADB, sin root)

## Objetivo

Dejar un Android usable y rápido: funciones base intactas, sin promociones de operador/marca ni apps opcionales. Preferir `pm uninstall -k --user 0` (reversible). No root.

## Requisitos

1. Cable USB de datos (no solo carga).
2. En el teléfono: Opciones de desarrollador → **Depuración USB** → autorizar la PC.
3. En Windows, ADB en `%LOCALAPPDATA%\Android\platform-tools\adb.exe` (o PATH). Si no está, instalar [platform-tools](https://developer.android.com/tools/releases/platform-tools).

```powershell
$adb = Join-Path $env:LOCALAPPDATA 'Android\platform-tools\adb.exe'
& $adb devices -l
```

Si aparece `unauthorized`, el usuario debe aceptar el diálogo en el teléfono.

## Flujo

### 1. Diagnóstico

```powershell
& $adb shell getprop ro.product.model
& $adb shell getprop ro.product.manufacturer
& $adb shell getprop ro.build.version.release
& $adb shell getprop ro.build.version.oneui
& $adb shell cmd package resolve-activity --brief -a android.intent.action.MAIN -c android.intent.category.HOME
& $adb shell pm list packages -3 -i
```

### 2. Pantalla en blanco (launcher roto)

Causa frecuente post-reset: launcher promocional del operador (ej. `com.dti.telefonica`).

```powershell
& $adb shell pm enable com.sec.android.app.launcher
& $adb shell pm uninstall -k --user 0 com.dti.telefonica
& $adb shell am start -a android.intent.action.MAIN -c android.intent.category.HOME
```

Verificar HOME = `com.sec.android.app.launcher`.

### 3. Limpieza por capas

**Capa A — Promociones / operador:** desinstalar juegos, Temu, TikTok Lite, Facebook, Movistar, Digital Turbine, etc. (`pm list packages -3 -i`).

**Capa B — Samsung opcional:** ver [reference.md](reference.md). Galaxy Store, Themes, Samsung Pass, Visit In, Cloud, SmartThings, Game Launcher, AR Emoji, stubs Microsoft/Facebook, etc.

**Capa C — Protegidos:** `com.samsung.android.themecenter`, `com.samsung.android.fmm`. No se pueden quitar sin root; documentar y seguir.

**Nunca tocar:** launcher, dialer, messaging (o Google Messages si es default), camera, honeyboard, SystemUI, Settings, Play Services, Play Store, radio/NFC críticos, biometría base.

### 4. Eficiencia

```powershell
& $adb shell settings put global window_animation_scale 0.5
& $adb shell settings put global transition_animation_scale 0.5
& $adb shell settings put global animator_duration_scale 0.5
& $adb shell settings put global wifi_scan_always_enabled 0
& $adb shell settings put global ble_scan_always_enabled 0
& $adb shell settings put global mobile_data_always_on 0
& $adb shell settings put secure doze_always_on 0
```

### 5. Validación

```powershell
& $adb reboot
& $adb wait-for-device
# esperar sys.boot_completed=1
& $adb shell cmd role get-role-holders android.app.role.HOME
& $adb shell cmd role get-role-holders android.app.role.DIALER
& $adb shell cmd role get-role-holders android.app.role.SMS
```

Confirmar con el usuario: home, llamadas, SMS, cámara.

### 6. Post One UI update

Una OTA puede restaurar apps. Re-ejecutar capas A/B y validar.

## Streaming / Play Store

Netflix y Paramount+ no publican APK oficial directo. Sin cuenta Google, no sideloadear APKs de terceros. Ofrecer cuenta dedicada o desestimar.

## Idioma

Responder en español (Argentina).

## Referencias

- Listas de paquetes: [reference.md](reference.md)
- Caso Galaxy A24: [examples.md](examples.md)
