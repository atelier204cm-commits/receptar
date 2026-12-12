# Receptář

Mobilní webová aplikace (PWA) pro iPhone: vyfotíš tištěný nebo ručně psaný recept, AI (Google Gemini, bezplatný klíč) ho převede na text, ze surovin udělá odklikávací seznam podle lednice a spíže, chybějící věci pošle do nákupu a pak provede vařením krok za krokem s minutkami.

## Instalace na iPhone
1. V Safari otevři https://atelier204cm-commits.github.io/receptar/
2. Sdílet → Přidat na plochu.
3. V aplikaci otevři Nastavení a vlož Gemini API klíč z https://aistudio.google.com/apikey (zůstává jen v telefonu).

## Technicky
- Jeden soubor `index.html`, žádný build, žádný server. Hostováno na GitHub Pages.
- Data (recepty, nákup, klíč) jsou v `localStorage` zařízení.
- `sw.js` drží aplikaci dostupnou offline.

## Statistiky (PostHog)
- Anonymní měření používání přes PostHog (EU cloud). Zapnete vložením „Project API key“ (začíná `phc_`) do konstanty `PH_KEY` v `index.html`. Prázdný klíč = nic se neposílá.
- Události: `app_opened`, `scan_started`, `scan_succeeded`, `scan_failed` (vlastnost `reason`: `limit`, `limit_day`, `bad_key`, `offline`, `unreadable`, `no_recipe`, `no_ai`, `http`, `other`), `reread_*`, `recipe_edited`, `recipe_fixed`, `recipe_deleted`, `cook_started`, `shop_added`, `timer_started`, `voice_limit`, `gemini_key_added`, `sample_added`.
- Posílá se jen typ události, čísla a typ zařízení. Nikdy obsah receptů, fotky ani Gemini klíč. Uživatel to může vypnout v Nastavení → Soukromí.
