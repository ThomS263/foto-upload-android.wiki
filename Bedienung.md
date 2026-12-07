# Bedienung

## Navigation

Die untere Leiste bietet jederzeit vier Buttons:

| Button | Funktion |
| --- | --- |
| ⌂ **Start** | Zur Server-Startseite zurückkehren |
| ↻ **Neu laden** | Aktuelle Seite neu laden |
| ⇧ **Warteschlange** | Wartende und fehlgeschlagene native Uploads anzeigen oder erneut versuchen |
| ⚙ **Einstellungen** | Serverprofile und Adresse verwalten |

Die Zurück-Taste navigiert im WebView, solange Seitenverlauf vorhanden ist; andernfalls wird die App beendet. Links zu anderen Hosts werden im Browser geöffnet.

## Serverprofile

In **Einstellungen** lassen sich Server als benannte Profile speichern, umbenennen, testen und entfernen:

- Textfeld **Name, z. B. Zuhause oder Familie**
- Textfeld **Serveradresse**
- Auswahlliste **Bisherige Server auswählen**
- **QR-Code scannen** übernimmt Scheme und Host einer gescannten Adresse
- **Speichern und öffnen**, **Verbindung testen**, **Profil aus Liste entfernen**, **Abbrechen**

Nach dem Speichern öffnet die App automatisch den gewählten Server. Profile werden lokal in `SharedPreferences` (`foto_upload_settings`) gespeichert: aktuelle Adresse unter `server`, die Liste unter `servers` und Namen unter `profile:<URL>`.

## Fotos und Videos hochladen

- In der Serveroberfläche **Fotos auswählen** antippen. Die Android-Dateiauswahl erlaubt die Mehrfachauswahl von Bildern und Videos.
- Für die Kameraaufnahme wird `MediaStore.ACTION_IMAGE_CAPTURE` mit einem internen `ContentProvider` (`content://at.fotoupload.app.camera/capture.jpg`) verwendet. Das Foto landet im Cache der App und wird anschließend übernommen.
- Aus anderen Apps teilen: **Teilen → Foto-Upload**. Die App liest `ACTION_SEND` bzw. `ACTION_SEND_MULTIPLE`, kopiert die Medien sofort in ihren privaten Speicher, fragt Album und Albumpasswort ab und übergibt die Einträge an WorkManager. Dadurch läuft der Upload unabhängig von der WebView und wartet bei fehlendem Netz automatisch.
- Während einer Übertragung meldet die Serveroberfläche an die App, dass ein Upload aktiv ist. Der **`UploadService`** läuft als Vordergrunddienst (`dataSync`) mit einer dauerhaften Benachrichtigung „Upload läuft" und meldet nach Abschluss „Upload abgeschlossen".

## Galerie und Downloads

Die Galerie und die Verwaltung sind die Oberfläche des Servers. Downloads werden über den Android-`DownloadManager` in den Ordner **Downloads** gespeichert, mit Abschlussbenachrichtigung. Cookies der Sitzung werden an den Download übergeben. Für ZIP-Downloads ist Foto-Upload Server **3.0.3 oder neuer** erforderlich; die App sendet dazu den User-Agent `FotoUploadAndroid/1`, damit der Server ein kurzfristiges Download-Ticket ausstellt.

## Offline-Fallback

Ist der Server nicht erreichbar, zeigt die App eine Seite **„Server nicht erreichbar"** mit den Optionen **Erneut versuchen** und **Serveradresse ändern**.

Die native Warteschlange bleibt bei App- und Geräteneustarts erhalten. Ein gerade unterbrochener Eintrag wird beim nächsten Worker-Lauf wieder auf „wartend“ gesetzt. Erfolgreich hochgeladene temporäre Kopien werden sofort gelöscht; dauerhaft abgelehnte Einträge können nach Korrektur des Kennworts erneut geteilt werden.

## Sprache und Bedienungshilfen

Alle nativen Texte sind auf Deutsch und Englisch vorhanden und folgen der Android-Systemsprache. Die untere Navigation besitzt eindeutige TalkBack-Namen, Überschriften sind als solche markiert und Passwort-, Profil- sowie Warteschlangendialoge können vollständig per Screenreader bedient werden.

## Berechtigungen

Die App benötigt `INTERNET`, `ACCESS_NETWORK_STATE`, `POST_NOTIFICATIONS` (ab Android 13 zur Laufzeit angefragt), `FOREGROUND_SERVICE` und `FOREGROUND_SERVICE_DATA_SYNC`. Cleartext-Traffic ist erlaubt, damit HTTP-Server im lokalen Netz funktionieren; für den Internetzugriff HTTPS verwenden.

## Weiterführende Seiten

- [Installation](https://github.com/ThomS263/foto-upload-android/wiki/Installation)
- [Oberfläche und Screenshots](https://github.com/ThomS263/foto-upload-android/wiki/Oberfläche-und-Screenshots)
- [Fehlerbehebung](https://github.com/ThomS263/foto-upload-android/wiki/Fehlerbehebung)
- [Entwicklung](https://github.com/ThomS263/foto-upload-android/wiki/Entwicklung)
- [Server-Bedienung](https://github.com/ThomS263/foto-upload/wiki/Bedienung)
