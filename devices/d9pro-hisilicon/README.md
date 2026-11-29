# D9 PRO 5G (HiSilicon, Android 9 real, 1 GB) — optimización del 2026-11-17

Caja genérica. El fingerprint dice `google/walley/eros-p1:10/D9PRO5G ... userdebug/test-keys` y `getprop` dice Android 12.1,
pero `ro.build.version.sdk` = 28 (Android 9). 1 GB de RAM, 1920×1080 a 320 dpi, `armeabi-v7a`, `ro.adb.secure` vacío.
**ADB por Wi-Fi en el puerto 3222**, no el 5555 (aparece por `adb mdns services`). `adb root`/`remount` funcionan (userdebug).
`install.ps1` traía `:5555` fijo (en esta caja se instaló a mano); ahora acepta `-Port 3222`.

## Lo que se encontró
- **`com.lz.sysplugin` 2.125**: app de sistema (uid `system`) con `INSTALL_PACKAGES`/`DELETE_PACKAGES`, empaquetada con libjiagu
  (ofuscada, no se pudo leer su código). Mantenía ~25 conexiones permanentes del uid `system` a puertos 107–197 (mismo
  patrón que el proxy de la TV BOX-3). Al desactivarla bajaron a 0. Es la que instaló `com.android.tvh`.
- **`com.android.tvh` 1.9**: servicio de accesibilidad de anuncios (Zeasn, SDK de Google Ads, servidor `nietv.ahd2020.com`).
  Instalado por sysplugin el 2026-11-04.
- **No se analizó** el contenido real de sysplugin: la atribución se basa en que las conexiones cayeron a 0 al apagarla.

## Qué se quitó (todo borrado de `/system` o desinstalado; reinicio comprobado)
`com.lz.sysplugin`, `com.android.tvh`, `com.example.himac`, `com.dyos.factorytest` (no se abrió), Kodi, Chrome, AirPlay, YouTube TV,
`HiMusic`, `HiGalleryL`, `HiFileManager`, `BasicDreams`, `PrintSpooler`, `HTMLViewer`, `Traceur`, `WallpaperBackup`,
`BackupRestoreConfirmation`, `SharedStorageBackup`, `GoogleBackupTransport`, `GoogleOneTimeInitializer`, `GooglePartnerSetup`,
`GoogleContactsSyncAdapter`, `PlayAutoInstallConfig` y el launcher de fábrica `X96miniLauncher` (`com.droidlogic.mboxlauncher`;
el firmware lo reactivaba tras reiniciar, por eso se borró).

## Qué se dejó a propósito
- **Play Store y Play Services activos** (pedido del usuario; el procedimiento del repo los apaga). Se abre bien (pantalla de login).
- `com.android.webview` (66) es el WebView del sistema: se dejó.
- `com.hisilicon.android.hiRMService` (persistente, uid `system`, con `INSTALL_PACKAGES`): servicio del fabricante del chip, no se probó apagado.
- `HiVideoPlayer`, `HiPQTools`, proveedores y `com.android.tv.settings`.
- No se aplicó la corrección H.264 (es para el `libstagefright` del RK322x).

## Apps y launcher
Downloader 1.5.1-ForGoogleAndroidDevices y TizenTube 2.0.3 ya estaban instalados (no se corrieron los instaladores del repo).
Launcher propio instalado como Home; `DOCK` = IPTV JGX (si se instala), TizenTube, Downloader, Play Store, Ajustes.
`com.android.tv.quicksettings` se agregó a `HIDDEN`. Animaciones a 0.5.

## Respaldo y restauración
Los APK de sysplugin, tvh, hiRMService, himac, factorytest, YouTube TV, Kodi, Chrome, AirPlay, HiMusic, HiGallery, HiFileManager,
HiVideoPlayer, HiPQTools y el launcher de fábrica están en `E:\Proyectos\IPTV\tv-backup-d9pro\apks` (fuera del repo), junto con
`packages-f.txt`, `getprop.txt` y los ajustes. Por pedido del usuario **no se respaldaron las carpetas completas de `/system`**
y no hay `restore.ps1`: lo borrado de `/system` solo se recupera reinstalando esos APK o con el firmware original.

## Segunda caja del mismo modelo (192.168.1.13, 2026-11-17) — diferencias
- Mismo ADB en el 3222. `remount` falla ("/ superblock failed"): `/system` está como `/dev/root` y el bloque `mmcblk0p17` viene en
  solo lectura. Con `adb root` + `blockdev --setrw /dev/block/mmcblk0p17` + `mount -o rw,remount /` se puede borrar (se revierte al reiniciar).
- Traía más software ajeno: `com.hivendor.android.hiRMService` (**servicio de accesibilidad** activo, con `INSTALL_PACKAGES` y
  `WRITE_SECURE_SETTINGS`; seguía vivo tras `pm disable-user` y volvió a poner sysplugin/tvh y su entrada en
  `enabled_accessibility_services` antes de borrarle la carpeta), `com.androidytx.store` y `com.hpplay.happyplay.aw` (con
  `INSTALL_PACKAGES`). En `/system/preinstall` hay 288 MB de apps (Netflix, Disney, Chrome, Kodi...) que instala `preinstall.sh`
  en el primer arranque; se borró la carpeta.
- Orden que funcionó: apagar → desinstalar usuario → borrar de `/system` (incluido `HiRMService`) → desinstalar de nuevo lo que
  reapareció → vaciar `enabled_accessibility_services` → arranque en frío → comprobar.
- `Tubesky.apk` es el Play Store (`com.android.vending`) con otro nombre: firma moderna arrancada, versión vieja; el que corre
  (actualizado en `/data/app`) lleva la firma real de Google. No se encontró nada dañino en la copia de sistema (análisis parcial).
- **Reiniciar por adb deja la caja sin Wi-Fi**: hay que desenchufarla y volver a enchufarla.

## Tercera caja (192.168.1.14) y TizenTube
- `pm uninstall` de un paquete que era app de sistema **actualizada** revierte a la copia de `/system`; si después se borra esa carpeta,
  la actualización de `/data/app` sigue viva como app normal (aquí `sysplugin`, que al arrancar reinstalaba `tvh`). Orden correcto:
  borrar de `/system` → volver a `pm uninstall` de los dos → arranque en frío → comprobar.
- **TizenTube (2.0.2 y 2.0.3) abre pero no reproduce video en esta caja**: Cobalt pide un decodificador seguro
  (`Failed to find decoder: mime=video/avc|vp9, mustSupportSecure=true`) y la caja no tiene TEE (`ro.media.hp.drm.tee=false`).
  Cambiar "Códec de Video Preferido" a AVC1 no ayuda. El usuario decidió dejarlo así; alternativa sin probar: SmartTube.

## Pendiente
- Cerrar ADB: desactivar Depuración USB y reiniciar; `Test-NetConnection 192.168.1.12 -Port 3222` debe fallar.
- Sonido, control remoto y reproducción de video no se probaron con la tele (solo capturas de pantalla).
