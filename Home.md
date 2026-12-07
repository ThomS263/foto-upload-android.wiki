# Foto-Upload für Android – Start

Die Android-App ist die Begleit-App zum selbst betriebenen [Foto-Upload-Server](https://github.com/ThomS263/foto-upload). Beim ersten Start wird die eigene Serveradresse eingegeben; Alben, Upload, Galerie und Verwaltung werden anschließend vom eigenen Server geladen. Die App verbindet die Serveroberfläche mit nativen Android-Funktionen.

- Repository: <https://github.com/ThomS263/foto-upload-android>
- Aktuelle Version: **1.12.1** (`versionCode 18`)
- Unterstützte Android-Versionen: **Android 8.0 (API 26)** und neuer, Ziel-API 35
- Server: <https://github.com/ThomS263/foto-upload> (ZIP-Downloads benötigen Server ≥ 3.0.3)

![Einstellungen und Serverprofile](https://raw.githubusercontent.com/ThomS263/foto-upload-android/main/docs/screenshots/einstellungen.png)

## Funktionen

- Eigene Serverprofile mit Namen (z. B. „Zuhause", „Familie", „Verein"), Test und Auswahl zuvor verwendeter Server.
- Serveradresse per QR-Code übernehmen.
- Kameraaufnahme, Foto-/Videoauswahl aus der Mediathek, Galerie und Downloads.
- Teilen aus anderen Apps: **Teilen → Foto-Upload**, Album wählen und die Medien sofort in die native Offline-Warteschlange übernehmen.
- WorkManager lädt unabhängig von der WebView weiter, wartet automatisch auf eine Netzwerkverbindung und setzt unterbrochene Einträge fort. Kennwörter sind mit Android Keystore verschlüsselt.
- Vollständige deutsche und englische Oberfläche mit TalkBack-Beschriftungen für Navigation, Eingabefelder und Statusdialoge.
- Automatische Update-Prüfung gegen GitHub Releases in der GitHub-APK; der Google-Play-Build aktualisiert ausschließlich über Google Play.
- Verständliche Verbindungsdiagnose mit Erreichbarkeit, erkannter Serverversion und Hinweis auf HTTPS beziehungsweise lokales HTTP.

## Versionsgeschichte

| Version | Neuigkeit |
| --- | --- |
| 1.3 | Adaptives Android-Symbol für runde und quadratische Launcher |
| 1.4 | Serveradresse per QR-Code, mehrere gespeicherte Server, Teilen-Funktion |
| 1.5 | Update-Prüfung, native Albumauswahl beim Teilen, Upload-Dienst mit Benachrichtigung |
| 1.6 | Play-Store-Build, Datenschutzerklärung, Store-Metadaten und signierter AAB-Workflow |
| 1.6.1 | Getrennte Updatewege für GitHub-APK und Google Play sowie Signaturprüfung |
| 1.7 | Datenschutz- und Transportprüfung, klarere Sicherheitshinweise |
| 1.8 | Gehärtete Netzwerkregeln, signierte Releases und überprüfbare Prüfsummen |
| 1.9 | Gehärtetes WebView, sicherere Dateifreigabe und aktualisierte CI-Laufzeiten |
| 1.10 | Verbesserte Serverdiagnose mit Versions- und Transportanzeige |
| 1.11 | Modernisiertes Android-Buildsystem, echte Host-Policy-Tests und strengere Prüfung lokaler HTTP-Adressen |
| 1.12 | Native Offline-Warteschlange, WorkManager-Hintergrundupload, vollständige Übersetzung und TalkBack-Überarbeitung |
| 1.12.1 | Android-14+-Korrektur für den vorgeschriebenen Vordergrunddiensttyp `dataSync` |

## Weiterführende Seiten

- [Installation](https://github.com/ThomS263/foto-upload-android/wiki/Installation)
- [Bedienung](https://github.com/ThomS263/foto-upload-android/wiki/Bedienung)
- [Oberfläche und Screenshots](https://github.com/ThomS263/foto-upload-android/wiki/Oberfläche-und-Screenshots)
- [Fehlerbehebung](https://github.com/ThomS263/foto-upload-android/wiki/Fehlerbehebung)
- [Entwicklung](https://github.com/ThomS263/foto-upload-android/wiki/Entwicklung)
- [Google-Play-Veröffentlichung](https://github.com/ThomS263/foto-upload-android/wiki/Google-Play-Veröffentlichung)
