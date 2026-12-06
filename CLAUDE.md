# Jaktmarken – instruktioner för Claude

## Arbetsregler (gäller alltid)
- **Svara på svenska.**
- **Ändra bara i det spel användaren nämner.** Rör aldrig de andra spelen utan att bli ombedd.
- **Beskriv ändringar kort i klartext.** Användaren är inte utvecklare – undvik kodjargong.
- **Uppdatera den här filen vid varje uppladdning** (i samma commit som ändringen): skriv in vad som ändrats i "Ändringslogg" och vad som återstår i "Att göra / idéer". Användaren jobbar sporadiskt (en prompt i taget, t.ex. på tunnelbanan) och säger inte till när ett pass är slut – filen ska därför alltid vara aktuell efter varje uppladdning.
- Ändra inte spelets funktion, grafik eller balans om användaren inte uttryckligen bett om det.
- **Lägg ändringar direkt på `main` och pusha** (användarens val), så att spelet uppdateras på webbplatsen utan att användaren behöver gå in på GitHub. Testa spelet innan du pushar.

## Användarens spel (ett repo per spel)
| Spel | GitHub-repo | Spela | Status |
|---|---|---|---|
| **Jaktmarken** (detta repo) | `murwel1337/Jaktmarken` | https://murwel1337.github.io/Jaktmarken/ | har CLAUDE.md |
| Kinguin's Försvar (tower defense, multiplayer) | `murwel1337/murwel1337.github.io` | https://murwel1337.github.io/ | CLAUDE.md saknas än |
| Guld & Potatis (resurs-/krigsspel, Travian/Risk) | `murwel1337/Guld` | https://murwel1337.github.io/Guld/ | CLAUDE.md saknas än |

Obs: Kinguin's Android-app (`.well-known/assetlinks.json`) är kopplad till roten av murwel1337.github.io. Kinguin får därför inte flyttas till en undermapp utan att appen går sönder.

---

## Vad är Jaktmarken?
Ett MapleStory-inspirerat 2D-plattformsspel (sidoscroller) på svenska som spelas i webbläsaren, på dator eller mobil. Man skapar en gubbe, väljer klass, dödar monster, samlar guld och utrustning, gör uppdrag åt NPC:er och går upp i level. Spelet har multiplayer (party upp till 4) och molnsparning. Det kan installeras som app (PWA).

**Spelflöde:** inloggning (namn + 4-siffrig pinkod, eller Google) → gubbval → skapa gubbe (utseende-editor) → start i **Nybörjargläntan** (karta 21) med Gläntvakterskan Tilda.

**Styrning (dator):** piltangenter/WASD = gå och klättra · Mellanslag = hoppa · Ctrl = attack · 1–9 = snabbfält (kan bindas om) · I/C = väska · T = talanger · F = förmågor · B = butik · M = världskarta · Q = uppdragslogg · K = monsterbok · H = yrken (crafting) · P = party · Esc = meny. På mobil finns en joystick och knappar på skärmen.

## Teknik och filer
| Fil | Innehåll |
|---|---|
| `index.html` | **Hela spelet** (cirka 15 100 rader, cirka 1,5 MB): CSS på rad ~15–733, HTML ~734–861, JavaScript ~862–15098 |
| `sw.js` | Service worker: hämtar alltid från nätet först och använder en sparad kopia offline (cache `jaktmarken-v2`) |
| `manifest.webmanifest` | PWA-inställningar (namn, ikoner, liggande helskärm) |
| `icon-*.png` | Appikoner |
| `README.md` | Kort beskrivning |

- Ren HTML, CSS och JavaScript utan byggsteg och ramverk. All grafik ritas med kod på `<canvas>` (inga bildfiler förutom ikonerna). Ljudeffekterna skapas med Web Audio (`SFX`).
- **Supabase** (laddas från CDN: `@supabase/supabase-js@2`) sköter inloggning (gäst/anonym, Google), molnsparning (tabell `jaktmarken_saves`), topplista (`jaktmarken_board`), gamla namnkonton (`jaktmarken_accounts`) och lobbyn för multiplayer.
- **Multiplayer:** P2P via WebRTC. Supabase Realtime används bara för att hitta varandra och för handskakningen. TURN-server från Metered (`TURN_API`). Automatiska kanaler per karta, `PARTY_MAX = 4`, `NET_VER = 3`.
- Spelet publiceras med GitHub Pages direkt från `main` (filerna i roten).

### Hitta i index.html
Koden är uppdelad med rubrikkommentarer. Sök på rubriken (radnumren är ungefärliga och flyttar sig när koden ändras):

| Rubrik i koden | ~rad | Innehåll |
|---|---|---|
| `KONFIG: Supabase` | 868 | Supabase-URL/nyckel, TURN, tabellnamn |
| `HJÄLPFUNKTIONER` | 881 | `$`, `rand`, `clamp`, `esc` m.m. |
| `DATA: RARITIES, FÖREMÅL, KLASSER, TALANGER, MONSTER` | 904 | `RARITIES`, `GEAR`/`BASES`, `TRINK`, `CONS`, `CLASSES`, `SPELLS`, `TREES`/`TAL`, `MOBS`, konstanter för fysik och strid |
| `VÄRLD` | 1903 | Plattformar, rep och alla kartor i `MAPS` |
| `SPELTILLSTÅND` | 2665 | Det globala objektet `G` |
| `SPARNING (Supabase + lokal reserv)` | 2690 | `Auth`, `Cloud`, `saveNow`, `localSave`/`localLoad` |
| `STATS` | 2840 | Beräkning av spelarens värden |
| `INPUT` | 2929 | Tangentbord, mus, touch, tangentbindningar |
| `SPELARE OCH FYSIK` | 3093 | `makePlayer`, rörelse, hoppbanan |
| `PARTYQUEST: Solrosens skydd` | 3370 | Partyquestet |
| `STRID` | 3897 | Attacker, förmågor, plantor (Kolonilottaren), drycker, portaler, level up |
| `MONSTER & SPAWNPOINTS` | 4805 | Spawn, monster-AI, arenabossar, silvermonster |
| `PROJEKTILER` | 5338 | Pilar, viskningar, kastknivar m.m. |
| `DROPS` | 5520 | Guld och föremål som faller |
| `EFFEKTER & SKADESIFFROR`, `KAMERA` | 5615–5651 | |
| `RENDERING – BAKGRUND & TERRÄNG` | 5651 | Himmel, lager, terräng och dekor per karta |
| `RENDERING – FIGURER` | 7066 | Spelargubbar, kläder, vapen, monster |
| `NY GRAFIK (Ori-inspirerad)` | 8654 | `GFX`: nyare monster-, boss- och NPC-grafik |
| `IKONER FÖR FÖREMÅL` | 10598 | Föremålsikoner som ritas med kod |
| `HUD` | 11382 | HP/EXP-staplar, snabbfält |
| `FÖNSTER` | 11635 | Tooltips, bank, byteshandel, väska, enchanting, talanger, butik, yrken, själar, uppdragslogg, världskarta, databas, NPC:er och uppdrag, eskortuppdrag |
| `STOCKTÅGET` | 13367 | Tågresan Skogsrälsen ⇄ Träskstationen, kringresande handlare, monsterbok, meny, PWA-installation |
| `SKÄRMAR` | 14149 | Inloggning, gubbval, topplista, utseende-editor |
| `START / AVSLUTA SPEL` | 14432 | `startGame` |
| `MULTIPLAYER` | 14489 | WebRTC, kanaler, party |
| `HUVUDLOOP` | 15060 | `update(dt)` och ritloopen |

## Viktiga system

**Klasser** (`CLASSES`). Alla har tre talangträd, som låses upp i level 10 (`TALENT_LVL`). Nya förmågor kommer i level 4, 8 och 12.
- **Skogshuggare** (`skog`): yxa, Str. Har ingen mana, förmågorna kostar HP.
- **Hippie** (`hippie`): pilbåge, Agi.
- **Viskare** (`viskare`): stav, Int, målsökande viskningar, +20 % attackhastighet.
- **Psykopat** (`psykopat`): två knivar, Agi.
- **Gatuslagskämpe** (`gata`): nävar, Str, +15 % attackhastighet.
- **Kolonilottare** (`lott`): vattenkanna, Int, odlar plantor som växer i tre steg.

**Strid:** varje poäng i klassens huvudstat ger +0,2 skada (`STAT_DMG`). Bas-attacktiden är 0,75 s (`BASE_ATK_T`). Förmågor finns i `SPELLS` och talanger i `TREES`/`TAL` (inklusive T4-talanger). Alla klasser har Kullerbytta (rullning, osårbar 0,5 s). Monster kan vara silvermonster (sällsynt, `RARE_CHANCE` 1 %) med egna förmågor. Gift, bedövning och brand finns som effekter.

**Monster** (`MOBS`, ordning i `MOB_ORDER`): Flugsvamp, Blåbär, Mossaboll, Kissekatt, Vildhund, Varg, Björn, Skata, Hök, Vandrande pinne, Vandrande stock, Stockholmaren, Drakar (Askdraken, Eldtunga), Stenkula/Stenpappa, Banditer, Solros, Ödla, Krokodil, Krokoman, Varulv, Mördarsnigel. Bossar och minibossar: Krokoloco, arenans fyra bossar (bland andra Banditernas bandit) med flera.

**Föremål:**
- Raritet: Common → Uncommon → Rare → Epic → Legendary (`RARITIES`). Från level 15 droppar inga Common (`HI_DROP_LVL`).
- Utrustningsplatser (`EQ_SLOTS`): hjälm, halsband, axelskydd, mantel, bröstpansar, handskar, byxor, skor, ringar, vapen.
- **Trinkets** (`TRINK`) med specialeffekter, förbrukningsvaror (`CONS`), enchanting-scrolls, själar på utrustning och material.
- **Yrken:** Crafting och Potionär (`win craft`, tangent H).
- Väska: 40 platser (`INV_MAX`) plus en separat materialväska med 32 platser. Det finns också en bank (Bankiren Bengt i Lövbyn) och byteshandel mellan spelare.

**Kartor** (`MAPS`, numrerade): 1–4 Jaktmarken I–IV · 5 Lövbyn (stad) · 6 Drakslätten · 7 Bandittornet · 8 Stenmarken · 9 Vindklippan · 10 Arenaporten · 11–13 och 26 Arenan (boss 1–4) · 14 Pinnskogen · 15 Stockskogen · 16 Solparken · 17 Solrosängen · 18 Stockskogen II · 19 Drakslätten II · 20 Hidden Bandit lair (dold) · 21 Nybörjargläntan (start) · 22 Solstrålehöjden · 23 Skogsrälsen · 24 Stocktåget · 25 Träskstationen · 27 Träskhuset · 28 Hoppbanan (jumpquest) · 29 Ödlekällaren · 30–31 Krokodilträsket 1–2 · 32 Solrosbacken (PQ-lobby) · 33 Solrosfältet (partyquest) · 34 Björngrottan (dold) · 35–37 Varulvslyan I–III (dolda).

**Uppdrag och NPC:er:** `NPCS`-listan (~rad 12933) med uppdrag, uppdragslogg (Q), eskortuppdrag (Jägaren Ivar), efterlysningstavla, kringresande handlare (Butik Bob och Solveig Solstråle), tåg med biljett (400 guld), partyquest *Solrosens skydd*, monsterbok med bonusar (`BOOK_LVLS`/`BOOK_TIERS`), topplista, databas över uppdrag, kartor och monster samt läsbara skyltar.

**Sparning:**
- Molnsparning via Supabase för inloggade, med lokal reserv i `localStorage` (`jaktmarken_konto_<id>`).
- Autosparning var 30:e sekund om något ändrats (`G.dirty`), och även vid utloggning och när sidan stängs.
- Andra lokala inställningar: `jaktmarken_vol`, `jaktmarken_mute`, `jaktmarken_keys`, `jaktmarken_gfx`, `jaktmarken_qcol`, `jaktmarken_senaste`.
- Gamla namnkonton (namn + pinkod) kan kopplas till Google och låses då.
- `localStorage` delas av alla spel på murwel1337.github.io. Därför har alla nycklar prefixet `jaktmarken_`.

## Testa spelet
- Öppna `index.html` direkt i en webbläsare. Utan nät eller Supabase körs spelet i **lokalt läge** (sparar bara i webbläsaren).
- I Claudes molnmiljö är Supabase-CDN:en blockerad. Varningarna "Inloggningen kunde inte startas – lokalt läge" och "Failed to fetch" är därför väntade där och inget fel i spelet.
- Snabbtest: Spela → namn + pinkod → + Ny gubbe → Skapa & spela. Då ska Nybörjargläntan visas med Tilda.

## Kända buggar
- Inga buggar finns antecknade i koden (inga TODO/FIXME-kommentarer). Fyll på här när buggar upptäcks.

## Att göra / idéer
- Från koden: *Fjäder* (från Vindklippan) har ingen användning än ("Kanske användbar för hantverkare i framtiden").
- Från koden: TURN-nyckeln och Supabase-nyckeln ligger synliga i koden. Det är normalt för publika nycklar, men TURN-kvoten (20 GB/mån gratis) kan tas av andra.
- **Nästa steg (fråga användaren först):** dela upp `index.html` i mindre filer, så att framtida ändringar kräver mindre läsning.

## Ändringslogg
- **2026-12-06:** Arbetsregler: ändringar läggs direkt på `main`, och CLAUDE.md uppdateras vid varje uppladdning.
- **2026-12-06:** Omorganisation. `CLAUDE.md` lades till med beskrivning, filkarta och arbetsregler. Inga ändringar i spelet. Spelet ligger kvar i roten av sitt eget repo (användarens val), så länken är oförändrad.
