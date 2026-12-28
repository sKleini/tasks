# Tasks

Google Tasks mit Listen, Widget und Erinnerungen.

Verteilpunkt der Android-App **Tasks**. Hier liegt immer nur die aktuelle
Fassung – die App lädt sie für ihr Selbst-Update von
`tasks.apk` und fragt vorher `tasks-version.txt` ab.

**Herunterladen:** [tasks.apk](https://github.com/sKleini/tasks/raw/main/tasks.apk)

Dieses Repo wird bei jedem Release automatisch neu aufgesetzt; bitte
nichts von Hand ändern.

## Welche Daten die App überträgt

Tasks hat keinen eigenen Server. Es gibt keine Werbung, keine Nutzungsstatistik und keine
Absturzberichte – der Entwickler bekommt keine Daten.

**Was das Gerät verlässt:**

| Gegenstelle | Was | Wann |
|---|---|---|
| Google (Anmeldung über die Play-Dienste, `tasks.googleapis.com`) | Listen und Aufgaben des gewählten Google-Kontos – Titel, Notizen, Fälligkeit, erledigt ja/nein, Reihenfolge | bei jedem Abgleich; es gelten die Bedingungen von Google |
| GitHub (öffentliches Repo `sKleini/tasks`) | nur die Anfrage selbst (IP-Adresse, Zeitpunkt) | Update-Prüfung beim Start und über *Einstellungen → Nach Update suchen* |

Der Zugriff läuft über einen **eigenen OAuth-Client** in der Google Cloud Console, nicht über einen Dienst des Entwicklers.
Das Zugriffsrecht (`…/auth/tasks`) umfasst nur Google Tasks.

**Auf dem Gerät** bleibt, was Google Tasks nicht kennt:
Uhrzeiten der Erinnerungen, Stern, Frist, Wiederholung, Datei-Anhänge und die Einstellungen. Die
Android-Sicherung nimmt die Aufgaben-Daten auf; sie ist Ende-zu-Ende-verschlüsselt, wenn das Handy
eine Bildschirmsperre hat.

### Speicherdauer und Löschung

- **Bei Google Tasks:** Listen und Aufgaben bleiben, bis Sie sie löschen – in der App oder bei
  Google. *Konto entfernen* nimmt das Konto aus der App; die Aufgaben bei Google bleiben.
- **Auf dem Gerät:** das Abbild der Aufgaben, Stern, Frist, Wiederholung, Anhänge,
  Erinnerungszeiten und Einstellungen – bis „Daten löschen“ oder zur Deinstallation. Dateien von
  *Gerätedaten sichern* liegen, wo Sie sie gespeichert haben.
- **Android-Sicherung:** verwaltet Google; sie lässt sich in den Android-Einstellungen löschen.
- **Zugriff widerrufen:** im Google-Konto unter *Sicherheit → Drittanbieter-Apps und -Dienste*.

### Hinweis

Privates Hobbyprojekt für den eigenen Gebrauch. Dieses Repo dient nur dem Selbst-Update der App.
Kein Angebot an Dritte, kein Support, keine Gewährleistung; Nutzung auf eigene Gefahr. Haftung ist
ausgeschlossen, soweit gesetzlich zulässig.
