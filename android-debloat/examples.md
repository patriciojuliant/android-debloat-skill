# Ejemplo: Galaxy A24 SM-A245M/N (Argentina)

## Contexto

- Modelo: SM-A245M
- Operador/firmware: a24ub (Telefónica/Movistar típico)
- Android 16 + One UI 8 → actualización a One UI 8.5
- Objetivo: teléfono limpio para adulto mayor, sin cuenta Google forzada para streaming

## Incidente: home en blanco post factory reset

1. Panel de notificaciones funcionaba; no había launcher.
2. HOME resolvía a `com.dti.telefonica` (Digital Turbine / Telefónica).
3. Fix: habilitar One UI Home + desinstalar `com.dti.telefonica` para user 0.
4. Tras fix, HOME = `com.sec.android.app.launcher`.

## Resultado

- Promociones y Samsung opcional desinstalados para el usuario.
- Theme Center y Find My Mobile quedaron (protegidos).
- One UI 8.5 no restauró el bloat eliminado (revalidar siempre).
- Netflix/Paramount+: desestimados sin cuenta Google (sin APK de terceros).

## Comandos útiles del caso

```powershell
$adb = Join-Path $env:LOCALAPPDATA 'Android\platform-tools\adb.exe'

# Diagnóstico HOME
& $adb shell cmd package resolve-activity --brief -a android.intent.action.MAIN -c android.intent.category.HOME

# Reparar launcher
& $adb shell pm enable com.sec.android.app.launcher
& $adb shell pm uninstall -k --user 0 com.dti.telefonica
& $adb shell am start -a android.intent.action.MAIN -c android.intent.category.HOME

# Autofill antes de quitar Samsung Pass
& $adb shell settings get secure autofill_service
& $adb shell settings delete secure autofill_service
```
