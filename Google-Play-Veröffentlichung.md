# Google-Play-Veröffentlichung

## Einmalig

1. In der Play Console eine App mit Paketnamen `at.fotoupload.app` anlegen.
2. App-Signierung durch Google Play aktivieren und einen eigenen Upload-Schlüssel erzeugen.
3. Den Schlüssel offline sichern.
4. In GitHub die Secrets `PLAY_KEYSTORE_BASE64`, `PLAY_STORE_PASSWORD`, `PLAY_KEY_ALIAS` und `PLAY_KEY_PASSWORD` anlegen.
5. Datenschutzerklärung, Supportkontakt und Daten-Sicherheitsformular ausfüllen.

## Release erzeugen

1. `versionCode` und `versionName` erhöhen.
2. Tests und den normalen Android-Build abwarten.
3. Unter **Actions → Play-Store-Bundle erstellen → Run workflow** den signierten Build starten.
4. Das Artefakt `foto-upload-play-bundle` herunterladen.
5. Das AAB zuerst in den internen Test der Play Console hochladen.
6. Installation, Update, Teilen, Kamera, Hintergrund-Upload und Benachrichtigungen testen.
7. Danach geschlossenen Test und erst anschließend Produktion verwenden.

Für jede spätere Version muss der `versionCode` größer sein. Niemals den Upload-Schlüssel oder Passwörter committen.
