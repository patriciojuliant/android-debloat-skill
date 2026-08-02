# android-debloat-skill

Skill de Cursor para limpiar bloatware en Android (Samsung One UI) vía ADB **sin root**.

## Contenido

```
android-debloat/
  SKILL.md       # Instrucciones del agente
  reference.md   # Listas de paquetes
  examples.md    # Caso Galaxy A24
```

## Instalar el skill en Cursor

### Opción A — skill personal (recomendado)

Copiá la carpeta a:

```
%USERPROFILE%\.cursor\skills\android-debloat\
```

### Opción B — clon del repo

```powershell
git clone https://github.com/patriciojuliant/android-debloat-skill.git
Copy-Item -Recurse .\android-debloat-skill\android-debloat $env:USERPROFILE\.cursor\skills\android-debloat
```

## Uso

En Cursor, pedí algo como:

- "Limpiá este Android por USB con ADB"
- "Sacá Galaxy Store y Samsung Pass sin romper el teléfono"
- "El Galaxy quedó con pantalla en blanco después del reset"

## Seguridad

- Solo `pm uninstall -k --user 0` / `disable-user` (reversible).
- No root, no flash, no APKs de terceros.
- No tocar dialer, cámara, launcher, Play Services ni SystemUI.

## Licencia

Uso personal / documentación. Usá bajo tu propio riesgo en cada dispositivo.
