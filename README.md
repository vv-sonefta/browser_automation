# Browser Logs Automation Lab

CLI pagrindu veikiantis universalus browser/network capture setup'as.

Projektas skirtas:

1. atsidaryti bet kokį web puslapį ir interaktyviai naršyti,
2. surinkti maksimaliai daug network artefaktų į `artifacts/run-...`,
3. iš surinktų logų sugeneruoti automatizacijos projektą į `projects/` su `replay.sh`.

## 1) Paleidimas

```bash
cd "<project-dir>"
cp .env.example .env
npm install
npx playwright install chromium
```

## 2) Capture (bet kuriam puslapiui)

```bash
./capture.sh "https://example.com"
```

Kas ivyks:

- atsidarys Chromium langas,
- naršysi ranka,
- kai uždarysi browser langą, capture baigsis,
- visi logai nukris į `artifacts/run-...`.

## 3) Analize

```bash
./analyze-latest.sh
```

Arba su konkreciu run:

```bash
./analyze-latest.sh run-2026-03-05T19-43-15-090Z
```

Sukuriami failai paskutiniame `run-...` kataloge:

- `http-all.json`
- `http-xhr-fetch.json`
- `domains.json`
- `har-candidates.json`

## 4) Automatizacijos projekto generavimas

Nuo paskutinio run:

```bash
npm run project:new
```

Su konkrečiu run ID ir projekto pavadinimu:

```bash
npm run project:new -- run-2026-03-05T10-00-00-000Z mano-flow
```

Bus sukurtas naujas katalogas `projects/<pavadinimas>/` su:

- `replay.sh` (curl replay skriptas)
- `requests.json`
- `summary.json`
- `responses/` (atsakymų failams vykdymo metu)

Paleidimas:

```bash
./projects/<pavadinimas>/replay.sh
```
# browser_automation
