# Wochenplaner – App mit Notion-Synchronisation

Dieses Paket besteht aus zwei Teilen:

```
wochenplaner-notion/
├── app/       ← die installierbare Handy-App (PWA)
└── backend/   ← kleines FastAPI-Backend, das sicher mit Notion spricht
```

Die App läuft auf dem Handy, das Backend hält deinen Notion-Token sicher und
schreibt/liest in deiner Datenbank „Wochenplaner". So bekommst du echte
Zwei-Wege-Synchronisation, ohne dass ein Token je auf dem Handy landet.

Der Ablauf hat drei Schritte: **Backend online stellen → App installieren →
beides verbinden.** Rechne mit ca. 15 Minuten.

---

## Schritt 0 – Notion vorbereiten (einmalig)
Die Integration, deren Token du nutzt, muss Zugriff auf die Datenbank haben:
Datenbank „Wochenplaner" in Notion öffnen → `•••` → **Verbindungen** → deine
Integration hinzufügen.

---

## Schritt 1 – Backend kostenlos hosten (Render)

**A. Code zu GitHub.** Lade den Inhalt des Ordners `backend/` in ein neues
(gern privates) GitHub-Repository.

**B. Auf Render deployen.**
1. Konto auf **https://render.com** anlegen (keine Kreditkarte nötig).
2. **New → Web Service** → dein GitHub-Repo auswählen.
3. Render erkennt Python automatisch. Falls gefragt:
   - **Build Command:** `pip install -r requirements.txt`
   - **Start Command:** `uvicorn main:app --host 0.0.0.0 --port $PORT`
   - **Instance Type:** **Free**
4. Unter **Environment** diese Variablen setzen:
   - `NOTION_TOKEN` = dein Notion Integration-Token
   - `APP_KEY` = ein selbst gewähltes Passwort (empfohlen, schützt dein Backend)
   - `NOTION_DATABASE_ID` = `3efd918b45a041a2926e981de60c8fdd` (schon passend)
5. **Create Web Service.** Nach dem Build bekommst du eine Adresse wie
   `https://wochenplaner-backend.onrender.com`.

**Test:** Diese Adresse im Browser öffnen → es sollte
`{"ok":true,"configured":true}` erscheinen.

> Alternative: Der Ordner enthält eine `render.yaml` (Blueprint) und ein
> `Procfile`, damit funktioniert auch **New → Blueprint** bzw. andere Hoster.

> Hinweis zum kostenlosen Tarif: Nach 15 Min. ohne Zugriff „schläft" das
> Backend und braucht beim nächsten Aufruf **30–60 Sek.** zum Aufwachen. Die
> App zeigt so lange „Lädt…". Danach ist es wieder sofort schnell.

---

## Schritt 2 – App installieren (Samsung)

1. Öffne am Rechner **https://app.netlify.com/drop** und zieh den Ordner
   `app/` hinein. Du bekommst eine Adresse wie `https://name.netlify.app`.
2. Öffne diese Adresse auf dem Samsung in **Chrome** oder **Samsung Internet**.
3. Menü (⋮) → **„App installieren"** / **„Zum Startbildschirm hinzufügen"**.
   Die App liegt jetzt als Icon im App-Drawer.

(Optional echte APK: Adresse bei **https://www.pwabuilder.com** eingeben und das
Android-Paket herunterladen.)

---

## Schritt 3 – App mit dem Backend verbinden
Beim ersten Start zeigt die App „Verbindung einrichten". Sonst oben rechts auf
das **⚙-Symbol** tippen und eintragen:
- **Backend-Adresse:** deine Render-URL (z. B. `https://…onrender.com`)
- **App-Schlüssel:** dasselbe Passwort wie `APP_KEY` (falls gesetzt)

Auf **Speichern & verbinden** – fertig. Ab jetzt laufen alle Aufgaben,
Termine und Projekte direkt in deiner Notion-Datenbank, sichtbar in Notion
und in Notion Calendar.

---

## Gut zu wissen
- Dein **Notion-Token bleibt auf dem Server** und ist in der App nie sichtbar.
- Der **App-Schlüssel** verhindert, dass Fremde mit deiner Backend-Adresse in
  deine Notion-Datenbank schreiben. Setz ihn unbedingt, wenn die Adresse
  öffentlich ist.
- Die Daten leben in **Notion** – die App ist nur die Oberfläche dazu.
