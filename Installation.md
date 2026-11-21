# Installation

## APK installieren

Die aktuelle APK wird über GitHub Releases bereitgestellt:

[Aktuelle APK herunterladen](https://github.com/ThomS263/foto_upload_offiziell_androidapp/releases/latest/download/foto-upload-android.apk)

Bis zur Veröffentlichung im Google Play Store muss die Installation aus dem verwendeten Browser einmalig erlaubt werden (Android-Einstellung „Unbekannte Apps installieren"). Beim ersten Start öffnet sich automatisch die Einstellungsseite zur Eingabe der Serveradresse.

## In Android Studio öffnen

Voraussetzungen: Android SDK Platform **35**, Build-Tools **35.0.0**, Android Gradle Plugin **8.5.2**, Gradle **8.7** (Wrapper), JDK **17**.

```bash
git clone https://github.com/ThomS263/foto_upload_offiziell_androidapp.git
cd foto_upload_offiziell_androidapp
./gradlew assembleDebug
```

Die Debug-APK liegt anschließend unter `app/build/outputs/apk/debug/`. Das Projekt kann alternativ direkt in Android Studio geöffnet und auf einem Gerät oder Emulator gestartet werden.

## Serveradresse eingeben

1. **Einstellungen** öffnen (erster Start oder untere Leiste).
2. Vollständige Adresse eingeben, z. B. `https://fotos.example.org` oder `http://192.168.1.20:8080`.
3. Optional einen Profilnamen vergeben, z. B. „Zuhause".
4. **Verbindung testen** aufrufen. Die App fragt `/health?ready=1` ab und meldet „Server ist erreichbar" bei HTTP 200.
5. **Speichern und öffnen** wählen; die App lädt den Server sofort.

Zulässig sind nur `http` und `https` mit Host, ohne Benutzerinformationen, ohne Pfad (außer `/`), ohne Query und ohne Fragment.

## Emulator

Für einen Server des Entwicklungsrechners im Android-Emulator:

```text
http://10.0.2.2:8080
```

Auf einem echten Gerät muss die eingetragene Serveradresse aus dem jeweiligen Netz erreichbar sein. Für den Zugriff über das Internet ist HTTPS empfohlen; HTTP ist für Server im eigenen Netzwerk vorgesehen.

## Aktualisieren

Ab Version 1.5 prüft die App beim Start den GitHub-Release-Endpunkt. Ist eine neuere Version verfügbar, erscheint ein Dialog mit dem Button **APK herunterladen**, der die Releaseseite öffnet. Die Prüfung ist optional; ohne Netzwerk bleibt die App nutzbar.

## Weiterführende Seiten

- [Bedienung](https://github.com/ThomS263/foto_upload_offiziell_androidapp/wiki/Bedienung)
- [Fehlerbehebung](https://github.com/ThomS263/foto_upload_offiziell_androidapp/wiki/Fehlerbehebung)
- [Installation](https://github.com/ThomS263/foto_upload_offiziel/wiki/Installation)
