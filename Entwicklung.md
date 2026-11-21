# Entwicklung

## Projektstruktur

```text
app/
├── build.gradle                      AGP, SDK-Versionen, Versioncode
└── src/main/
    ├── AndroidManifest.xml           Berechtigungen, Activities, Service, Provider
    ├── java/at/fotoupload/app/
    │   ├── MainActivity.java         WebView, Navigation, Teilen, Downloads, Updatecheck
    │   ├── SettingsActivity.java     Serverprofile, QR-Scan, Verbindungstest
    │   ├── UploadService.java        Vordergrunddienst für Uploads
    │   └── CameraProvider.java       interner ContentProvider für Kameraaufnahmen
    └── res/                          Adapter-Symbol, Farben
build.gradle                          AGP 8.5.2 (apply false)
settings.gradle                       Repository-Modus, rootProject.name = FotoUpload
gradle/wrapper/                       Gradle 8.7
.github/workflows/android.yml         Build-CI
```

## Build-Konfiguration

| Feld | Wert |
| --- | --- |
| `applicationId` / `namespace` | `at.fotoupload.app` |
| `minSdk` | 26 (Android 8.0) |
| `targetSdk` / `compileSdk` | 35 |
| `buildToolsVersion` | 35.0.0 |
| `versionCode` / `versionName` | 10 / 1.6.1 |
| Gradle | 8.7 (Wrapper) |
| Android Gradle Plugin | 8.5.2 |
| Java (CI) | Temurin 17 |
| Abhängigkeit | `com.google.android.gms:play-services-code-scanner:16.1.0` |

Der UI-Code wird programmatisch in Java erstellt; es gibt keine XML-Layouts. `settings.gradle` erzwingt `RepositoriesMode.FAIL_ON_PROJECT_REPOS`.

## Klassen und Aufgaben

- **MainActivity** – WebView mit JavaScript und DOM Storage, User-Agent-Suffix `FotoUploadAndroid/1`, JS-Brücke `AndroidUpload.setActive(active, count)` für den Upload-Dienst, `WebChromeClient` für Dateiauswahl und Kamera, `DownloadManager` für Downloads mit Cookie-Übergabe, Offline-Ansicht, Update-Prüfung gegen `api.github.com`, Albumsauswahl beim Teilen per JavaScript (`querySelectorAll('.album-link')`).
- **SettingsActivity** – Validierung und Speicherung der Serveradresse, Profilnamen, Verlaufsliste, ML-Kit-QR-Scanner (nur QR-Code-Format, Autozoom), Verbindungstest über `/health?ready=1`.
- **UploadService** – Benachrichtigungskanal `foto_uploads`, Vordergrundbenachrichtigung bei aktivem Upload und Abschlussbenachrichtigung; `START_STICKY` während der Übertragung.
- **CameraProvider** – Nicht exportierter `ContentProvider` für `content://at.fotoupload.app.camera/capture.jpg`; Datei im App-Cache, Anzeigename `kamera.jpg`.

## Manifest-Besonderheiten

`usesCleartextTraffic="true"` erlaubt HTTP im lokalen Netz; `allowBackup="false"` deaktiviert App-Backups. Die App deklariert `SEND`- und `SEND_MULTIPLE`-Intent-Filter für `image/*` und `video/*`, damit sie als Ziel beim Teilen erscheint. Der `UploadService` nutzt `foregroundServiceType="dataSync"`.

## CI

`.github/workflows/android.yml` baut bei Push und Pull Request die Debug-APK. Der manuell gestartete Workflow `play-store.yml` verwendet ausschließlich hinterlegte Signatur-Secrets, baut ein Release-AAB und prüft dessen Signatur. Der Release-Build deaktiviert externe GitHub-APK-Updates automatisch.

## Lokaler Build

```bash
./gradlew assembleDebug
# APK: app/build/outputs/apk/debug/
```

Für einen Server auf dem Entwicklungsrechner im Emulator `http://10.0.2.2:8080` verwenden.

## Weiterführende Seiten

- [Android-App](https://github.com/ThomS263/foto_upload_offiziell_androidapp/wiki/Home)
- [Bedienung](https://github.com/ThomS263/foto_upload_offiziell_androidapp/wiki/Bedienung)
- [Entwicklung](https://github.com/ThomS263/foto_upload_offiziel/wiki/Entwicklung)
