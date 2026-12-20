# Wir zwei

Eine installierbare Web-App (PWA) für zwei Personen: Dienstpläne, Einkaufsliste mit Vorräten und Rezepten, Events, Haushalt, Zettel, Erinnerungen, Kalender-Export, Sicherung und kleine Spiele.

## Wo die App liegt

Die App liegt im Ordner [`DT App`](DT%20App/). Das ist Absicht und sollte nicht ohne Umstellung verschoben werden: Die installierte App auf beiden Handys und der Einladungslink zeigen auf diese Adresse.

GitHub Pages muss deshalb so eingestellt sein, dass der Ordner `DT App` ausgeliefert wird (in den Repository-Einstellungen unter **Settings > Pages** prüfen). Nach einem Push dauert es meist ein bis zwei Minuten, danach holt sich die App beim Öffnen mit Internet die neue Version.

## Dateien

- `DT App/index.html` – die komplette App
- `DT App/quiz.json`, `DT App/rezepte.json` – Fragen und Rezepte
- `DT App/manifest.webmanifest`, `DT App/sw.js`, `DT App/icons/` – Installation und Offline-Betrieb
- `DT App/ANLEITUNG.txt` – ausführliche Anleitung inklusive Firebase-Regeln

## Gemeinsame Daten

Beide Handys synchronisieren über eine Firebase Realtime Database. Es gibt kein Login: Der lange Zufallscode im Einladungslink ist der Schlüssel. Den Link deshalb wie ein Passwort behandeln und nicht in Gruppenchats schicken.

Neue Versionen ändern das Datenformat nicht: Ein Handy mit alter Version und eins mit neuer synchronisieren weiter miteinander, bestehende Daten und der Einladungslink bleiben gültig.

## Sicherung und Kalender

In der App unter **Einstellungen**:

- **Sicherung herunterladen / einspielen** – alle gemeinsamen Daten als JSON-Datei, beim Einspielen mit Vorschau, Zusammenführen oder Ersetzen.
- **In Kalender exportieren (.ics)** – Dienste und Events für den Handy-Kalender, Zeiten in Europe/Berlin. Die Datei ist eine Momentaufnahme.

## Firebase-Regeln härten (einmalig, optional)

Die folgenden Regeln lassen das bestehende Paar weiterarbeiten, verbieten aber das Anlegen neuer Paare und damit das Zumüllen der Datenbank. Gelesen werden kann nur mit dem Code aus dem Einladungslink. Zusätzlich prüfen sie bekannte Bereiche, Feldtypen und Obergrenzen.

So geht es:

1. [Firebase-Konsole](https://console.firebase.google.com/) öffnen und das Projekt der App wählen.
2. Links **Build > Realtime Database** öffnen.
3. Oben den Reiter **Regeln** wählen.
4. Den kompletten vorhandenen Text durch die Regeln unten ersetzen.
5. **Veröffentlichen** klicken.
6. Danach auf beiden Handys kurz testen: z. B. einen Einkaufsartikel eintragen und auf dem anderen Handy sehen, ob er ankommt.

Wichtig: Mit diesen Regeln kann kein neues Paar mehr angelegt werden. Euer bestehendes Paar und euer Einladungslink funktionieren weiter. Nur falls ihr euch irgendwann komplett neu verbinden müsstet (neuer Code), müsste die Zeile mit `"data.exists()` vorübergehend durch `"$code.length >= 20 && $code.length <= 64"` ersetzt, die Verbindung neu angelegt und danach wieder die gesperrte Fassung veröffentlicht werden.

```json
{
  "rules": {
    ".read": false,
    ".write": false,
    "paare": {
      "$code": {
        "$other": {
          ".validate": false
        },
        ".read": "$code.length >= 20 && $code.length <= 64",
        ".validate": "newData.hasChild('people')",
        ".write": "data.exists() && $code.length >= 20 && $code.length <= 64",
        "bucket": {
          ".validate": "newData.numChildren() <= 2000"
        },
        "events": {
          "$id": {
            "$other": {
              ".validate": false
            },
            ".validate": "newData.hasChildren(['title', 'date'])",
            "at": {
              ".validate": "newData.isNumber()"
            },
            "by": {
              ".validate": "newData.val() === 'p1' || newData.val() === 'p2'"
            },
            "date": {
              ".validate": "newData.isString() && newData.val().matches(/^[0-9]{4}-[0-9]{2}-[0-9]{2}$/)"
            },
            "editedBy": {
              ".validate": "newData.val() === 'p1' || newData.val() === 'p2'"
            },
            "note": {
              ".validate": "newData.isString() && newData.val().length <= 2000"
            },
            "time": {
              ".validate": "newData.isString() && newData.val().length <= 5"
            },
            "title": {
              ".validate": "newData.isString() && newData.val().length > 0 && newData.val().length <= 300"
            },
            "who": {
              ".validate": "newData.val() === 'both' || newData.val() === 'p1' || newData.val() === 'p2'"
            }
          },
          ".validate": "newData.numChildren() <= 2000"
        },
        "feedback": {
          ".validate": "newData.numChildren() <= 100"
        },
        "flags": {
          ".validate": "newData.numChildren() <= 20"
        },
        "games": {
          ".validate": "newData.numChildren() <= 20"
        },
        "gifts": {
          ".validate": "newData.numChildren() <= 2"
        },
        "ideas": {
          ".validate": "newData.numChildren() <= 2000"
        },
        "log": {
          "$id": {
            "$other": {
              ".validate": false
            },
            ".validate": "newData.hasChild('title')",
            "at": {
              ".validate": "newData.isNumber()"
            },
            "by": {
              ".validate": "newData.val() === 'p1' || newData.val() === 'p2'"
            },
            "note": {
              ".validate": "newData.isString() && newData.val().length <= 1000"
            },
            "title": {
              ".validate": "newData.isString() && newData.val().length > 0 && newData.val().length <= 300"
            }
          },
          ".validate": "newData.numChildren() <= 5000"
        },
        "notes": {
          ".validate": "newData.numChildren() <= 2"
        },
        "people": {
          "$p": {
            "$other": {
              ".validate": false
            },
            ".validate": "($p === 'p1' || $p === 'p2') && newData.hasChild('name')",
            "name": {
              ".validate": "newData.isString() && newData.val().length > 0 && newData.val().length <= 80"
            }
          },
          ".validate": "newData.hasChildren(['p1', 'p2'])"
        },
        "recipes": {
          ".validate": "newData.numChildren() <= 1000"
        },
        "shifts": {
          "$id": {
            "$other": {
              ".validate": false
            },
            ".validate": "$id.matches(/^p[12]_[0-9]{4}-[0-9]{2}-[0-9]{2}$/) && newData.hasChild('type')",
            "at": {
              ".validate": "newData.isNumber()"
            },
            "by": {
              ".validate": "newData.val() === 'p1' || newData.val() === 'p2'"
            },
            "from": {
              ".validate": "newData.isString() && newData.val().length <= 5"
            },
            "note": {
              ".validate": "newData.isString() && newData.val().length <= 1000"
            },
            "to": {
              ".validate": "newData.isString() && newData.val().length <= 5"
            },
            "type": {
              ".validate": "newData.isString() && (newData.val() === 'Früh' || newData.val() === 'Spät' || newData.val() === 'Nacht' || newData.val() === 'Dienstreise' || newData.val() === 'Mainz' || newData.val() === 'Auftritt' || newData.val() === 'Frei' || newData.val() === 'Urlaub' || newData.val() === 'Eigene')"
            }
          },
          ".validate": "newData.numChildren() <= 5000"
        },
        "shop": {
          "$id": {
            "$other": {
              ".validate": false
            },
            ".validate": "newData.hasChild('name')",
            "at": {
              ".validate": "newData.isNumber()"
            },
            "by": {
              ".validate": "newData.val() === 'p1' || newData.val() === 'p2'"
            },
            "done": {
              ".validate": "newData.isBoolean()"
            },
            "doneAt": {
              ".validate": "newData.isNumber()"
            },
            "doneBy": {
              ".validate": "newData.val() === 'p1' || newData.val() === 'p2'"
            },
            "name": {
              ".validate": "newData.isString() && newData.val().length > 0 && newData.val().length <= 300"
            },
            "qty": {
              ".validate": "newData.isString() && newData.val().length <= 100"
            }
          },
          ".validate": "newData.numChildren() <= 2000"
        },
        "shopHist": {
          ".validate": "newData.numChildren() <= 2000"
        },
        "shopping": {
          ".validate": "newData.numChildren() <= 2"
        },
        "status": {
          ".validate": "newData.numChildren() <= 2"
        },
        "stock": {
          ".validate": "newData.numChildren() <= 2000"
        },
        "todos": {
          "$id": {
            "$other": {
              ".validate": false
            },
            ".validate": "newData.hasChild('title')",
            "at": {
              ".validate": "newData.isNumber()"
            },
            "by": {
              ".validate": "newData.val() === 'p1' || newData.val() === 'p2'"
            },
            "due": {
              ".validate": "newData.isString() && newData.val().matches(/^[0-9]{4}-[0-9]{2}-[0-9]{2}$/)"
            },
            "every": {
              ".validate": "newData.isNumber() && newData.val() >= 1 && newData.val() <= 365"
            },
            "lastBy": {
              ".validate": "newData.val() === 'p1' || newData.val() === 'p2'"
            },
            "lastDone": {
              ".validate": "newData.isNumber()"
            },
            "title": {
              ".validate": "newData.isString() && newData.val().length > 0 && newData.val().length <= 300"
            }
          },
          ".validate": "newData.numChildren() <= 2000"
        },
        "watch": {
          ".validate": "newData.numChildren() <= 2000"
        },
        "wishes": {
          ".validate": "newData.numChildren() <= 2"
        }
      }
    }
  }
}```

## Lokal testen

```bash
cd "DT App"
python3 -m http.server 8000
```

Dann `http://localhost:8000` öffnen. Für Tests ohne echte Daten die Datenbankverbindung blockieren oder nur lokal nutzen.
