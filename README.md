# 💪 90 Dagen Gezondheidsplan – Tracker

Een persoonlijke web-app om voortgang bij te houden tijdens het 90-daagse gezondheidsplan (maart – juni 2026).

**Gebouwd voor:** Jasper
**Periode:** 8 maart 2026 → 5 juni 2026
**Doel:** 111 kg → 100–105 kg met behoud van spiermassa

---

## 🚀 Hoe te gebruiken

### Optie 1: Lokaal (direct openen)
1. Download het bestand `index.html`
2. Dubbelklik om het te openen in je browser
3. Alles werkt direct — geen server nodig
4. Data wordt opgeslagen in je browser (localStorage)

> 💡 **Aanbevolen browser:** Chrome of Edge voor de beste ervaring en meldingen

### Optie 2: GitHub Pages (online hosten)
1. Maak een nieuw repository aan op [github.com](https://github.com)
2. Upload `index.html` naar de repository
3. Ga naar **Settings** → **Pages** → **Deploy from branch → main → / (root)**
4. Na ±1 minuut is de app beschikbaar op `https://jouwgebruikersnaam.github.io/jouw-repo-naam/`

---

## 📱 Als app installeren (PWA)

In Chrome op Android:
1. Open de app in Chrome
2. Tap op de drie puntjes (⋮) rechtsboven
3. Kies "Toevoegen aan startscherm"
4. De app werkt dan als een echte app!

---

## ✨ Functies

| Pagina | Wat het doet |
|--------|-------------|
| 🏠 **Overzicht** | Dag-teller (1–90), gewichtsvoortgang, dagelijkse motivatiequote, streakteller |
| 📝 **Vandaag** | Loggen van gewicht, calorieën, macro's, stappen, slaap, training |
| 📊 **Voortgang** | Gewichtsgrafiek, calorie-grafiek, trainingskalender, statistieken |
| 🗓️ **Schema** | Volledig trainingsschema per dag, voedingsstructuur, OKR's |
| 💡 **Tips** | Dagelijkse tips, motivatiequotes, herinneringen instellen |

### Details
- **30 unieke motivatiequotes** — elke dag een andere
- **28 dagelijkse tips** verdeeld over training, cardio, voeding en herstel
- **Dagelijkse herinneringen** via browsermelding (optioneel, vereist toestemming)
- **Streak-teller** — hoeveel dagen op rij je gelogd hebt
- **Milestone-vieringen** op dag 7, 14, 21, 30, 45, 60, 75, 90
- **Data-export** als JSON voor backup
- **Grafiek-updates** zodra je meerdere dagen logt
- Alles opgeslagen in **localStorage** — werkt offline, geen account nodig

---

## 🏋️ Trainingsschema (geïntegreerd)

| Dag | Training |
|-----|----------|
| Maandag | 🚶 Rust + Wandelen (8.000+ stappen) |
| Dinsdag | 🏋️ Push — Borst / Schouders / Triceps |
| Woensdag | 🚶 Rust + Wandelen (8.000+ stappen) |
| Donderdag | 💪 Pull — Rug / Biceps |
| Vrijdag | 🦵 Legs |
| Zaterdag | 🏋️ Push (Licht) |
| Zondag | 💪 Pull (Licht) |

Na elke training: **30 min cardio @ 120–135 bpm**

---

## 🍽️ Dagelijkse macro-doelen

| Macro | Doel |
|-------|------|
| Calorieën | 2.000 kcal |
| Eiwit | 175 g |
| Koolhydraten | 150 g |
| Vet | 78 g |
| Stappen | 8.000/dag |
| Slaap | 7–8 uur |

---

## ⚠️ Belangrijke notities

- **Data blijft lokaal** in je browser. Als je browser-cache wist, verdwijnen de gegevens. Exporteer regelmatig via de Voortgang-pagina.
- **Gebruik altijd dezelfde browser** (en hetzelfde apparaat) om data te behouden.
- Als je de app op GitHub Pages host, synchroniseert data **niet** tussen apparaten. Gebruik de JSON-export voor backup.

---

## 🛠️ Technisch

- **Eén bestand** — `index.html` bevat alle HTML, CSS en JavaScript
- **Geen installatie** — werkt direct in elke moderne browser
- **Geen server nodig** — volledig client-side
- **Chart.js** geladen via CDN voor grafieken
- **localStorage** voor data-opslag

---

*Gemaakt op 8 maart 2026 — Dag 1 van 90 🚀*
