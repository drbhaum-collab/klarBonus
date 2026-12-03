# KlarBonus auf Vercel veröffentlichen

Mit dieser Anleitung kommt die Website kostenlos online – mit einer eigenen Adresse wie
`https://klarbonus.vercel.app`, ganz ohne Claude-Oberfläche.

## Was in diesem Ordner ist

| Datei / Ordner | Inhalt |
|---|---|
| `index.html` | Die komplette Website (alle Seiten, Deutsch und Englisch) |
| `fonts/` | Die Schrift „Inter" (lokal, keine Google-Verbindung) |
| `img/` | Alle Fotos |
| `media/` | Die vier Videos (Erklärvideo und Monikas Geschichte, je DE + EN) und Vorschaubilder |

Wichtig: Die Ordnerstruktur genau so lassen. Nichts umbenennen.
Die Website ist eine reine statische Seite – Vercel braucht keine Einstellungen, kein „Build" und kein Framework.

---

## Weg A (empfohlen): über GitHub – ganz im Browser, ohne Programmieren

Vercel holt die Dateien am einfachsten aus einem GitHub-Repository. Später reicht es dann, eine Datei
auf GitHub auszutauschen – Vercel aktualisiert die Website automatisch.

### 1. Dateien auf GitHub hochladen
1. Kostenloses Konto auf https://github.com anlegen.
2. Oben rechts **+** → **New repository** → Name: `klarbonus` → **Create repository**.
   (Public oder Private – beides funktioniert mit Vercel.)
3. Auf **uploading an existing file** klicken.
4. Den ZIP-Ordner auf Ihrem Computer entpacken und **den Inhalt** des Ordners
   (`index.html`, `fonts`, `img`, `media`) in das Browserfenster ziehen.
5. Unten auf **Commit changes** klicken (die Videos brauchen ein paar Minuten).

### 2. Mit Vercel veröffentlichen
1. Auf https://vercel.com → **Sign Up** → **Continue with GitHub** (Hobby-Tarif = kostenlos, für nicht-kommerzielle Projekte).
2. Im Vercel-Dashboard: **Add New…** → **Project**.
3. Ihr Repository `klarbonus` auswählen → **Import**.
4. Bei „Framework Preset" **Other** stehen lassen. Nichts weiter ändern.
5. Auf **Deploy** klicken.
6. Nach etwa einer Minute erscheint Ihre Adresse, z. B. `https://klarbonus.vercel.app`
   (falls der Name vergeben ist, vergibt Vercel einen ähnlichen – unter **Settings → Domains** können Sie ihn ändern).

Diese Adresse können Sie an Ihren Professor und Ihre Interviewpartner schicken.

### Später etwas ändern
Neue `index.html` (oder neue Videos) auf GitHub hochladen und die alte Datei überschreiben →
Vercel veröffentlicht die neue Version automatisch nach etwa einer Minute.

---

## Weg B (für Technik-Erfahrene): über die Kommandozeile

Voraussetzung: Node.js ist installiert.

```bash
cd klarbonus-website
npx vercel          # beim ersten Mal anmelden, Fragen mit Enter bestätigen
npx vercel --prod   # veröffentlicht die endgültige Version
```

---

## Wichtige Hinweise

- **Datenschutzerklärung:** Abschnitt 2 (Hosting) ist bereits auf Vercel angepasst.
- **Impressum:** Für eine frei zugängliche Website in Deutschland ist eine ladungsfähige
  Postanschrift im Impressum erforderlich. Solange diese fehlt, die Adresse am besten nur gezielt
  weitergeben (Professor, Interviewpartner) und nicht öffentlich bewerben.
- **Antworten im Fragebogen** bleiben wie bisher nur im Browser des jeweiligen Geräts
  (z. B. auf Ihrem Laptop beim Interview) – sie werden nicht an Vercel gesendet.
- **Keine Vercel-Zusatzdienste einschalten** (z. B. „Web Analytics" oder „Speed Insights"),
  sonst muss die Datenschutzerklärung erweitert werden.
- **Suchmaschinen:** Wenn die Website bei Google gefunden werden soll, können Sie sie später in der
  Google Search Console anmelden.
