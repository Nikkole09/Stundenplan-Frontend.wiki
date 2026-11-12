## Zweck

Personas sind beispielhafte Nutzerinnen und Nutzer unserer Anwendung. Sie helfen uns dabei, die Anforderungen aus Sicht der späteren Nutzer zu verstehen.

Die Anwendung unterstützt Studierende bei der Verwaltung ihres Studienfortschritts. Zusätzlich gibt es Funktionen für Professorinnen und Professoren sowie für Administratorinnen und Administratoren.

---

## Persona A – Hauptpersona: Studentin

### Kurzprofil

| Merkmal | Beschreibung |
|---|---|
| Name | Aylin Demir |
| Alter | 22 Jahre |
| Studium | Informatik und Wirtschaft, 3. Semester |
| Technikkenntnisse | Normale digitale Kenntnisse |
| Geräte | Smartphone und Laptop |

### Situation

Aylin hat bereits mehrere Module abgeschlossen. Sie weiß aber nicht immer, welche Module ihr noch fehlen. Sie möchte ihren Studienfortschritt schnell sehen und ihre Noten eintragen.

### Ziele

- Alle Semester und Module übersichtlich sehen
- Abgeschlossene Module markieren
- Noten speichern
- Fehlende Module erkennen

### Probleme und Bedürfnisse

- Sie möchte keine Excel-Tabelle selbst pflegen.
- Sie möchte sofort erkennen, welche Module noch offen sind.
- Die Bedienung soll einfach und verständlich sein.
- Ihre Studien-Daten sollen nur für sie sichtbar sein.

### Motivation

Aylin möchte sicher sein, dass sie ihr Studium nicht durch ein vergessenes Modul verzögert.

### Relevante Bereiche im Prototyp

- Registrierung und Anmeldung
- Übersicht über den Semesterplan
- Modul hinzufügen oder bearbeiten
- Note eintragen
- Fortschrittsanzeige

---

## Persona A2 – Studentin mit Prüfungswiederholungen

### Kurzprofil

| Merkmal | Beschreibung |
|---|---|
| Name | Miriam Schneider |
| Alter | 23 Jahre |
| Studium | Informatik und Wirtschaft, 4. Semester |
| Technikkenntnisse | Normale digitale Kenntnisse |

### Situation

Miriam hat ein Modul noch nicht bestanden und muss die Prüfung wiederholen. Sie möchte sehen, welche Module noch offen sind, und ihren Studienplan besser organisieren.

### Ziele

- Nicht bestandene oder offene Module erkennen
- Bestandene und offene Module unterscheiden
- Den eigenen Fortschritt realistisch einschätzen
- Die nächsten wichtigen Module planen

### Probleme und Bedürfnisse

- Ein offenes Modul soll deutlich sichtbar sein.
- Änderungen an einem Modul sollen einfach möglich sein.
- Der Fortschritt soll nach einer Änderung sofort aktualisiert werden.

### Motivation

Miriam möchte die Kontrolle über ihr Studium zurückgewinnen und ihren Abschluss besser planen.

### Relevante Bereiche im Prototyp

- Modulstatus
- Semesterplan
- Fortschrittsanzeige

---

## Persona B – Sekundärpersona: Professor

### Kurzprofil

| Merkmal | Beschreibung |
|---|---|
| Name | Prof. Martin Keller |
| Alter | 45 Jahre |
| Rolle | Professor für ein Modul |
| Technikkenntnisse | Gute digitale Kenntnisse |

### Situation

Prof. Keller möchte über die Statistik-Seite die anonymisierten Verlaufsdaten seiner Studierenden einsehen, ohne private Einzeldaten zu sehen. Für ihn sind die aggregierten Kennzahlen pro Kohorte und Semester wichtig.

### Ziele

- Kohorten-Statistiken (z. B. WiSe 20) auswählen
- Den durchschnittlichen Studienfortschritt und die Bestehensquoten pro Semester einsehen
- Die Anzahl der teilnehmenden Personen im Semester überblicken

### Probleme und Bedürfnisse

- Die Statistik soll komplett anonymisiert sein (keine Namen, keine Einzelnoten).
- Die Daten müssen schnell erfassbar und nach Kohorten filterbar sein.
- Die Werte für Fortschritt, bestandene Kurse und Personenanzahl müssen tabellarisch gegenübergestellt sein.


### Motivation

Prof. Keller möchte anhand der anonymen Kohorten-Werte sehen, wie sich die Kurse über die Semester hinweg entwickeln und wo durchschnittliche Hürden liegen.

### Relevante Bereiche im Prototyp

- Professoren-Seite
- Statistik (Anonym: keine Namen, keine Einzelnoten)
- Kohorten-Auswahl (z. B. WiSe 20)
- Semester-Vergleichstabelle (Fortschritt, bestandene Kurse, Personen)


---

## Persona C – Sekundärpersona: Administratorin

### Kurzprofil

| Merkmal | Beschreibung |
|---|---|
| Name | Sabrina Wagner |
| Alter | 35 Jahre |
| Rolle | Administratorin der Anwendung |
| Technikkenntnisse | Gute digitale Kenntnisse |

### Situation

Sabrina verwaltet die Zugänge für Professorinnen und Professoren über die Admin-Seite. Sie legt neue Dozenten-Konten an, generiert Einmal-Passwörter und kann bestehende Accounts bei Bedarf löschen

### Ziele

- Neue Professorinnen- und Professoren-Konten mit Name und E-Mail-Adresse anlegen
- Bestehende Dozenten-Accounts bei Bedarf löschen
- Einmal-Passwörter generieren und das Zurücksetzen von Passwörtern veranlassen
- Einen sicheren und geordneten Dozenten-Zugang gewährleisten

### Probleme und Bedürfnisse

- Sie möchte alle vorhandenen Dozenten-Accounts in einer übersichtlichen Liste sehen.
- Das Löschen von Accounts soll direkt in der jeweiligen Zeile über einen Button möglich sein.
- Das Backend soll automatisch ein Einmal-Passwort erzeugen, das beim ersten Login geändert werden muss.
- Vor dem endgültigen Löschen eines Accounts soll eine Sicherheitsabfrage erscheinen, um versehentliches Löschen zu vermeiden.

### Motivation

Sabrina möchte sicherstellen, dass die Dozenten-Konten auf der Admin-Seite reibungslos verwaltet werden. Dabei möchte sie neue Konten anlegen, bestehende Accounts bei Bedarf löschen und den Anmelde- sowie Passwortstatus (z. B. Einmal-Passwort) stets im Blick behalten.

### Relevante Bereiche im Prototyp

- Admin-Seite
- Professorinnen und Professoren verwalten ("Alle Professor_innen")
- Neue Professor-in anlegen (Name, E-Mail)
- Account-Steuerung (Löschen / Passwort neu)
- Einmal-Passwort-Hinweis


---
 
## Verwendung im Projekt

Die Personas werden verwendet, um:

1. Anforderungen aus Nutzersicht zu formulieren.
2. User Stories zu erstellen.
3. Funktionen im Prototyp zu prüfen.
4. Usability-Tests vorzubereiten.
5. Datenschutz- und Rollenanforderungen abzuleiten.