# Fehlerbehebung

| Problem | Mögliche Ursache | Lösung |
| --- | --- | --- |
| „Server nicht erreichbar" | Falsche Adresse, Server aus, anderes Netz | Unter **Einstellungen → Verbindung testen** prüfen. Der Test fragt `/health?ready=1` ab und erwartet HTTP 200. |
| Verbindungstest schlägt auf dem Emulator fehl | `localhost` zeigt auf den Emulator | `http://10.0.2.2:8080` für einen Server des Entwicklungsrechners verwenden. |
| HTTP-Adresse wird abgelehnt | Ungültiges Format | Nur `http`/`https` mit Host, ohne Pfad, Query, Fragment oder Benutzername angeben, z. B. `https://fotos.example.org`. |
| HTTPS im eigenen Netz funktioniert nicht | Zertifikat nicht vertrauenswürdig | Ein gültiges Zertifikat verwenden oder für das lokale Netz HTTP nutzen. |
| QR-Scanner startet nicht | Google Play Services / ML Kit nicht verfügbar | QR-Code manuell erfassen und die Adresse direkt eintippen. |
| „Dieser QR-Code enthält keine gültige Serveradresse" | QR-Code enthält einen Albumlink oder anderen Inhalt | Es muss die Basisadresse des Servers im QR-Code stehen (Scheme + Host). |
| Installieren der APK nicht möglich | Unbekannte Quellen blockiert | In den Android-Einstellungen die Installation aus dem verwendeten Browser einmalig erlauben. |
| Keine Benachrichtigung beim Upload | `POST_NOTIFICATIONS` nicht erteilt (Android 13+) | Berechtigung in den App-Einstellungen erteilen; die App fragt sie beim Start an. |
| Geteilte Dateien erscheinen nicht | App wurde nicht als Ziel ausgewählt oder Album nicht geöffnet | **Teilen → Foto-Upload** verwenden, Album auswählen, ggf. anmelden und **Fotos auswählen** antippen. |
| Kein Album in der Auswahl | Startseite noch nicht geladen oder kein Album vorhanden | Kurz warten, Seite neu laden oder in der Verwaltung zuerst ein Album anlegen. |
| ZIP-Download bricht ab | Server älter als 3.0.3 | Server auf mindestens 3.0.3 aktualisieren (aktuell 3.1.1). |
| „App-Update verfügbar" erscheint dauerhaft | GitHub nicht erreichbar oder Versionsvergleich | Dialog mit **Später** schließen; die App bleibt voll nutzbar. Aktuelle APK manuell von GitHub Releases installieren. |
| Profil lässt sich nicht entfernen | Adresse weicht von der gespeicherten ab | Die aus der Auswahlliste stammende Adresse unverändert lassen und erneut versuchen. |

## Weiterführende Seiten

- [Installation](https://github.com/ThomS263/foto_upload_offiziell_androidapp/wiki/Installation)
- [Bedienung](https://github.com/ThomS263/foto_upload_offiziell_androidapp/wiki/Bedienung)
- [Fehlerbehebung](https://github.com/ThomS263/foto_upload_offiziel/wiki/Fehlerbehebung)
