# MyWealth: Rücksprung-Seite für die Bankanmeldung

Diese Dateien werden nicht aus diesem Repository ausgeliefert, sondern in ein eigenes GitHub-Pages-Repository hochgeladen.

## Voraussetzung

Das Repository muss die User-Site `maherkheder3/maherkheder3.github.io` sein. Nur dort liegt die Domain-Wurzel, und Android liest `/.well-known/assetlinks.json` ausschließlich dort. Ein Projekt-Repository (`maherkheder3.github.io/<projekt>/`) funktioniert für den App Link nicht.

## Inhalt

| Datei | Zweck |
|---|---|
| `.nojekyll` | Verhindert, dass Jekyll `.well-known` ausblendet |
| `.well-known/assetlinks.json` | Verknüpft die Domain mit `de.mywealth.app` (App Link) |
| `mywealth/callback/index.html` | Fallback, falls der App Link nicht verifiziert ist: Schaltfläche "Zurück zu MyWealth" |

## Schritte

1. Repository `maherkheder3/maherkheder3.github.io` anlegen (öffentlich) und GitHub Pages auf den Branch `main`, Ordner `/ (root)` stellen.
2. Den Inhalt dieses Ordners (inklusive der versteckten Dateien `.nojekyll` und `.well-known/`) in die Wurzel des Repositories kopieren.
3. In `.well-known/assetlinks.json` sind die SHA-256-Fingerabdrücke von Debug und Release bereits eingetragen (siehe `docs/release.md`). Nicht benötigte Einträge entfernen.
4. Committen, pushen und warten, bis die Seite online ist.
5. Prüfen: `https://maherkheder3.github.io/.well-known/assetlinks.json` muss im Browser ohne Weiterleitung als JSON erscheinen.

## Redirect-URL bei Enable Banking

Im Enable-Banking-Control-Panel muss genau `https://maherkheder3.github.io/mywealth/callback` als Redirect-URL der Anwendung eingetragen sein. Wird eine andere URL über `ENABLE_BANKING_REDIRECT_URL` in der `.env` gesetzt, passen sich BuildConfig und App-Link-Filter automatisch an. Dann müssen auch Host und Pfad in diesen Dateien angepasst werden.

## Verifikation auf dem Gerät

```
adb shell pm verify-app-links --re-verify de.mywealth.app
adb shell pm get-app-links de.mywealth.app
```

Erwartet wird `maherkheder3.github.io: verified`. Steht dort `none` oder `legacy_failure`, ist die Datei nicht erreichbar oder der Fingerabdruck stimmt nicht mit dem installierten APK überein.

Manuell testen:

```
adb shell am start -a android.intent.action.VIEW -d "https://maherkheder3.github.io/mywealth/callback?code=x&state=y"
```

Bei verifiziertem App Link öffnet sich MyWealth direkt. Sonst erscheint die Fallback-Seite, deren Schaltfläche die App über `mywealth://callback` öffnet.
