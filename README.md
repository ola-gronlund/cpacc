# CPACC-övning – PWA

Övningsappen för IAAP CPACC som installerbar webbapp. Den fungerar offline och öppnas i helskärm från hemskärmen.

## Filer

| Fil | Vad den gör |
|---|---|
| `index.html` | Själva appen (gränssnitt och logik) |
| `questions.js` | Frågebanken, 167 frågor. Format: `[domän, avsnitt, fråga, [rätt, fel, fel, fel], förklaring]`. Rätt svar ligger alltid först; ordningen blandas i appen. |
| `manifest.webmanifest` | Appnamn, ikoner och helskärmsläge |
| `sw.js` | Service worker som cachar allt för offlinebruk |
| `*.png` | Hemskärmsikoner (180, 192, 512 och maskable 512) |

## Publicera (välj ett alternativ)

Appen måste ligga på en HTTPS-adress för att service workern ska fungera.

**Netlify Drop (snabbast, inget konto krävs för att testa)**
1. Gå till https://app.netlify.com/drop på datorn.
2. Dra in hela mappen `cpacc-pwa`.
3. Du får en adress som `https://något-namn.netlify.app`. Skapa ett gratis konto om du vill att den ska ligga kvar permanent.

**GitHub Pages**
1. Skapa ett nytt repo, t.ex. `cpacc-pwa`, och ladda upp filerna (index.html i roten).
2. Settings → Pages → Source: *Deploy from a branch* → `main` / `root` → Save.
3. Efter någon minut finns appen på `https://<användarnamn>.github.io/cpacc-pwa/`.

## Installera på iPhone

1. Öppna adressen i **Safari** (andra webbläsare på iOS kan ge sämre resultat).
2. Tryck på dela-knappen → **Lägg till på hemskärmen** → Lägg till.
3. Öppna appen från ikonen en gång medan du har nät, så sparas allt för offline.

## Uppdatera appen

När du ändrar något (t.ex. lägger till frågor i `questions.js`):
1. Ändra `VERSION` överst i `sw.js`, t.ex. från `cpacc-v1` till `cpacc-v2`.
2. Ladda upp de ändrade filerna.
3. Öppna appen på telefonen med nät; nya versionen används från nästa start.

## Bra att veta

- Statistiken sparas lokalt på telefonen i appen. Den följer inte med till andra enheter.
- Om iOS inte används på länge kan den rensa webbappars lagrade data, och då nollställs statistiken.
- `questions.js` är fristående och kan återanvändas om du senare bygger en native-app.
