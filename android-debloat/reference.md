# Paquetes Samsung / operador (referencia)

Usar `pm uninstall -k --user 0 <paquete>` salvo indicación contraria. Si falla con `DELETE_FAILED_INTERNAL_ERROR` o `SecurityException`, intentar `pm disable-user --user 0` o documentar como protegido.

## Operador / promociones (ej. Argentina Telefónica)

| Paquete | Notas |
|---------|--------|
| `com.dti.telefonica` | Puede secuestrar HOME tras factory reset |
| `com.services.movistar.ar` | App operador |
| `com.block.juggle` | Juego preinstalado |
| `com.einnovation.temu` | Temu |
| `ar.onvideo` | OnVideo |
| `com.zhiliaoapp.musically.go` | TikTok Lite |
| `ar.com.terabox.androidsync` | TeraBox |
| `com.king.candycrushsaga` | Candy Crush |
| `com.facebook.katana` | Facebook |
| `com.facebook.appmanager` | Stub Facebook |
| `com.facebook.services` | Stub Facebook |
| `com.facebook.system` | Stub Facebook |
| `com.microsoft.skydrive` | OneDrive |
| `com.microsoft.appmanager` | Link to Windows / Microsoft |

## Samsung opcional (seguro quitar para uso básico)

| Paquete | Notas |
|---------|--------|
| `com.sec.android.app.samsungapps` | Galaxy Store |
| `com.samsung.android.themestore` | Galaxy Themes |
| `com.samsung.android.samsungpass` | Samsung Pass |
| `com.samsung.android.samsungpassautofill` | Autofill Pass (limpiar autofill_service antes) |
| `com.samsung.android.ipsgeofence` | Visit In |
| `com.samsung.android.spayfw` | Samsung Pay framework |
| `com.samsung.android.scloud` | Samsung Cloud |
| `com.samsung.android.mobileservice` | Samsung account services auxiliares |
| `com.samsung.android.service.stplatform` | SmartThings platform |
| `com.samsung.android.app.routines` | Modes & Routines |
| `com.samsung.android.app.reminder` | Reminder |
| `com.samsung.android.app.aodservice` | Always On Display |
| `com.samsung.android.app.sharelive` | Quick Share / compartir |
| `com.samsung.android.smartmirroring` | Smart View |
| `com.samsung.android.allshare.service.mediashare` | AllShare |
| `com.samsung.android.mdecservice` | Continuity / multi-device |
| `com.samsung.android.mdx` | MDX |
| `com.samsung.android.mdx.kit` | MDX kit |
| `com.samsung.android.app.parentalcare` | Parental |
| `com.samsung.storyservice` | Gallery stories |
| `com.samsung.android.game.gamehome` | Game Launcher |
| `com.samsung.android.game.gametools` | Game Tools |
| `com.samsung.android.game.gos` | Game Optimizing Service (a veces solo disable) |
| `com.samsung.gpuwatchapp` | GPU Watch |
| `com.samsung.android.aremoji` | AR Emoji |
| `com.samsung.android.aremojieditor` | AR Emoji editor |
| `com.samsung.android.visualars` | AR visual |
| `com.sec.android.mimage.avatarstickers` | Stickers avatar |
| `com.samsung.android.stickercenter` | Sticker center |
| `com.samsung.android.app.dressroom` | Dress room |
| `com.samsung.android.dynamiclock` | Dynamic Lock |
| `com.samsung.android.app.watchmanagerstub` | Wearable stub |
| `com.samsung.accessory.budsunitemgr` | Buds |
| `com.samsung.android.forest` | Digital Wellbeing Samsung |
| `com.samsung.android.smartsuggestions` | Smart suggestions |
| `com.samsung.android.rubin.app` | Customization Service |
| `com.samsung.android.beaconmanager` | Beacon |
| `com.samsung.android.app.dofviewer` | DoF viewer |
| `com.samsung.android.widget.pictureframe` | Widget |
| `com.sec.android.widgetapp.easymodecontactswidget` | Easy mode widget |
| `com.samsung.android.app.taskedge` | Edge panels tasks |
| `com.samsung.android.service.peoplestripe` | People edge |
| `com.sec.android.easyMover` | Smart Switch |
| `com.samsung.android.easysetup` | Easy setup |
| `com.samsung.android.mcfserver` | Multi Connectivity Framework |
| `com.samsung.android.mcfds` | MCF |
| `com.samsung.android.callbgprovider` | Call background |
| `com.samsung.android.callassistant` | Call assistant |
| `com.samsung.android.setting.multisound` | Multisound |
| `com.samsung.android.app.clipboardedge` | Clipboard edge |
| `com.samsung.android.wallpaper.live` | Live wallpaper |
| `com.samsung.android.audiomirroring` | Audio mirroring |
| `com.samsung.android.inputshare` | Input share |
| `com.samsung.android.aware.service` | Aware |
| `com.samsung.android.smartcallprovider` | Smart call |
| `com.samsung.android.mapsagent` | Maps agent |
| `com.samsung.android.visual.cloudcore` | Visual cloud |
| `com.samsung.android.dqagent` | Device Quality |
| `com.samsung.android.knox.analytics.uploader` | Knox analytics |
| `com.samsung.knox.securefolder` | Secure Folder (opcional) |
| `com.mygalaxy.service` | My Galaxy (a veces bloqueado) |

## Protegidos (no desinstalables / no disable)

| Paquete | Notas |
|---------|--------|
| `com.samsung.android.themecenter` | Theme Center — protegido |
| `com.samsung.android.fmm` | Find My Mobile — protegido |

## Esenciales (NO quitar)

| Paquete | Rol |
|---------|-----|
| `com.sec.android.app.launcher` | One UI Home |
| `com.samsung.android.dialer` | Teléfono |
| `com.samsung.android.messaging` / `com.google.android.apps.messaging` | SMS (según default) |
| `com.sec.android.app.camera` | Cámara |
| `com.samsung.android.honeyboard` | Teclado |
| `com.android.settings` | Ajustes |
| `com.android.systemui` | SystemUI |
| `com.google.android.gms` | Play Services |
| `com.android.vending` | Play Store |

## Restaurar un paquete

```powershell
& $adb shell cmd package install-existing <paquete>
```
