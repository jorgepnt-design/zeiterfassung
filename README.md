# Zeiterfassung

Statische Web-App zur Arbeitszeiterfassung auf Basis des bisherigen Excel-Makros.

## Funktionen

- Eingabe von `Kommt` und `Geht`
- Optionaler zweiter Zeitblock
- Eintragen von `Urlaub`, `Gleittag`, `Krank` und `Feiertag`, auch fuer mehrere Tage auf einmal
- Mehrtages-Eintraege fuer Urlaub/Gleittag/Krank/Feiertag speichern nur Montag bis Freitag
- Monats-Kalender mit farblicher Anzeige von Urlaub, Gleittagen, Krankheitstagen und Feiertagen
- Gesetzliche Feiertage in Hessen werden automatisch berechnet und im Kalender angezeigt (kein Soll im Gleitzeitsaldo)
- Abwesenheitsuebersicht pro Jahr: Urlaub, Gleittage und Krankheitstage als Zeitraeume, genommen und geplant
- Schulferien in Hessen sind im Kalender markiert (feste Termine bis Sommer 2030, Liste `SCHOOL_HOLIDAYS` in `app-original.html`)
- Berechnung der Gesamt-Anwesenheit
- SAP-aehnliche Pausenbewertung passend zu den geprueften ESS-Beispielen
- Netto-Zeit wird ab mehr als `9,99 h` rot hervorgehoben
- CSV-Export für Excel
- Gleitzeitsaldo: Startwert plus taegliche Differenz zum Soll von 7,5 h (37,5 h/Woche), Gleittag zieht 7,5 h ab, Feiertag ohne Soll, manuell korrigierbar
- App-Icon und Web-App-Manifest für Installation auf Handy/Desktop
- Cloud-Speicherung mit Firebase Auth und Firestore
- Konto-Login nur fuer eigene Cloud-Daten und Zugriff von mehreren Geraeten
- Passwort-Reset per E-Mail

## Zeitberechnung

- Einzelner Arbeitsblock ueber 6 Stunden wird auf maximal 6,00 Netto-Stunden begrenzt.
- Bei zwei Arbeitsbloecken wird die tatsaechliche Pause gegen eine 45-Minuten-Pausenbewertung gerechnet.
- Wenn der erste Block ueber 6 Stunden dauert und ab 14:00 endet, werden mindestens 30 Minuten bewertet.
- Der Abzug reduziert kurze Tage nicht unter 6,00 Netto-Stunden.

## Nutzung

Die App liegt in `index.html` und kann direkt im Browser geöffnet werden.

Für GitHub Pages:

1. Dateien in das Repository `jorgepnt-design/zeiterfassung` hochladen.
2. In GitHub unter `Settings > Pages` die Quelle `GitHub Actions` auswählen.
3. Nach dem Push auf `main` wird die App automatisch veröffentlicht.

## Firebase

Die App nutzt das Firebase-Projekt `arbeitsapp-3364c`.

In Firebase Authentication müssen E-Mail/Passwort-Anmeldungen aktiviert sein. Außerdem muss die GitHub-Pages-Domain unter `Authentication > Settings > Authorized domains` eingetragen sein:

```txt
jorgepnt-design.github.io
```

Für Firestore müssen angemeldete Benutzer nur auf ihre eigenen Daten zugreifen dürfen:

```txt
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{userId}/{document=**} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
    }
  }
}
```
