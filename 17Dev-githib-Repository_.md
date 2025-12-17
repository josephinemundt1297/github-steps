# Arbeiten mit GitHub Repositories

- Du musst in VS Code bei GitHub angemeldet sein
- Was wir behandeln werden:
  - Was ist GitHub Repositiry?
  - Verschiedene Arten von GitHub Repositiry (lokal vs. remote).
  - Erstellen eines neuen GitHub Repositiry lokal
  - Commiten und Pushen von Änderungen nach GitHub
  - Sichtbarkeitseinstellungen

### Arten von GitHub Repositiry

- Es gibt zwei Hauptarten von GitHub Repositiry:
  - **Lokales Repository**
    - exzistiert auf deinem lokalen Rechner
    - Hier kannst du Dateinen erstellen, ändern und verwalten, bevor du sie in ein Remote Respository pusht
  - **Remote-Repository**
    - ist das Inline-Repositiry, das auf den Servern von GitHub gehostet wird.
    - Es ermöglicht dir, deinen Code zu speichern und bei Bedarf mit anderen zu teilen.

### Ein neues Git-Repositiry erstellen

- Es gibt zwei Ansätze, um ein neues Git-Repositiry zu erstellen
  - **Remote-first-Ansatz**
    - Erstelle zuerst ein neues Repositiry auf GitHub
    - Klonen es mit folgenden Befehl auf deinen lokalen Rechner:
      ```bash
      git clone <Repositiry-url>
      ```
  - **Local-first-Ansatz:**
    - Erstelle ein neues Verzeichnes auf deinem lokalen Rechner
    - Initialisieren es als Git-Repositiry mit:
      ```bash
      git init
      ```
    - macht Änderungen und pushe sie dann nach GitHub

#### Ein neues Git-Repositiry lokal erstellen (Local-first-Ansatz)

- Sobald du ein lokales Repositiry eingerichtet hast, kannst du anfangen, Dateien hinzufügen, Änderungen zu committen und sie in ein Remote-Repositiry auf GitHub zu pushen
- Die Grundlegenden Befehle sind:
  - `git add <datei (en)>`: Staged Dateien für Commit.
  - `git commit -m "Commit-nachriicht"`: Commitet die getageten Dateien mit einer Nachricht.
  - `git push

---

#### Schritt-für-Schritt-Anleitung zum Erstellen eines lokalen Repositorys (in VS Code):

- Verwende VS Code, um die Änderungen visuell zu sehen.
- Stelle sicher, dass du dich in VS Code bei GitHub anmeldest.
- Befolge diese Schritte:

1. Öffne dein gewünschtes Verzeichnis in VS Code (`es sollte mindestens eine Markdown-Datei enthalten`. Dies liegt daran, dass Git keine leeren Verzeichnisse verfolgt).
2. Öffne das Terminal in VS Code (`Strg + J`)
3. Initialisiere ein neues Git-Repository **`(tue dies nur einmal pro Projekt)`**:
   ```bash
   git init
   ```
   - Dies erstellt einen `.git`-Ordner in deinem Projektverzeichnis.
   - Du wirst sehen, dass alle Dateien jetzt grün mit einem U-Symbol (untracked/unverfolgt) im Source Control-Tab sind.
   - Das bedeutet, dass Git diese Dateien verfolgt, sie aber noch nicht für den Commit gestaged sind.
4. Stage die Dateien für den Commit:
   ```bash
   git add .
   ```
   - Der `.` nach `git add` bedeutet `BITTE ALLE DATEIEN HINZUFÜGEN` im aktuellen Verzeichnis.
   - Die `U`-Symbole ändern sich zu `A` (added/hinzugefügt) im Source Control-Tab.
   - Optional kannst du bestimmte Dateien stagen, indem du `.` durch den Dateinamen ersetzt. Wenn du zum Beispiel nur `README.md` stagen möchtest, würdest du ausführen:
     ```bash
     git add README.md
     ```
5. Committe die gestageten Dateien mit einer Nachricht:
   ```bash
   git commit -m "Initial commit"
   ```
   - Das `-m`-Flag ermöglicht es dir, eine Commit-Nachricht zu deinen Änderungen hinzuzufügen.
6. An diesem Punkt verwenden wir den `Source Control`-Tab in VS Code, um eine Verbindung zu einem Remote-Repository auf GitHub herzustellen.
   - Klicke auf den `Publish to GitHub`-Button.
   - Gib im Suchfeld den Namen deines neuen Repositorys ein (falls erforderlich).
   - Wähle die Sichtbarkeit deines Repositorys (öffentlich oder privat).
   - Klicke auf `Publish Repository`.
   - VS Code fügt automatisch die Remote-URL hinzu und pusht deine Änderungen.
7. Überprüfe, ob deine Änderungen nach GitHub gepusht wurden, indem du dein Repository auf der GitHub-Website besuchst.
