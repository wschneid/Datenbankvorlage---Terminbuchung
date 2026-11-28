# Datenbankvorlage – Terminbuchung

Vorlage (Preset) für die Moodle-Aktivität **Datenbank**, mit der sich Kursteilnehmer für feste Termine eintragen – zum Beispiel für Präsentationen, Sprechstunden, Beratungsgespräche oder Workshops. Jeder Termin kann nur so oft gebucht werden, wie Plätze vorhanden sind; bereits vergebene Termine sind im Buchungsformular gesperrt.

## Screenshots

**Übersicht (Listenansicht)** – ein Kalenderblatt je Tag, Belegungsstand, weitere Namen rechts neben dem Buchenden:

![Übersicht mit Kalenderblättern](docs/screenshots/uebersicht.png)

**Buchungsformular** – belegte Termine sind gesperrt, Gruppenmitglieder und Thema werden mit eingetragen:

![Buchungsformular](docs/screenshots/buchungsformular.png)

**Druckansicht** – A4-Liste mit Leerzeilen für freie Termine und Abhakspalte:

![Druckansicht](docs/screenshots/druckansicht.png)

Die Screenshots zeigen Beispieldaten mit folgenden Einstellungen: weitere Namen erlaubt (höchstens 3), Notizfeld „Thema der Präsentation“, Buchungsschluss gesetzt.

## Funktionen

- **Buchungsformular** mit Tageskarten im Kalenderblatt-Stil; belegte Termine sind ausgegraut, freie Plätze werden angezeigt.
- **Plätze je Termin**: 1 (Einzelbuchung) oder mehrere (z. B. Workshops).
- **Eine Buchung je Kursteilnehmer** (über die Moodle-Einstellung „Maximale Anzahl Einträge“).
- **Weitere Namen** (optional): Wer bucht, kann z. B. die Mitglieder seiner Gruppe eintragen – mit Mindest- und Höchstzahl.
- **Buchungsschluss** (optional): Danach sind Buchen und Ändern im Formular gesperrt; Lehrer mit Verwaltungsrechten können weiter buchen.
- **Übersicht (Listenansicht)** mit einem Kalenderblatt je Tag, Belegungsstand, Markierung von Doppel- bzw. Überbuchungen und mehrfach vorkommenden Namen, Kalenderexport (iCal) je Buchung.
- **Druckansicht** (A4) mit einstellbarer Überschrift, optional mit leeren Zeilen für freie Plätze, Notizspalte und Abhakspalte.
- Kurze, ganztägige und zeitraumbezogene Termine werden unterstützt.

## Installation

1. In Moodle eine Aktivität **Datenbank** anlegen.
2. In der Datenbank unter **Vorlagen → Vorlage importieren** die Datei `Terminbuchung-preset.zip` hochladen und anwenden.
3. Unter **Felder** das Feld `events` öffnen und die Beispieltermine durch die eigenen Termine ersetzen (siehe unten).
4. Optional die Einstellungen im Konfigurationsblock anpassen (siehe unten).

Bestehende Buchungen bleiben beim erneuten Import einer geänderten Vorlage erhalten.

## Termine pflegen

Die Termine stehen als Optionen im Auswahlfeld `events` – eine Zeile je Termin:

| Format | Bedeutung | Beispiel |
|---|---|---|
| `JJJJ-MM-TTTHH:MM-HH:MM` | Termin mit Beginn und Ende | `2026-12-03T14:30-14:40` |
| `JJJJ-MM-TTTHH:MM` | Termin nur mit Beginn | `2026-12-03T14:30` |
| `JJJJ-MM-TT` | ganztägiger Termin | `2026-12-04` |

Ungültige oder doppelte Zeilen werden im Buchungsformular mit einem Hinweis übergangen. Wird ein bereits gebuchter Termin aus der Liste entfernt, bleibt die Buchung in der Übersicht sichtbar und wird als „nicht mehr angeboten“ markiert.

## Einstellungen (Konfigurationsblock)

Die Einstellungen stehen in den Vorlagen **Eingabevorlage** (`addtemplate.html`) und **Listenvorlage – Fußzeile** (`listtemplatefooter.html`) jeweils in einem Block zwischen `/*TF-CONFIG*/` und `/*/TF-CONFIG*/`. **Beide Blöcke müssen denselben Inhalt haben.**

```js
/*TF-CONFIG*/{"capacity":1,"deadline":"","extraNames":false,"minNames":0,"maxNames":4,"label":"Weitere Gruppenmitglieder","hint":"","noteLabel":"Notiz","printTitle":""}/*/TF-CONFIG*/
```

| Schlüssel | Bedeutung | Beispiel |
|---|---|---|
| `capacity` | Plätze je Termin | `1` |
| `deadline` | Buchungsschluss in Ortszeit, leer = keiner | `"2026-12-01T18:00"` |
| `extraNames` | weitere Namen eintragen lassen | `true` |
| `minNames` / `maxNames` | Anzahl weiterer Namen | `0` / `4` |
| `label` | Überschrift für die weiteren Namen im Formular | `"Weitere Gruppenmitglieder"` |
| `hint` | Hinweistext dazu im Formular | `"Bitte Vor- und Nachnamen eintragen."` |
| `noteLabel` | Spaltenüberschrift des Notizfeldes in Übersicht und Druck | `"Thema der Präsentation"` |
| `printTitle` | Vorschlag für die Überschrift der Druckansicht, leer = Name der Aktivität | `"Expo-Präsentationen"` |

Die Beschriftung des Notizfeldes im Buchungsformular kommt aus der Feldbeschreibung des Feldes `note` (unter **Felder**).

## Empfohlene Moodle-Einstellungen

- **Maximale Anzahl Einträge = 1**, wenn jeder Kursteilnehmer nur einen Termin buchen soll (im Preset bereits gesetzt).
- **Verfügbar bis** auf denselben Zeitpunkt wie `deadline` setzen. Der Buchungsschluss der Vorlage wirkt im Browser; die Moodle-Einstellung sperrt das Eintragen zusätzlich serverseitig.

## Funktionsweise und Grenzen

- Die Buchung wird im Textfeld `json` gespeichert, z. B. `{"booking":"2026-12-03T14:30-14:40","names":["…"],"slots":[…]}`. Das Feld wird automatisch befüllt und sollte nicht von Hand bearbeitet werden.
- Das Buchungsformular liest die aktuelle Belegung aus der Listenansicht der Datenbank und prüft unmittelbar vor dem Speichern noch einmal, ob der Termin frei ist. Speichern zwei Personen in derselben Sekunde denselben Termin, kann er dennoch doppelt vergeben werden; die Übersicht markiert das dann rot.
- Bei getrennten Gruppen sieht jeder nur die Buchungen seiner Gruppe – Termine, die in anderen Gruppen gebucht wurden, erscheinen dann als frei.
- Lehrer werden daran erkannt, dass sie in der Übersicht die Aktionsmenüs mehrerer Einträge sehen; danach dürfen sie auch nach Buchungsschluss buchen. Dafür die Übersicht einmal aufrufen.
- Die Listenansicht stellt beim ersten Aufruf je Sitzung auf 1000 Einträge pro Seite um, damit die Übersicht vollständig ist.

## Dateien

| Datei | Vorlage in Moodle |
|---|---|
| `preset/addtemplate.html` | Eingabevorlage (Buchungsformular) |
| `preset/listtemplateheader.html` | Listenvorlage – Kopfzeile |
| `preset/listtemplate.html` | Listenvorlage – Wiederholungseintrag (versteckte Datenknoten) |
| `preset/listtemplatefooter.html` | Listenvorlage – Fußzeile (Übersicht, Druckansicht) |
| `preset/singletemplate.html` | Einzelansicht |
| `preset/asearchtemplate.html` | Erweiterte Suche |
| `preset/rsstemplate.html`, `preset/rsstitletemplate.html` | RSS |
| `preset/csstemplate.css` | CSS-Vorlage |
| `preset/jstemplate.js` | JavaScript-Vorlage (bewusst leer) |
| `preset/preset.xml` | Felder und Einstellungen |
| `Terminbuchung-preset.zip` | fertiges Preset zum Import |
| `docs/screenshots/` | Abbildungen für diese Anleitung |

## Preset-ZIP selbst erstellen

Nach Änderungen an den Dateien im Ordner `preset` das ZIP neu packen – die Dateien müssen direkt im ZIP liegen, nicht in einem Unterordner:

```sh
cd preset
zip -X ../Terminbuchung-preset.zip *
```
