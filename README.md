# Receptář

Mobilní webová aplikace (PWA) pro iPhone: vyfotíš tištěný nebo ručně psaný recept, AI (Google Gemini, bezplatný klíč) ho převede na text, ze surovin udělá odklikávací seznam podle lednice a spíže, chybějící věci pošle do nákupu a pak provede vařením krok za krokem s minutkami.

## Co umí navíc
- **Porce:** přepočet surovin podle počtu porcí (nebo násobků), volba si pamatuje.
- **Originál vedle přepisu:** fotka receptu nad textem při kontrole, s přiblížením.
- **Příběh receptu:** od koho je, rok a vzpomínka.
- **Štítky a hledání:** hledá v názvu, surovinách, štítcích i příbězích (i bez diakritiky, víc slov naráz).
- **Oblíbené a naposledy vařené.**
- **Rodinná kuchařka:** tisk nebo PDF s obálkou a obsahem.
- **Celý sešit:** nafotíš víc stránek a recepty se rozdělí a uloží zvlášť.

## Instalace na iPhone
1. V Safari otevři https://atelier204cm-commits.github.io/receptar/
2. Sdílet → Přidat na plochu.
3. V aplikaci otevři Nastavení a vlož Gemini API klíč z https://aistudio.google.com/apikey (zůstává jen v telefonu).

## Technicky
- Jeden soubor `index.html`, žádný build, žádný server. Hostováno na GitHub Pages.
- Data (recepty, nákup, klíč) jsou v `localStorage` zařízení.
- `sw.js` drží aplikaci dostupnou offline.
