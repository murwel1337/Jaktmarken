# Jaktmarken – CLAUDE.md (projektkontext)

> Den här filen ger sammanhanget för varje ny session. Spelet ligger i **en enda fil, `index.html`** (~16 100 rader, ~1,6 MB).
> **Läs inte hela `index.html`.** Sök på namnen i den här filen (`grep -n`) och läs bara de delar som berörs. Radnumren är ungefärliga.

---

## 0. Arbetsregler i Claude Code (gäller alltid, går före allt annat)
- **Svara på svenska**, kort och i klartext. Användaren är inte utvecklare.
- **Ändra bara i det spel användaren nämner.** Rör aldrig de andra spelen utan att bli ombedd.
- **Lägg ändringar direkt på `main` och pusha** (användarens val), så att spelet uppdateras på webbplatsen utan att användaren behöver gå in på GitHub. Testa innan du pushar. Vid stora eller osäkra ändringar: fråga först.
- **Uppdatera den här filen vid varje uppladdning** (i samma commit): ändringsloggen (8), buggar (5), påbörjat (6) och idéer (7). Användaren jobbar sporadiskt (en prompt i taget, t.ex. på tunnelbanan) och säger inte till när ett pass är slut – filen ska alltid vara aktuell efter varje uppladdning.
- Användaren jobbar ofta från Claude-appen i mobilen.

**Användarens spel (ett repo per spel):**

| Spel | Repo | Spela |
|---|---|---|
| **Jaktmarken** (detta repo) | `murwel1337/Jaktmarken` | https://murwel1337.github.io/Jaktmarken/ |
| Kinguin's Försvar (tower defense, multiplayer) | `murwel1337/murwel1337.github.io` | https://murwel1337.github.io/ |
| Guld & Potatis (resurs-/krigsspel, Travian/Risk) | `murwel1337/Guld` | https://murwel1337.github.io/Guld/ |

Kinguin's Android-app (`.well-known/assetlinks.json`) är kopplad till sajtens rot – Kinguin får inte flyttas till en undermapp. Alla spelen delar `localStorage` (samma ursprung), därför prefixet `jaktmarken_` på alla nycklar.

---

## 1. Vad spelet är och hur det spelas

### 1.1 Spelet
- **"Jaktmarken"** är ett MapleStory-inspirerat 2D-plattformsspel med sidovy och RPG-delar. Det spelas i webbläsaren, på dator och mobil.
  - 6 klasser, level, utrustning, trinkets, uppdrag, hantverk och talanger (T1–T4).
  - Själar, scrolls, stridsdrycker, bank, handel (med återköp), arena (4 bossar), ett partyquest i 3 nivåer, minibossar, silvermonster, handlare, party, multiplayer, ett stocktåg, en hoppbana (jumpquest), dolda kartor (bland annat Björngrottan och Varulvslyan) och ett eskortuppdrag.
  - Allt ligger i **en enda HTML-fil**: vanilla JS, canvas och DOM-fönster. Inga byggverktyg och inga bilder. All grafik och allt ljud skapas med kod.
- **Språk:** spelet och all kommunikation är på **svenska**. Det gäller även kodkommentarer och speltexter.
- **Stil:** MapleStory-känsla (Henesys/Victoria Island) med svensk prägel och humor.

### 1.2 Spelflöde
- Logga in (namn + pinkod, Google eller gäst) → välj eller skapa gubbe (klass + utseende) → börja i **Nybörjargläntan** (karta 21).
- Döda monster för EXP, guld och föremål. Ta uppdrag från NPC:er (gult "!"). Gå mellan kartor genom portaler (W/↑). Välj talanger från level 10.
- Regioner (flikar på världskartan): **Lövön** (start, Jaktmarken I–IV, Lövbyn, skogarna, drakarna, arenan), **Solön** (Solparken m.m., partyquest) och **Träskregionen** (Träskhuset, hoppbanan, ödlor, krokodiler). Resa mellan regionerna sker med båt eller med Stocktåget.
- Dolda kartor nås via gömda portaler: Hidden Bandit lair (från Bandittornet), Björngrottan (från Jaktmarken IV), Varulvslyan I–III (vargportal i Jaktmarken III), Solrosfältet (partyquestet).
- Slutmål på sikt: fler regioner i en ring (se 7), allt upp mot och över level 30.

### 1.3 Styrning
- **Dator:** A/D gå, Space hoppa/prata, W klättra/portal, **S/↓ ducka** (↓ + hopp = släpp dig genom en plattform), Ctrl attack, 1–9 snabbfält. Fönster: I väska, T talanger, F förmågor, B butik, H hantverk, Q uppdragslogg, K monsterbok, M världskarta, P party, Esc meny.
- **Mobil:** joystick (dra nedåt = ducka), hopp, attack och rullning. Fyra förmågeknappar `.sk0–3` + `.skr` + `.skt` (trinket). **Allt ska synas på 740×360 utan att man behöver scrolla.**
- Riktiga fönsternamn (`data-w`): `abil`, `bag`, `bank`, `book`, `craft`, `insp`, `menu`, `merch`, `party`, `qlog`, `quest`, `settings`, `shop`, `tal`, `trade`, `wmap`.

---

## 2. Teknik

### 2.1 Hosting, filer och backend

| Sak | Värde |
|---|---|
| Live-adress | https://murwel1337.github.io/Jaktmarken/ (GitHub Pages från `main`, roten) |
| Repo | `murwel1337/Jaktmarken`, filerna ligger i roten |
| Filer i repot | `index.html`, **`lang_en.js`** (engelsk ordlista, se 3.17), `manifest.webmanifest`, `sw.js`, `icon-*.png`, `README.md`, `CLAUDE.md`. ⚠️ `privacy.html` (integritetspolicy för Google-inloggningen) nämndes i chatten men **finns inte i repot** (2026-12-06) – kolla med användaren var den ligger. |
| Supabase | Projektet "Kinguin". URL `https://ihordfvmtouxfsmmboca.supabase.co`. Publishable key i `SUPABASE_KEY` (~rad 875). |
| Tabeller | **`jaktmarken_saves`** (`SAVE_TABLE`): ett konto per inloggad användare, med RLS. **`jaktmarken_board`** (`BOARD_TABLE`): topplista. **`jaktmarken_accounts`** (`SUPABASE_TABLE`): gamla namnkonton, öppen tabell med nyckeln `name`. |
| Auth | Supabase Auth med Google (OAuth, PKCE) och anonyma användare. supabase-js laddas från jsdelivr (`Auth.init`). |
| TURN | `TURN_API` (~rad 875) = Metered-länk (`jaktmarken.metered.live`). Ifylld och fungerar. |

**PWA:**
- `"id": "/jaktmarken/"`. Får aldrig vara `"./"` eller `"/"`, eftersom det kolliderar med Kinguin.
- `sw.js`: nätet först, cachen som offline-reserv.

**Konton** (se 3.12):
- Tre lägen i `G.acctMode`:
  - `'auth'`: Google eller anonym gäst.
  - `'name'`: gammalt namnkonto med obligatorisk 4-siffrig **pinkod**, sparad som SHA-256 i `pinH`.
  - Lokalt läge.
- **GM:** bara Google-kontot `murwel.k@gmail.com` (`GM_EMAILS`, `isGM()`). GM:n kan klicka på en karta på världskartan för att teleportera dit (`gmTeleport`). På världskartans infopanel finns också knappar till alla dolda kartor. Användarens kontonamn är "Murwel".
- Användaren har även andra spel, bland annat "Kinguin's Försvar". Det ligger i roten av samma GitHub Pages-sajt och använder samma Supabase-projekt.

### 2.2 Kodens struktur (ungefärliga rader i ~15 100 – efter 2026-12-09 har allt efter rad ~1850 flyttats ned 100–1 000 rader, och efter 2026-12-11 ligger allt ~150 rader längre ned än i tabellen; sök på namnen)

**Språkmotorn (2026-12-11)** ligger allra först i `<script>` (~rad 864–1010): `LANG`, `LOC`, `setLang`, `FLAG_SE`/`FLAG_GB`, `langPicker()`, `I18N`, `L()`, `jmMissing()`/`jmSeen()`. Laddaren `<script id="langLoader">` står sist i `<head>`. Se 3.17.

**Nya zoner (2026-12-09), sök på:** `ZONE_MOBS` (data, ~1873), `TROLL1_PLATS` (kartor, ~2600), `GR_HELMS`, `zoneMobAI`/`updateZoneProj`/`drawZoneProj` (AI, ~5165), `genMineDeco`/`drawMineWall`/`drawDarkness`/`drawGas`/`updateGas`/`drawHelms` (~6570), `drawManhole`/`drawLadderUp`/`drawCrack`/`drawMineEntrance`/`drawLift` (~7400), `lyktN`…`gruvfrunN` i GFX (~10640), `NPCS.sigrid` + uppdragen (~14090).

| Rad | Sektion |
|---|---|
| 1–870 | `<head>`, CSS (mobil `body.touch …` och `@media (max-height:520px)` efter de vanliga reglerna), HTML-fönster `.win[data-w]`, HUD-element (`#arenaHud`, `#pqHud`) |
| 875 | `TURN_API`, Supabase-konstanter |
| 907 | `RARITIES`, `EQ_SLOTS`, `WTYPE`/`WT_ALL` (alla klassvapentyper), `TRINK` (964), `BASES`/`gearBase()`, bossvapen med `spec` och `WPN_SPEC_TXT`, bas-set level 22/24/25, `CONS` (1152), `makeItem` (1261) |
| 1311 | `CLASSES`, `SPELLS` (1357), Kolonilottarens konstanter (`PLANT_GROW`, `PUMP_*`, `NASS_*`, `SOL_*`), `TREES` (1385), **`T4` + hookarna `t4Stats`/`t4Aspd`/`t4Hit`/`t4Kill`/`t4Def`/`t4CdSub` (1527)**, `TAL` (1612), `ABIL` (1616), `baseHp`/`abilMaxChg`/`abilChg` |
| ~1700 | `MOBS` (`mobDefine`), arenabossar, minibossar, träskmonstren, **varulven (`MOBS.varulv` 1763, `VL_*`, `vlSwipeVis`)**, flygande −30 %, `MOB_ORDER` (1784) + `MOB_ORDER.push('varulv')`, `RARE_DEFS`/`RARE_CHANCE` |
| 1812 | `SFX` (kodgenererat ljud) |
| ~1850–2500 | **VÄRLD**: `*_PLATS` (träsk, `JQ_P`, `PQHILL_PLATS`, `PQFIELD_PLATS`, **`VL1/VL2/VL3_PLATS` 2375**), dekorgeneratorer (`genHuntDeco` har grenar per terräng, `genWolfDeco`), `drawVlRock`, `MAPS` (PQ: `MAPS[32]`, `MAPS[33]`; **Varulvslyan `MAPS[35–37]`; Björngrottan `MAPS[34]` 2424**) |
| ~2700 | `G`, `Auth`, `Cloud`, `fixAccount`, `calcStats` (2877), `rollAtk`, `atkInterval` |
| ~2950 | **INPUT** och **SPELARE**: fysik, `useInputs` (sätter `p.stillAtk`), duckning (`p.duck`, `DUCK_H`, `hitH` 3239), `hurtPlayer` (3632), trinkets (`trHit`, `trKill`), vapnens egenheter, gift, hoppbanan, arena, **partyquestet** (`PQ_LOBBY` 3375 … `drawPq`, `updatePqHud`), **Kolonilottarens plantor** (`plantSeq` … `updatePlants`, `molnbrott`, `lottAspd`/`LOTT_STILL` ~4093) |
| ~4380 | **STRID**: `useAbility` (4379), `changeMap` (4515, anropar `escortMapHook`), `hitMonster` (4569), `killMonster` (vargportal), `updateMProjs`, `arenaBossAI`, `updateMonsters` (5235, varulvens AI), `silverAI` |
| ~5430 | `fireBomb` (5430), `bombFlash`, `updateBombQ`, `updateHippie`, `updateLog`, `explode` |
| ~5660 | **RENDERING**: `ART` (5661, `ART[34]` grotta, `ART[35–37]` Varulvslyan), bakgrund, `drawLairWall`, `drawSewerWall`, **`drawCaveWall` (6181)**, `drawWolfPortal`, `drawCaveMouth`, `TERRAINS` (6350), dekor, `drawTerrain`, `spriteFx`, `drawThornShell`, spelarens figur (`drawChar` 7887, duck-pose, whiskyflaskan `drawCarryBottle`, `eyeN`, `TORSO`, hattar), `drawKanna` |
| 8658 | **`GFX`-modulen** (IIFE): monster-, NPC- och spelargrafik. `renderCre`, `LOOKS` (inkl. `ivar`), `MOB`, `wrap(fn,skala)`, `NPC_K=.68`. Träskmonster, `snigelN`, **`varulvN` (9985)**. Efter modulen: `measureDraw`/`mobTop`/`charTop` (10134), `drawMonster` (10159), plantgrafik + `drawPlants`, `drawOthers` |
| ~10600 | Ikoner (`drawIcon`, `SPECIAL_ICON`, `trinkIcon`, `iconCanvas` 11346 med automatisk krympning), HUD, `buildHotbar` (11462), `paintCd` |
| 11639 | **FÖNSTER**: `openWin`, `showTip`/`itemHtml`, väska, talanger (`renderTal` 12249, rutnätet `.ttiers`), butik, scrolls, `drawPortrait` |
| 12409 | `RECIPES` och hantverk, själar (`SOUL_KEYS`, `soulDeltas` 12534, `soulGain`, `soulUp`) |
| ~12650 | Världskarta (**`WM_POS` 12658**, `wmShown`, `wmDiff`, `ISLES` 12674, `paintWorld`, `renderWmap` 12798), **databas** (`openDatabase`) |
| 12934 | `NPCS`, `QUESTS` (12959), `QUEST_SHORT`, **Varulvslyan-uppdrag + eskort (`NPCS.ivar` 13225, `ESC`, `startEscort` 13284, `updateEscort`, `escortMapHook`, `drawEscort`, `drawWantedBoard`, `spawnWolfPortal` 13351, `curPortals` 13356)**, `QUEST_ORDER`, `QUEST_CHAINS`, stocktåget, handlare (`MERCH`) |
| ~13700 | `carryBottle` (13728), `goalName`/`goalShort`, `questEvent`, `pickCard`, `claimQuest` (13793), `renderQuest` (block för `npc.arena` och `npc.pq`), `renderQuestLog`, `drawNpcs` (filtrerar med `npcVis`) |
| 14182 | Inloggning (`showLogin`, …), `showSelect`, `showCreate` |
| 14435 | `startGame`, `leaveGame` |
| ~14495 | **MULTIPLAYER** (`NET_VER=3`, `PARTY_MAX=4`), `Sig`, automatiska kanaler, party, nätmeddelanden (bl.a. `wportal`) |
| 15071 | Huvudloop `frame` (dt max 0,05). `updateEscort(dt)` körs efter `updateMonsters`. |

### 2.3 Ändra filen säkert
- **Läs inte hela filen.** Använd `grep -n` och `sed -n 'a,bp' | cut -c1-300` för att läsa bara det som behövs. Många rader är mycket långa.
- **Ändra med Python-patchskript** som byter exakt text och kontrollerar antalet träffar:
  ```python
  F='index.html'; s=open(F,encoding='utf-8').read()
  def R(a,b,cnt=1):
      global s; n=s.count(a); assert n==cnt,(n,a[:120]); s=s.replace(a,b)
  R("gammal exakt text", "ny text")
  open(F,'w',encoding='utf-8').write(s)
  ```
  - Slår en assert till: läs koden igen i stället för att gissa.
  - Större kodblock skrivs först till egna `.js`-filer (t.ex. i en `snip/`-mapp) och klistras sedan in med `R(ankare, open('x.js').read()+ankare)`.
- **Syntaxkontroll efter varje patch:**
  ```bash
  awk '/<script>/{f=1;next}/<\/script>/{f=0}f' index.html > /tmp/x.js && node --check /tmp/x.js
  ```
  Det finns ett enda `<script>`-block.
- ⚠️ **`//` som äter kod:** många rader har flera satser och en kommentar på slutet. Lägg aldrig in kod efter en `//` på samma rad. Använd `/* */` eller en ny rad.
- I Claude Code redigeras `index.html` direkt i repot. Lägg testskript och arbetsfiler i scratchpad/tmp, **inte** i repot.

### 2.4 Testa (Playwright i Python, Chromium)
- **I Claude Codes molnmiljö:** Python-Playwright finns **inte** – skriv testerna i Node (`require('playwright')`, samma API med camelCase). Att starta en lokal webbserver i bakgrunden (`python3 -m http.server`) nekades av behörighetsspärren 2026-12-06. Öppna i stället filen direkt: `URL='file:///home/user/jaktmarken/index.html'`. Då registreras ingen service worker (spelet kräver https/localhost), och CDN/Supabase är blockerade av nätet – mocka dem med `page.route` som nedan. Playwright och Chromium är förinstallerade (Node: `require('playwright')`).
- (I chatten användes en server: `(pkill -f "http.server 8765"; nohup python3 -m http.server 8765 >/dev/null 2>&1 &); sleep 1; timeout 250 python3 test.py`.)
- **Supabase och supabase-js måste mockas.** Spara som `mocksb.js`:
  ```js
  export function createClient(url,key,opts){
    const K='mock-auth'; let session=null; try{ session=JSON.parse(sessionStorage.getItem(K)||'null'); }catch(e){}
    const subs=[]; const set=s=>{ session=s; sessionStorage.setItem(K,JSON.stringify(s)); subs.forEach(f=>f(s?'SIGNED_IN':'SIGNED_OUT',s)); };
    const mk=anon=>({access_token:'tok'+Math.random().toString(36).slice(2), user:{id:'u-'+Math.random().toString(36).slice(2,10), is_anonymous:anon, email:anon?null:'test@x.se', user_metadata:anon?{}:{full_name:'Test Person'}}});
    return { auth:{
      onAuthStateChange(f){ subs.push(f); return {data:{subscription:{unsubscribe(){}}}}; },
      async getSession(){ return {data:{session}}; },
      async signInAnonymously(){ set(mk(true)); return {data:{session}, error:null}; },
      async signInWithOAuth(){ window.__oauth=1; set(mk(false)); return {error:null}; },
      async linkIdentity(){ window.__link=1; const s={...session, user:{...session.user, is_anonymous:false, email:'test@x.se'}}; set(s); return {error:null}; },
      async signOut(){ set(null); return {error:null}; } },
      channel(){ return {on(){return this;}, subscribe(){}, track(){}, send(){}}; }, removeChannel(){} };
  }
  ```
- **Hjälpfunktion `t1.py`.** Sätt `t1.URL='http://localhost:8765/index.html'` i testet. `setup` tar även `ctx=` för att öppna flera sidor i samma context (multiplayer).
  ```python
  from playwright.sync_api import sync_playwright
  URL='http://localhost:8765/index.html'
  MOCK=open('mocksb.js').read()
  def mockroutes(pg, old=None):
      pg.route('https://cdn.jsdelivr.net/**', lambda r:r.fulfill(status=200,content_type='application/javascript',headers={'Access-Control-Allow-Origin':'*'},body=MOCK))
      def h(r):
          body='[]'
          if old and 'jaktmarken_accounts' in r.request.url and r.request.method=='GET': body=old
          r.fulfill(status=200,content_type='application/json',body=body if r.request.method=='GET' else '')
      pg.route('https://ihordfvmtouxfsmmboca.supabase.co/**', h)
  def setup(b, w=1280, h=720, mobile=False, cls='skog', name='Testa', q='', ctx=None):
      ctx=ctx or b.new_context(viewport={'width':w,'height':h}, has_touch=mobile, is_mobile=mobile)
      pg=ctx.new_page(); errs=[]
      pg.on('pageerror', lambda e: errs.append(str(e)+' @ '+(e.stack or '')[:400]))
      pg.on('console', lambda m: errs.append(m.text) if m.type=='error' else None)
      mockroutes(pg); pg.goto(URL+q); pg.wait_for_timeout(700)
      pg.fill('#inName', name+cls); (pg.fill('#inPin','1234') if pg.query_selector('#inPin') else None); pg.click('#btnPlay'); pg.wait_for_timeout(500)
      pg.click('#btnNew'); pg.click(f'.clcard[data-cls={cls}]'); pg.fill('#inChar', name+cls[:3]); pg.click('#btnCreate'); pg.wait_for_timeout(800)
      return ctx, pg, errs
  ```
  - Felet "A bad HTTP response code (404) … fetching the script" är alltid första posten i `errs` (service workern). Ignorera det: titta på `errs[1:]`.
  - Klasser: `skog`, `hippie`, `viskare`, `psykopat`, `gata`, `lott`.
- **Vid små ändringar** (t.ex. talanger) räcker ett kort test. Vid större ändringar: dator (1280×720), mobil (915×412 och 740×360) och multiplayer. **Titta alltid på skärmdumparna.**
- **Party i test:** använd riktiga flödet – värden kör `partyInvite(gästensId)`, gästen klickar `#ptyAsk [data-pq=ok]` (OBS: `data-pq` hör till party-frågan; PQ-knappen heter `data-pqgo`).
- **Balanssimulering** (för att jämföra klasser/träd): i sidan, linda `hitMonster` för att summera skada mot `m.dummy`, linda `updateMonsters` så att alla andra monster filtreras bort och dummies får `hp=1e7`, `m.plat=platById.g1` (annars teleporterar Shadowstep fel) och placeras relativt `G.p.x`. Kör rotationen i samma krok varje bildruta (`knownAbils()` + `useAbility('attack')`, fyll HP/mana, hoppa ibland). Dela ut talanger med `canLearn(TAL[id])`/`learn(id)` tills `charAvail()` är 0. Mät skada per **speltid** (`G.time`). Maskinen hade 2 kärnor: kör högst 2 webbläsare parallellt, i bakgrunden.
- ⚠️ **`canLearn` kontrollerar inte att trädet hör till klassen.** Loopa bara över `CLASSES[cls].trees` när du delar ut talanger i test.
- **Hitta grafikfel automatiskt:** `measureDraw(fn)` (se 3.14) ger en ritnings verkliga utbredning.
- **Monstergalleri:** rita på en egen canvas med `MOB_DRAW[typ](c,{type,x,y,d:MOBS[typ],t:G.time,state:'walk',dir:1,id:i,ns:true})` (gärna `c.scale(2.6,2.6)`), jämför med varg och björn.
- **Gammal sparfil:** skapa en gubbe i en äldre version av filen, ladda sedan den nya filen i samma context (samma localStorage), logga in med samma namn och pinkod och kör `startGame(G.acct.chars[0])`.
- **Multiplayer (`?testnet=1`, BroadcastChannel):**
  - Flera sidor **i samma context**, eftersom BroadcastChannel inte går mellan contexts.
  - **Automatiska kartkanaler** är standard: spelare på samma karta hamnar i samma kanal efter ~5–15 s. Vänta tills både `Net.role` är satt och `Object.keys(G.others).length>0` hos båda.
  - Det manuella läget finns kvar i koden: `netHost()`, `netJoin(id)`.
  - **Sätt `G.p.inv=9999` på båda** efter kartbytet, annars kan spelarna dö av monster medan de väntar på anslutningen (då slutar monstren sikta på dem).
- **Nyttiga anrop i `page.evaluate`:**

  | Vad | Anrop |
  |---|---|
  | Level | `G.ch.level=N; recalc()` |
  | Byt karta | `changeMap(id,x,y)` |
  | Föremål | `makeItem(base,rar,true)`, `addStack(id,n)` |
  | Strid | `hitMonster(m,dmg,{})`, `useAbility(id)`, `learn(talId)` |
  | Uppdrag och NPC | `talkTo(npc)`, `acceptQuest(id)`, `questState(id)`. Sätt uppdragsläget direkt med `G.ch.quests.x={state:'active',prog:{}}`. `claimQuest(id, val)` kräver att man står på NPC:ns karta. |
  | Fönster | `openWin('bag')`, `closeWin(...)`, `openDatabase()`. Världskartan: `G.ui.wmSel=id; G.ui.wmIsle='lov'|'sol'|'trask'; openWin('wmap')` |
  | Miniboss | `spawnMini(curMap().mini)` |
  | Arenan direkt | `G.arenaRun=true; G.arenaN=1; changeMap(26,200,900)` |
  | Eskort | `changeMap(37,3190,640); talkTo('ivar'); acceptQuest('vlesc')` |
  | Vargportal | `spawnWolfPortal(x,y)` |

- **Fallgropar i testerna:**
  - En testgubbe har **inget vapen**. Utrusta med `G.ch.eq.vapen=makeItem('yxa23','rare',true); recalc()`.
  - Talangpoäng: 1 per level från 10. För 18 poäng i ett träd behövs level 30 (för T4: minst 9 i trädet).
  - Speltiden går ~7 % långsammare än verklig tid i headless.
  - Om `G.p.x` blir en sträng, t.ex. `changeMap(id,'start')`, går allt sönder.
  - Sätter man `G.p.rollT` direkt utan `rollDir` blir `p.x` NaN – använd `useAbility('roll')`.
  - Spelaren har skyddstid efter träff (`p.inv`), och agi ger undvikande.
  - Portaler används bara när spelaren står inom ~40 px från portalens x och på samma y.
- Funktioner i GFX-modulen (IIFE) syns inte globalt, t.ex. `TAU`, `pp`, `eyeM`. Globala hjälpare är bland andra `circ`, `line`, `rr`, `ell`, `mixHex`, `lerp`, `clamp`, `rand`, `pick`, `particle`, `sparks`, `mkCv`, `seeded`.

---

## 3. Viktiga system och hur de hänger ihop

### 3.1 Klasser och talanger

| id | Namn | Huvudstat | Vapen | Förmågor (level) | Talangträd (1 / 2 / 3) |
|---|---|---|---|---|---|
| `skog` | Skogshuggare | Str | `yxa` | `kraftslag` 4, `stockrull` 8, `s_skalv` (Jordskalv) 12. Kostar HP, ingen mana. | `smash`, `bark` Hård som bark, **`skog_c` Djungelvrål** |
| `hippie` | Hippie | Agi | `bage` | `bombpil` 4, `flower` 8, `pilregn` 12 | `hippie` Hippie-ki-yay, `hippie_b` Snajp, `hippie_c` Boomer |
| `viskare` | Viskare | Int | `stav` | `eko` 4, `rotter` 8, `v_irrbloss` 12 | `schh`, `visk_b` Baktalare, `visk_c` (platshållare) |
| `psykopat` | Psykopat | Agi | `kniv` ×2 (`vapen2`) | `backstab` 4, `shadowstep` 8, `knivsits` 12 | `psyko`, `tjur`, `kast` |
| `gata` | Gatuslagskämpe | Str | `nave` | `skalla` 4, `turbo` 8, `bodyslam` 12 (+ `rund` T3) | `gata_a`, `gata_b`, `gata_c` |
| `lott` | **Kolonilottare** (användaren kallar den ibland "Botaniker") | Int | `kanna` (vattenkanna) | `pumpa` 4, `nassla` 8, `solros` 12 | `lott_a` Grönsakslandet, `lott_b` Ogräset, `lott_c` Växthuset |

**Talangsystemet:**
- Klassträden låses upp i level 10, med 1 poäng per level.
- `tierReq(tier)=3*(tier-1)`: T2 kräver 3 poäng i trädet, T3 kräver 6, **T4 kräver 9**.
- Talanger kan ha **`need:['id',n]`**, ett krav på poäng i en annan talang (`canLearn`, `renderTal`).
- Kontoträdet `konto` delas av alla gubbar.
- Okända talanger tas bort i `startGame`, och poängen betalas tillbaka.
- **Talangfönstret** visar nivåerna som ett rutnät `.ttiers`: 2 kolumner på dator och 4 på mobil (T1–T4 bredvid varandra). Fönstret täcker hela skärmen på mobil, och rutan om Förmågor (`.abils`) är dold där. ⚠️ Klassnamnet `.tiers` används redan av en annan del av UI:t (~rad 554) – använd inte det.

**T4-talanger (2 per träd, 3 nivåer, `T4` i ~1527)** läggs in i `TREES[...].talents` innan `TAL` byggs. Effekterna sitter i hookar:
- `t4Stats(s,ch)` i `calcStats` (efter `s.mpReg`)
- `t4Aspd()` i `atkInterval`
- `t4Hit(m,dmg,o)` i `hitMonster` (bara egna träffar, `!o.by`)
- `t4Kill(m)` i `trKill`
- `t4Def(o)` i `hurtPlayer`-kedjan (inte `raw`)
- `t4CdSub(id)` i `useAbility`, som drar av sekunder från nedkylningen innan cdr (`T4_CD`)

Specialfallen sitter direkt i koden: `s4_vral` i Jordskalv-loopen, `b4_stor` i `fireBomb`, `ko4_kurb` i `pumpBoom`, `g4_flod` i kombotimern.

| Träd | T4-talanger |
|---|---|
| `smash` | `s4_avv` Avverkning (+8/16/24 % mot fiender under 50 % HP), `s4_blod` Blodtörst (helar 2/4/6 % max-HP per kill) |
| `bark` | `s4_ek` Ekens styrka (+5/10/15 % max-HP), `s4_harts` Härdad kåda (−10/20/30 % skada medan Kådläkning är aktiv) |
| `skog_c` | `s4_vral` Urvrål (Jordskalv bedövar 0,5/1/1,5 s), `s4_djung` Djungelns lag (+3/6/9 % attackhastighet per fiende inom 160 px, max 4) |
| `hippie` | `h4_tand` Snabbtändare (Bombpil −1/2/3 s), `h4_lyck` Lyckoträff (krit: 10/20/30 % chans att alla nedkylningar −1 s) |
| `hippie_b` | (har redan `n_kill`) + `n4_hs` Huvudskott (basattack mot mål > 250 px: +10/20/30 %) |
| `hippie_c` | `b4_stor` Megasmäll (Bombpil +15/30/45 %), `b4_brand` Brandfarligt (brinnande mark +25/50/75 %) |
| `schh` | `v4_mana` Manatidvatten (+15/30/45 % manareg), `v4_sus` Susande eko (Ekande viskning −1/2/3 s) |
| `visk_b` | `v4_lang` Seglivat skvaller (rykten +15/30/45 %), `v4_skad` Skadeglädje (3/6/9 % max-mana per kill) |
| `visk_c` | – (trädet är fortfarande tomt) |
| `psyko` | `p4_gift` Dödligt gift (blödning +15/30/45 %), `p4_ren` Rensa bordet (kill: Shadowstep −1/2/3 s) |
| `tjur` | `t4_rus` Blodrus (krit: +5/10/15 % attackhastighet i 3 s), `t4_sen` Senskära (krit: −15/25/35 % fart i 2 s) |
| `kast` | `k4_sits` Snabb sits (Knivig sits −2/4/6 s), `k4_dans` Dödsdans (kill: 15/30/45 % chans till två knivar åt sidorna, 120 %) |
| `gata_a` | `g4_mur` Tegelvägg (−3/6/9 % all skada), `g4_hamn` Hämnd (efter att du tagit skada: nästa slag inom 4 s +20/40/60 %) |
| `gata_b` | `g4_flod` Flödet (kombon nollställs efter 3/4/5 s i stället för 2), `g4_gard` Gardering (−10/20/30 % skada under Turboslag) |
| `gata_c` | `g4_lyft` Suplex (Bodyslam −1/2/3 s), `g4_balt` Mästarbältet (+4/8/12 % max-HP) |
| `lott_a` | `ko4_skord` Skördefest (kill: 10/20/30 % chans till en Pumpa-laddning tillbaka), `ko4_kurb` Kurbits (fullvuxna pumpor +15/30/45 %) |
| `lott_b` | `ko4_snabb` Snabbväxande (Nässlor −2/4/6 s), `ko4_gift` Giftig jord (gödselgiftet +20/40/60 %) |
| `lott_c` | `ko4_skydd` Solskydd (−5/10/15 % skada i solrosens sken), `ko4_sol` Solkraft (Solros −3/6/9 s) |

**Skogshuggaren:**
- **HP-kostnad:** Kraftslag och Stockrullning kostar **10 % av bas-HP** (`hp:10, hpBase:true` i `SPELLS`). `baseHp(ch)` = 100 + 5·Str från level enbart (5 + level−1, och +level−1 till för huvudstaten). Det ger ungefär 12,5 + 1 HP per level. Jordskalv kostar fortfarande 5 % av max-HP.
- **Stockrullning** rullar tills den träffar en vägg eller kartans kant (`LOG_LIFE=60`).
- **Djungelvrål (`skog_c`):**

  | Talang | Nivå | Effekt |
  |---|---|---|
  | `dj_vid` Vidsträckt skalv | T1 | Jordskalv når 20/40/60 % längre (radie 210 som bas) |
  | `dj_svep` Svepande hugg | T1 | Basattacken träffar en extra fiende för 20/40/60 % |
  | `dj_efter` Efterskalv | T2 | Varje fiende du dödar (`trKill`) sänker Jordskalvs nedkylning 0,5/1/1,5 s |
  | `dj_kraft` Bred smäll | T2 | Kraftslag når 50/100/150 % längre framåt (inte högre) |
  | `dj_skalv` Vrålande skalv | T3 | Jordskalv +10/20/30 % skada. På nivå 3: **2 laddningar** |
  | `dj_int` Djungelvisdom | T3 | Varje Int ger +1/2/3 max-HP |
- Övrigt: `s_karn` Kärnved ger +10/20/30 % på attacken från Str.

**Laddningar (charges):**
- `abilMaxChg(id)` ger antal laddningar (Jordskalv med `dj_skalv` 3, Pumpa med `ko_pumpor`). `abilChg(id)` ger `{mx, n, next, C}`.
- `p.cds[id]` = tid tills **alla** laddningar är tillbaka. En användning lägger till en nedkylning.
- **En laddning per tryck:** `useAbility` sätter `p.chgHold[id]`. `useInputs` anropar inte förmågan igen förrän knappen (tangent eller mobilknapp) släppts.
- `paintCd` visar antalet laddningar i `.cnt` (på mobil uppe till höger på knappen).

**Hippien:** Snajp (`n_slow` Tålamod: −5/10/15 % attackhastighet, +10/20/30 % skada **bara på basattacken** (i `basicAttack`, inte i `rollAtk`), `n_range`, `n_glas`, `n_wait`, `n_kill`, `n4_hs`), Boomer (`b_brand`, `b_extra`, `b_kedja`, `b4_stor`, `b4_brand`). Bombpil 150 %, bedövar 1,5 s, 12 s nedkylning. Pilarna når 125 px uppåt (`HIPPIE_UP`).
- **Förutse dödsfall:** `inboundDmg(m)` = skadan i pilar/bomber som redan flyger mot monstret (+ väntande bomber), `doomed(m)` = den räcker för att döda. `rangedTarget(range, ned, upp, avoidDoomed)` hoppar över dömda mål. Basattacken och Bombpil väljer i första hand ett odömt mål (annars närmaste).
- **Extra smällare (`b_extra`):** läggs i `G.bombQ` och skjuts `EXTRA_BOMB_DELAY=0.22` s efter pilen med egen animation (`bshoot`). Hittar den inget odömt mål inom räckhåll skjuts den **inte** (ingen bomb ut i tomma intet). `updateBombQ` körs i `updateHippie`.
- **Animation `bshoot`** (Bombpil och Extra smällare): luta bakåt, bågen snett upp, lång spänning, kraftig rekyl (`ANIM.bshoot`, `poseOf`). `bombFlash` ger gnistor och rök vid bågen. Posen skickas över nätet som vanligt.

**Kolonilottaren (`lott`):**
- **Basattack `mode:'water'`:** vattenstråle, 300 px, ingen mana (`WATER_RANGE`). Vattnar plantor den passerar (+1 s tillväxt, `waterPlant`/`waterTick`). **Målval:** närmaste mål vinner – en planta som inte är fullvuxen (`thirstyPlant`) vattnas hellre än en fiende längre bort.
- **Stå still och håll inne attack:** +20 % attackhastighet (`LOTT_STILL`, `p.stillAtk` sätts i `useInputs` när attack hålls, ingen riktning, på marken, `|vx|<1`; används i `lottAspd`).
- **Plantor** (`G.p.plants`, försvinner vid kartbyte): växer i 3 steg (`PLANT_GROW=[3,6]` s). Bara ägaren räknar skada/läkning; andra ser dem via `pl` i nätläget. **Flera av samma sort kan stå samtidigt** tills livstiden tar slut (inget ersätts). En planta med `noWater` går inte att vattna.
- **Placering (`plantSpot`):** står du på en plattform: samma plattform. **I luften: närmaste plattform (`platNearest`), även en ovanför** – för att jobba i lager.
- **Pumpa** (cd 8): exploderar när en fiende kliver på den. Skada `PUMP_MULT=[1.04,2.08,3.9]` (104/208/390 %, höjt +30 %) i radie 100. **Bedövar `PUMP_STUN=[.5,.75,1]` s efter steg.** Står i upp till **3 minuter** (`PUMP_LIFE=180`).
- **Nässlor** (cd 15): snår 150 px, 15/30/45 %/s + slow **20/30/40 %** (`NASS_SLOW`), 9 s (`kind:'thorn', quiet:true`). Träffytan når **120 px upp mot flygande monster** (50 px mot andra) i `inNettle`.
- **Solros** (cd 30): helar dig + party (`heal`, värden vidarebefordrar mellan gäster) 1/2/3 %/s, skjuter frön som fullvuxen, 15 s.
- **Träd** (6 talanger × 3 nivåer i varje + 2 T4): Grönsakslandet (`ko_grod`, `ko_vatt`, **`ko_pumpor` = 1/2/3 extra laddningar på Pumpa** via `abilMaxChg`, `ko_jatte`, `ko_self`, `ko_pris`), Ogräset (`ko_brann`, **`ko_gods` Gödselvatten staplas 3 gånger** (`max:3` i `addBleed`), `ko_bred`, `ko_kvav`, `ko_feber`, **`ko_ogras` Ogräs överallt: småsnåren är fullvuxna direkt och kan inte vattnas** (`g:PLANT_GROW[1], st:3, noWater:true`)), Växthuset (`ko_sol`, `ko_fro`, `ko_hard`, `ko_foto`, `ko_lang`, `ko_vaxthus`).
- Kontobonus `ACCT_BONUS.lott`: +0,5 HP-reg per steg. Utseende: halmhatt (`hatK:'halm'`), `TORSO.lott` (rutig skjorta + hängselbyxor).

**Psykopat:**
- Två knivar. Huvudhanden gör 100 % och andra handen 50 % (`OFF_MULT`). Basattacken växlar hand via `p.atkVar` (1 = andra handen).
- **Stark vänsterhand (`t_off`, 10/20/30):** andra handens vapenattack × (1+v) (i `calcStats`: `s.oMin/s.oMax`), och huggen med andra handen får nedkylning ÷ (1+v) (i `startAtkAnim`). Den gamla bonusen "+% skada" är borttagen.
- **Knivig sits under kullerbyttan** (`p.rollT>0`): knivarna flyger rakt åt höger och vänster (`g:0`, `vy:0`, räckvidd `KNIV_SIDE=560`). Nätet får flaggan `ng` så att gäster också ritar dem utan gravitation.

**Gatuslagskämpe:** Rundhusspark har en andra spark (`rundKick2`) som kräver att knappen släppts. Kombon nollställs efter `2+tv('g4_flod')` s utan träff.

### 3.2 Stats och formler (`calcStats`)
- Basstats = 5 + (level−1) + monsterbok + kontotalanger + elixir. Huvudstaten får dessutom +1 per level.
- **Max-HP = 100 + Str·5** + kontobonus (+ Djungelvisdom, + T4 `s4_ek`/`g4_balt` i procent).
- **HP-reg = Str·0,05**, **dubbelt för närstridsklasser** (`MELEE_CLS = ['skog','psykopat','gata']`).
- Max-mana bygger på Int.
- Krit, undvikande och nedkylning: `agiPct × STAT_SCALE (0,7)`. Armor × `ARMOR_EFF (0,6)`, och sedan **`s.armorEff = armor × AGI_PCT(level)`** (samma level-skalning som Agi → krit, −5 %/level procent på procent). Skadan vid beröring blir `100/(100+armorEff)`. `s.armorRed` = % mindre beröringsskada (visas i Stats). Exempel med full rare-utrustning på sin level: lvl 10 −19 %, lvl 20 −23 %, lvl 30 −21 %. Skyddstid efter träff `HURT_INV = 1.44` s.
- **Attackhastighet:** `atkInterval` = bas / (1 + `G.stats.aspd` + `rageAspd()` + `trAspd()` + `lottAspd()` + `t4Aspd()`).
- **EXP (kurva v4, 2026-12-06):** `expReq` = `expReqOld` (+50 %/level) för level 1–9, sedan `EXP_TAB` med `EXP_STEP`: **+28 %/level 10–14, +22 % 15–19, +15 % från 20** (lvl 10: 492, 15: 1 610, 20: 4 101, 25: 8 248, 30: 16 590). Den förra kurvan heter `expReqV3b`. Sparfiler migreras med `c.xpv` (4 = nuvarande; samma andel av leveln behålls). Nya gubbar skapas med `xpv:4`.
- **Uppdrags-EXP:** `exp × 1,2 × 2` vid laddning, sedan en egen kurva för uppdrag med level ≥ 8 (ungefär 16–60 monster på uppdragets level). Nya uppdrag ska läggas in **före** raden `for(const id in QUESTS) QUESTS[id].exp=...`, annars räknas EXP:n inte om. Efter kurvan: `QUESTS.wh1.exp*=2` och `QUESTS.vlesc.exp*=3`.
- Döden kostar 3 % av EXP för leveln.
- **Monsterboken:** `BOOK_LVLS = [10,100,300,1000,3000,10000]` (+5 % EXP per nivå, 1 poäng per nivå). Arenabossar och sällsynta har egna kortare listor (`book:`). `BOOK_TIERS` byggs ut automatiskt.
- **`hurtPlayer(dmg, dir, o)`:** `o.noDodge` = går inte att undvika (varken Agi eller Kattens bjällra), `o.raw` = ingen armor eller skadereduktion. Returnerar `false` om skadan undveks.
- **Armor minskar BARA beröringsskada** (`o.melee`, som bara sätts i kontaktkollen mot monster och för varulvens klor). Projektiler, monsterförmågor, gift, giftpölar och taggbuskar påverkas inte av armor. Övriga reduktioner (Barkelixir, `s_bark`, stridsdryck, trinkets, `t4Def`) gäller fortfarande allt utom `raw`. Fönstret Stats visar "Armor X (mot beröring)".
- **Ducka:** ↓/S eller joystick nedåt på marken → `p.duck` (inte under klättring, rullning, knuff, Turbo, Bodyslam, anfall eller spark). Man kan inte gå medan man duckar, och ett anfall får gubben att resa sig. Träffytan mot **projektiler** blir `p.h×DUCK_H (0,5)` via `hitH(p)` (giftdroppar, strålar, `G.mprojs`). Beröringsskada påverkas inte. Posen `'duck'` (`drawChar`: `rotate(.22)`, `scale(1.1,.6)`) skickas över nätet som vanligt.

### 3.3 Föremål, stackar, scrolls, själar och handel
- `RARITIES` common → legendary. **Monster level 15+ (`HI_DROP_LVL`) droppar aldrig Common** från `pool`/stenvapen: `rollRarityHi` med Uncommon 22,5 % och Rare 7,5 % (×1,5), resten = ingen drop. Silvermonster, `loot`, `rwpn`, `oneOf` m.m. påverkas inte. Databasen räknar med `hiDropF(d)`. `gearBase(id,slot,namn,req,wtype?)` ger automatiska stats. `BASES[id].look` styr utseendet (`LW_PAL`, `lookMark`; nytt: `LW_PAL.vulv`).
- **Stackar:** drycker och material 100, scrolls 20, själar 1000.
- **Scrolls:** 6 platser per föremål och 60 % chans (`SCROLL_CHANCE`). En scroll kan ha egen `chance`. `target`: `'weapon'`, `'handskar'`, `'gear'`, `'any'`, `'jewel'`. Scrollbonusar sparas i `it.sb` (vapenattack under `sb.atk`).
  - **Butiken (B):** `scrStr/Int/Agi` = +2, `scrAtk` = **+1**.
  - **Från monster** (`scrDropTiers(lvl)`, aldrig butikens): tier 2 = +3 stat / **+2 vapenattack**, tier 3 = +4 / **+3**, tier 4 = +5 / **+3** (`scrAtk4`, epic). Text i `SCR_DROP_TXT`. Epic-attackscrollen ger samma som rare – användaren har fått frågan om den ska skilja sig, men inte svarat.
  - `scrAtk5` (Bob, +5), `scrJew` (Solveig, smycke +2 attack), `scrGlov` (handskar +2 attack), `scrReset`, `scrInt5` (utrustning +5 Int, 30 %).
- **Själar** (`sjal1/2/3/4`) uppgraderar utrustning.
  - **Regler (nya):** rustningens **armor** +20 %. **All attack (även vapnets `atkMin`/`atkMax`)** och övriga stats (Str/Int/Agi, `atk`, `move`, `xp`, `cdmg`, `dodge`, `aspd`, `hpreg`, `cdr`) +10 %. Avrundat till heltal, **minst +1** per stat som finns på föremålet.
  - Procenten räknas på föremålets nuvarande värde **inklusive tidigare själar men utan scrollbonusen** (`it.sb`), så bonusen växer för varje nivå.
  - Koden: `SOUL_BASEK=['armor']`, `SOUL_EXTRA`, `SOUL_KEYS(it)`, `soulDeltas(it)`, `soulGain(it)`, `soulTxt`, `soulUp(uid)`. Allt som lagts till sparas i `it.soulAdd`. Det gamla fältet `it.sbase` används inte längre men tas inte bort.
  - `soulType`: req ≤5 liten, ≤15 mellan, ≤30 stor, **31+ gigantisk (`sjal4`)**. Drop i `killMonster`: lvl ≤5 20 %, ≤15 10 %, ≤30 5 %, **31+ 3 % gigantisk**. Slå ihop 3 → 1 uppåt (`SOUL_MERGE`: 10/30/**90** guld), dela 1 → 3 nedåt gratis (`up`/`down` i `CONS`). Själpanelen visar 4 kort.
- **Bossvapen med egenhet:** `BASES[id].spec`, texten i `WPN_SPEC_TXT`, effekten i `trHit`. Proc-träffar får `o.proc` och kan inte proca igen.

  | spec | Vapen | Effekt |
  |---|---|---|
  | `dbl`, `stun`, `haste` | Draktand, Stenklubba, Magisk pinne | Äldre bossvapen |
  | `jarn` | `yxaBB` Järnfienden (epic lvl 24) | 6 %: basattacken slår två extra gånger |
  | `aska` | `bageBB` Åskfury | 10 %: blixt till upp till 3 fiender (60 %), saktar 20 % i 3 s |
  | `natt` | `stavBB` Nattfallet | 8 %: fienden tar 30 % mer skada i 4 s (`vulnMonster`) |
  | `liv` | `knivBB` Livsstjälaren | 10 %: +50 % skada och helar halva skadan |
  | `kors` | `naveBB` Korsfararens nävar | 6 %: helar 5 % max-HP och +20 % skada i 8 s |
  | `gift` | `*Krok` (rare lvl 25, från krokodiler) | 20 % på basattack: −20 % fart och 30 skada/s i 5 s |
  | `moln` | `kannaBB` Molnbrottet | 10 %: alla dina plantor växer ett steg, fiender nära målet tar 60 % |
- **Vattenkannor** (`kanna`) finns på alla nivåer som de andra klassvapnen: `kanna1` (start), 2, 5, 8, 12, 15, 17, 20, 21, 22, 23, 24, 25, `kannaBB`, `kannaKrok`, `stKanna`, `crkanna1–5`. Utseende i `kannaPal`/`drawKanna`. **Ny vapentyp = lägg den i `WT_ALL` och i alla drop-pooler/recept (`outCls`), `CLS_WT`, `STONE_WPN`, `CR_MAIN`, `WPN_MAIN`.**
- **Bas-set:** `BB_POOL` (Kungsbanditens, level 24), `ODLA_POOL` (Ödle-, level 22), `KROK_POOL` (Krokodil-/Träsk-, level 25).
- **Snigelns föremål:** material `snigelslem`, rare `snigelhus` Snigelhuset (hjälm, 0,2–0,4 %), recept `crBootSlem` Slemtofflorna.
- **Varulvens föremål:** material `varulvsklo` Varulvsklo (8 %, ikon i `drawIcon`), rare `varPals` Varulvspälsen (bröst, req 10, 0,2 %), rare `manring` Månskensringen (ring, req 10, krit-skada, 0,3 %), recept `c_glovvulv` → `crGlovVulv` Varulvsklorna (handskar, rare: 10 varulvsklo + 8 vargpäls + 300 guld). Utseende `look:'vulv'`.
- **Fasta föremål:** `brostTrask` Myras stickade tröja, `skorTrask` Hoppstövlarna, `ringTrask` Toppens ring (alla epic från hoppbanan), `byxorKrok` Krokolocos läderbrallor, `balteKrok` Krokolocos läderbälte (`roll:'perm'`, `vals:[12,6,6]`).
- **Trinkets:** en per fiende, egen plats (`TRINK`). **`spridflaska` Spridflaskan** (rare, uppdragsbelöning): Använd → +30 % skada i 15 s (`G.tr.sprit`, multipliceras i `trHit`-kedjan), 60 s nedkylning. **`hoppgroda` Hoppgrodan** (+10 % fart via `BASES.tr_hoppgroda.move`; anfall i luften: +20 % räckvidd och +10 % krit på basattacken via `HIT_AIR`/`airBonus()`. Gäller inte Viskarens viskningar).
- **Sälja:** klicka på ett föremål i väskan → **💰 Sälj**. Det fungerar överallt (också material, drycker och scrolls med `sell`).
- **Återköp:** butiken har fliken **🔁 Återköp**. `ch.buyback` (sparas per gubbe) håller de 12 senaste (`BUYBACK_MAX`) sålda sakerna: `{it, pr}` eller `{base, n, pr}`. `addBuyback`, `buyBack(i)`.

### 3.4 Monster
- `mobDefine({lvl, name, speed, w, h, drop, pool, maxRar, map, …})` ger HP, EXP, guld och beröringsskada (`touch`) efter level.
- **`MOB_ORDER` – nya monster läggs ALLTID SIST**, eftersom snapshots använder indexet:
  `flugsvamp, blabar, mossa, kissekatt, vildhund, varg, bjorn, skata, hok, pinne, stock, drake, sten, bandit, banditboss, stenappa, jattebar, mossjatte, askdrake, solros, solstrale, eldtunga, stockholm, odla, krokodil, krokoloco, bbandit, krokoman, snigel, snigel2, snigel3, varulv` (`varulv` läggs till med `MOB_ORDER.push('varulv')` direkt efter listan), sedan `MOB_ORDER.push(...ZONE_MOBS)` = `lyktgubbe, vittra, mossatroll, bergatroll, ratta, slem, slemmini, smugglare, rattkung, kobold, gruvtroll, kspindel, malmklump, morker, gruvfrun`. **Nästa nya monster: lägg det efter den raden.**
- **Flygande monster** (`fly:true`: skata och hök) gör **30 % mindre beröringsskada** (loop före `MOB_ORDER`, gäller även silver).
- **Specialflaggor i `MOBS`:** `beam`, `sun`, `bark`, `knife`, `harden`, `boss`, `mini`, `goldOnly`, `fly`, och:
  - `harden` (stenkulor `sten`): taggarna (`m.hardT`/`m.hard`) visas tydligt med `drawThornShell(m)`: röd pulserande taggkrans och skylten "⚠️ TAGGAR".
  - `rush` (ödlan): laddar 1 s när den skadats (`m.rushCh` → `chargeT`), rusar sedan +80 % i 5 s (`m.rushT`), 10 s nedkylning (`ODLA_*`).
  - `pois` (krokodilen): 20 % chans att förgifta spelaren vid **beröringsskada** (bara `o.melee`, `KROK_POIS`).
  - `spit` (Krokoman, level 27, karta 31): när den är arg laddar den 0,55 s (`chargeT`, öppen mun som lyser grönt) och spottar gift (`krokSpit` → `G.mprojs` `k:'spit'`, låg båge). Träff = 50 % av beröringsskadan + alltid gift (30/s i 5 s). `KMAN_CD=3.5`, `KMAN_CHG`, `KMAN_RANGE=520`. Droppar `KROK_POOL` och `rwpn` 1 %.
  - `rwpn` (krokodilen): 1 % chans till ett rare giftvapen för slumpad klass.
  - `bottles` (Krokoloco): giftflaska var 5:e s i strid (`krokBottle`) → `G.mprojs` `k:'gbottle'` → `k:'gpool'` i 10 s.
  - `oneOf`: droppar **alltid exakt en** sak ur listan (Krokoloco: brallor 20 %, `scrGlov` 40 %, bälte 20 %, `scrReset` 20 %).
  - `pq` (sniglarna): partyquestets AI (`pqMobAI`) – kryper mot solrosen och gnager. Spawnas av `pqTick`, inte av `MAPS.spawns`. Aldrig silver.
  - **`wolfman` (varulven):** se nedan.
- **Varulven (`varulv`, level 10, kartor 35–37):** `w:64, h:96, speed:66`, HP ×1,7, EXP ×1,6, guld ×1,4, beröringsskada ×1,15 jämfört med `mobDefine`.
  - **Klor:** när en spelare står inom `VL_REACH=84` px framför den klöser den (`vlSwipeVis(m)` styr animationen hos varje klient). Skadan kollas i kontaktloopen för den egna spelaren: `touch × VL_SWIPE_D (0,6)` med `melee:true`.
  - **Rusning:** i strid, med 6–9 s mellan (`m.vlCd`) och när målet är 150–480 px bort på samma höjd: laddar `VL_CHG=0,6` s (`m.rushCh` → `chargeT`) och rusar sedan `VL_RUSH_T=1,3` s med +150 % fart (`VL_RUSH`, delar `slw`-raden med ödlan).
  - Grafik: `varulvN` i GFX (hopkrupen tvåbent varg som en deathclaw, långa armar med stora klor, raggig rygg, borstig svans, trasiga byxor, gula ögon, klösvep), `wrap(…, .54)`. Generisk silverversion.
- **Zonmonstren (2026-12-09)** definieras med `zoneMob(o,k)` (mobDefine + multiplikatorer; **från level 29 växer EXP och guld +10 %/level** så att EXP-takten följer kurvan) och minibossarna med `zoneMini`. Flaggor (AI i `zoneMobAI`, bara värd/solo):

  | Monster | Lvl | Karta | Flagga och effekt |
  |---|---|---|---|
  | `lyktgubbe` Lyktgubbe | 16 | 41 | `fly` (flygare) |
  | `vittra` Vittra | 17 | 41/42 | `vittra`: laddar 0,5 s (bleknar) och teleporterar till andra sidan om målet på samma plattform, 6–8 s |
  | `mossatroll` Mossatroll | 19 | 42/43 | `tthrow`: laddar 0,45 s och kastar en sten i båge (`k:'trock'`, 50 %), 3,5–5 s |
  | `bergatroll` Bergatrollet | 21 | 42 (mini) | `rocks` + `tthrow` |
  | `ratta` Jätteråtta | 18 | 38/40 | `flock`: skadar du en blir råttor inom 340 px arga (i `hitMonster`) |
  | `slem` Slemklump | 20 | 38/39 | `split`: delar sig i 2 `slemmini` (egen EXP, kommer inte tillbaka) i `killMonster` → `splitSlime` |
  | `smugglare` Smugglare | 23 | 39 | `axe` (knivar som banditen, var 3:e s) |
  | `rattkung` Råttkungen | 24 | 39 (mini) | `summon:'ratta'` (3 st var 12–15 s, `spawnMinion`, max 6) + `rush` |
  | `kobold` Kobold | 22 | 45 | `dyn`: tänder 0,5 s, kastar `k:'dyn'` som landar och blir `{k:'rock',v:'dyn'}` (smäller efter `DYN_FUSE` 0,9 s, radie 80, 70 %) |
  | `gruvtroll` Gruvtroll | 26 | 45 | `slam`: inom 140 px laddar 0,8 s → dammring radie 150 (`{k:'rock',v:'slam'}`, 90 %) |
  | `kspindel` Kristallspindel | 31 | 46 | `kshoot`: laddar 0,5 s → 3 `k:'kshard'` i solfjäder (45 %) |
  | `malmklump` Malmklump | 35 | 46 | `harden` (taggar som stenkulan) |
  | `morker` Mörkerväsen | 41 | 47 | `dark`: beröring → `G.darkT` 4 s, ljuset runt dig krymper |
  | `gruvfrun` Gruvfrun | 45 | 47 (mini) | `crys` (kristallregn `{k:'rock',v:'crys'}`) + `summon:'morker'` |

  Projektilvarianten `v` skickas med i `sendMProj`/`mfire`. Grafik: `lyktN`, `vittraN` (drawPerson `LOOKS.vittra` + kosvans, bleknar vid laddning), `trollN` (palett `TROLL_P` per typ, gruvtroll med hjälmlampa, bergatroll med stenar), `rattN` (kungen med krona/mantel), `slemN`, `smugglare` = drawPerson, `koboldN`, `spindelN`, `malmN`, `morkerN`, `gruvfrunN` (drawPerson + kristallkrona).
- **Vargportalen:** när en varg (`varg`, inte silver) dör på en karta som inte är dold finns `WOLF_PORTAL_P=1 %` chans till en portal där den föll (`spawnWolfPortal(x,y)`, `G.tportal`). Den står i `WOLF_PORTAL_T=30` s, ritas med `drawWolfPortal` (mörkröd virvel, gula ögon, nedräkning) och leder till Varulvslyan I. Värden skickar `{t:'wportal',x,y,s}` till gästerna.
- **Sniglarna:** `snigel` Mördarsnigel lvl 20, `snigel2` Rasande mördarsnigel lvl 25 (röd), `snigel3` Svart jättesnigel lvl 29. Samma ritfunktion `snigelN` med palett per typ. De delar material och rare-föremål (högre droprate på högre nivå) – avsteg från checklistan, flaggat för användaren.
- **Återuppståndelse:** var 8:e s (`RESPAWN_EVERY`).
- **Silvermonster** (`RARE_DEFS`, `RARE_CHANCE=0.01`): inga på karta 21 eller på hoppbanan (`curMap().jq`). Monster utan egen silverdesign får en generisk.
- **Gift på spelaren:** `poisonPlayer(dps, dur, txt)`, `poisonTick` (i spelarens uppdatering). Förgiftad: −20 % fart. Syns i bufflistan.
- **Monsterprojektiler:** `G.mprojs` skickas till gäster med `sendMProj` (`mfire`). Varje klient kollar träffar mot sin egen spelare (med `hitH(p)`).
- **Minibossar:** Eldtunga (19), Stockholmaren (18), Stenpappa (8), **Krokoloco (karta 31, 30 % chans varje minut)**. `MAPS[id].mini`.
- `MOB_SPECIAL` (databasens texter) ska få en rad för varje nytt monster med specialförmåga (`varulv` har en).

### 3.5 Kartor och världen

| id | Namn | Terräng | Innehåll |
|---|---|---|---|
| 21 | Nybörjargläntan (start) | glade | Flugsvampar, Tilda (`gl1–gl3`) |
| 1–4 | Jaktmarken I–IV | hunt | Berit, Holger, Ylva, Bo, Siri. Holgers törnsnår. **Jaktmarken III:** vargar, lägret med Ylva (platån `y:780`), portal till Varulvslyan när `vlw1` är inlämnat. **Jaktmarken IV:** grottöppning uppe till höger (x 2940, y 480) → Björngrottan |
| 5 | Lövbyn | town | Kerstin, Saga, Gunnar, Sölve, Bengt (bank), Krögaren Knut. Butik Bob vid jämn level |
| 6 / 19 | Drakslätten I/II | wide | Eldtunga på II |
| 7 / 20 | Bandittornet / Hidden Bandit lair | tower / lair | Dold karta (`hiddenOf:7`) |
| 8, 9 | Stenmarken, Vindklippan | — | Stenpappa |
| 10–13, **26** | Arenaporten och Arenan | arena | **4 bossar** (`ARENA_MAPS=[11,12,13,26]`, `ARENA_N`) |
| 14, 15, 18 | Pinnskogen, Stockskogen, Stockskogen II | — | Stockskogen har portal uppe i mitten → 23 |
| 16, 17, 22 | Solparken, Solrosängen, Solstrålehöjden | park/meadow/sunhill | Solön. Solparkens högra portal (x 2700) leder till 32 |
| **32** | **Solrosbacken** | `pqhill` (town) | PQ-lobby. **Solrosväktaren Tora** (`NPCS.tora`, `pq:true`). Portal vänster → 16 |
| **33** | **Solrosfältet** | `pqfield` (`hidden`, `hiddenOf:32`, `pq:true`) | Själva PQ:t. Inga portaler förrän man vunnit. Plattformar `a`–`e` och rep |
| 23 / 24 | Skogsrälsen / Stocktåget | station / train | Stinsen Sixten, tågresan |
| 25 | Träskstationen | swamp | Konduktören. Portalen österut (x 2370) leder till **27** |
| **27** | **Träskhuset** | `swhouse` | Snett hus i tre våningar (`drawSwHouse`, cachad canvas). **Myra Rödlund** på marken (x 760). Portaler: vänster → 25, höger → 28, mellanvåningen (`h2`) → 29, översta våningen (`h3`) → 30. Rep och små utbyggen (`b2`, `b3`) upp |
| **28** | **Hoppbanan** | `jq` | Se 3.6 |
| **29** | **Ödlekällaren** | `sewer` | Kloak som i MapleStory (`drawSewerWall`), stenkanter. 18 ödlor (level 22) |
| **30** | **Krokodilträsket** | `croc` | 18 krokodiler (level 25). Portal vänster → 27, **höger (x 2950) → 31** |
| **31** | **Krokodilträsket 2** | `croc2` (`CROC2_PLATS`, 3200 bred, lerbankar i 4 nivåer `a`–`d`) | 12 krokodiler + 6 Krokomän (level 27), **Krokoloco** (miniboss). Portal vänster → 30. `ART[31]` = mörkare `ART[30]`, `genCroc2Deco` |
| **34** | **Björngrottan** | `cave` (`hidden`, `hiddenOf:4`, `CAVE_PLATS`, 1900 bred) | 27 spawnpunkter för björnar på 6 plattformar (mycket tätare än Jaktmarken IV). `drawCaveWall` (droppstenar, lysande kristaller, stenblock), `genCaveDeco`, `ART[34]`. Ingång: `{x:2940,y:480,to:34,cave:true,hidden:true}` i Jaktmarken IV, ritas med `drawCaveMouth`. Utgång x 80 → karta 4 (2930, 480) |
| **35** | **Varulvslyan I** | `vlya1` (`hidden`, `hiddenOf:3`, `VL1_PLATS`, `VL1_ROPES`, 2600 bred) | Mest vargar + några varulvar. Månskensnatt (`ART[35]`). **Efterlysningstavlan** (`NPCS.efterlyst`, x 540). Portaler: vänster (x 70) → Jaktmarken III lägret (1650, 780), höger (x 2530) → 36 |
| **36** | **Varulvslyan II** | `vlya2` (`VL2_PLATS`, 4200 bred, låga plattformar) | Fler varulvar än vargar. Dyster och dimmig (`ART[36]`). Portaler: vänster → 35, höger (x 4130) → 37 |
| **37** | **Varulvslyan III** | `vlya3` (`VL3_PLATS`, 3400 bred) | Mest varulvar, några vargar. Blodröd måne (`ART[37]`). Längst till höger: plattformarna `step` och `rock` (`safe:true`) och en stor sten (`drawVlRock`). **Jägaren Ivar** ligger skadad på stenen (x 3190, y 640). Portal vänster → 36 |
| **41** | **Trollskogen I** | `troll1` (isle `troll`, 3000) | Lyktgubbar och vittror. **Skogvaktaren Sigrid** (x 420), **Vittran Vira** uppe till höger (plattform `c`, x 2680). Portaler: vänster → 18 (Stockskogen II, ny portal längst till höger där), höger → 42 |
| **42** | **Trollskogen II** | `troll2` (3400) | Mossatroll + vittror, miniboss **Bergatrollet** (x 2300, 20 %). **Trollet Tufs** (x 400, ritas som mossatroll via `NPCS.tufs.mob`). Dold grottöppning på översta plattformen (x 2160, y 480) → 43 |
| **43** | **Trollkungens sal** | `troll3` (`hidden`, `hiddenOf:42`, `DEN_PLATS(false)`, 1900) | Dold grotta, 27 spawnpunkter mossatroll, gröna kristaller (`genDenDeco`, `drawCaveWall`) |
| **38** | **Kloakerna I** | `kloak1` (isle `under`, 2800) | Jätteråttor och slemklumpar. **Alkemisten Algot** (x 300). Stege (x 70) → Lövbyn, där **brunnslocket** (`hole:true`, x 2450) leder hit. Höger → 39. Dold spricka på översta plattformen (x 1740, y 480) → 40 |
| **39** | **Kloakerna II** | `kloak2` (3200) | Smugglare + slem, miniboss **Råttkungen** (x 1700, 25 %). Dold dörr längst till höger (x 3130) ⇄ **Hidden Bandit lair** (dörr x 1890 där) |
| **40** | **Råttboet** | `kloak3` (`hidden`, `hiddenOf:38`) | Dold, tätt med jätteråttor |
| **44** | **Gruvlaven** | `mine0` (town, 1900) | Navet. **Gruvfogden Gustav** (x 620). Gruvöppning (`mine:true`) ⇄ **Stenmarken** (x 1530 där). Tre hissar (`lift:true`): x 1180 → 45 (öppen), x 1460 → 46 (`lockQ:'gr3'`), x 1740 → 47 (`lockQ:'gr5'`) |
| **45** | **Övre orten** | `mine1` (3000, `dark:.55`, 3 gasfickor) | Kobolder + gruvtroll. Gruvhjälmarna (`GR_HELMS`, uppdraget `gr2`) |
| **46** | **Djupa schaktet** | `mine2` (3200, `dark:.72`, 4 gasfickor) | Kristallspindlar + malmklumpar |
| **47** | **Avgrunden** | `mine3` (3000, `dark:.86`, inga facklor) | Mörkerväsen, miniboss **Gruvfrun** (x 1600, 20 %) |

- **Gruvans mekanik:** `MAPS[id].dark` = mörker (`drawDarkness` efter `drawAtmos`: svart lager på en kvartsstor canvas med hål runt spelare 230 px (110 med `G.darkT`), andra spelare, facklor, kristaller, portaler och gasfickor). `MAPS[id].gas` = gasfickor (`gasPhase`: var 6:e s pyser → sväller 1,6 s med "⚠️ GAS" → smäller, 8 % max-HP inom 80 px, `noDodge`, kullerbyttan skyddar; `updateGas`/`drawGas`, bara egen spelare).
- **Nya portaltyper:** `hole` (brunnslock), `ladder` (stege upp), `crack` (spricka, dold), `mine` (gruvöppning), `lift` (hiss). **`lockQ:'id'` + `lockTxt`**: portalen syns men är stängd (`closed`) tills uppdraget är `claimed` (görs i `curPortals`).
- **Terränghjälpare:** `KLOAK_T`, `MINE_T`, `UNDER_T` (inomhus: inga hängande löv/ormbunkar). Väggar: kloak → `drawSewerWall` (nu med `WORLD.w`), troll3 → `drawCaveWall`, mine → `drawMineWall` (grotta + timmerstöttor `MINE_BEAMS` + räls). Facklor (`drawTorches`) även i gruvan.
- **Portaler:** `curPortals()` = kartans portaler (de med `needQ` bara om uppdraget är `claimed`) + den tillfälliga vargportalen `G.tportal`. Används av `portalNear`, tryckytan på mobil, ritningen, minikartan och uppdragspilen.
  - Portalflaggor: `hidden` (ingen skylt, inte på minikartan), `door`/`frame:'door'` (dörröppning), `cave` (grottöppning), `wolf` (vargportal), `boat`, `closed`, `needQ`.
- **Dolda kartor** (`hidden:true`, `hiddenOf:id`) visas **inte** på världskartan (`wmShown`). Om man står på en dold karta markeras föräldern som "du är här". En dold karta med `pq` visas som "🌻 PQ" vid föräldern.
- **Världskartan** (omgjord 2026-12-06):
  - Flikarna `ISLES` = Lövön, Solön, Träskregionen (`isle:'trask'`), **Trollskogen** (`troll`) och **Underjorden** (`under`, mörk bergsbakgrund i stället för hav, inga moln/båt). `ISLES[x].sub` = en rad om ingången under rubriken. Positionerna samlas i **`WM_POS`** (andel av bredd/höjd), som skriver över `MAPS[id].wm`.
  - Cirkeln visar banans lägsta monsterlevel. Färgen kommer från `wmDiff(lo)` och är relativ till din gubbe: grön lätt, gul lagom, orange svår, röd farlig, grå för lätt. Under cirkeln står bara namnet. Byar 🏠, stationer 🚂 och hoppbanan 🏁 visas med ikon.
  - Teckenstorleken skalas med containerenheter (`cqw`) i `.wm`.
  - **Mobil:** fönstret täcker hela skärmen. Flikarna och förklaringen av färgerna står i en kolumn till vänster, och infopanelen öppnas med **📋 Info** och stängs med **✕ Stäng** (`G.ui.wmInfo`).
  - `paintWorld`: rubrikrutan anpassar bredden till texten, tågskylten hålls inom kartan, och träskregionerna har egen grafik (gyttjepölar, vass och krokodilögon för `croc`/`croc2`, trappa och flagga för `jq`, kloakmynning för `sewer`, snett hus för `swhouse`).
  - Ny terräng behöver färger i `cols`-kedjan i `paintWorld`.
- **Träskets grafik:** `SWAMPY(t)` = swamp, swhouse, jq, croc, croc2. `drawSwampBack`/`drawSwampFront` följer `GY` (marknivån).
- **Träskhuset (`paintSwHouse`, `SWH={x:860,y:150,w:960,h:756}`):** snett trädhus inspirerat av en bild: träd som växer genom huset, tegelsockel, balkong med räcke och rep i bågar, runt burspråk, lykta, svängt tak med takkupor, torn med runt fönster, skorsten, brygga med tunnor och korgstol. Ritas en gång till en cachad canvas.
- **Ny karta kräver:**
  1. Plattformar `*_PLATS` och rep (före `TERRAINS`).
  2. En post i `TERRAINS[namn]`.
  3. `MAPS[id]` med `start`, `sign` (valfri, se upp så att skylten inte döljs av en plattform), `wm` (eller en post i `WM_POS`), `isle`, `spawns` och `portals` åt båda håll. Dolda kartor: `hidden:true, hiddenOf:id`.
  4. `ART[id]` – placera den **efter** den ART den sprider.
  5. En dekorgenerator i `genDeco`-tabellen (sätt `TORCHES=[]`). Utan post används `genHuntDeco`. Väggbakgrund: lägg till i `if(TERRAIN==='lair') … else if(TERRAIN==='cave')`-kedjan, och i listan som hoppar över förgrundsskogen (`BG.fg[0]`) och `addFerns`.
  6. Kontroll av världskartan på alla flikar.
  7. `npcWhere(id)` om kartan har NPC:er på ett ovanligt ställe.

### 3.6 Hoppbanan (jumpquest, karta 28, `jq:true`)
- **Plattformar:** `JQ_P` = 30 numrerade `[x1, x2, y]` (index 0 = plattform 1), marken på `JQ_GY=2300`, toppen `JQ_TOP` med flagga ("TOPPEN"). Svårare ju högre upp: högre steg, längre hopp och smalare plattformar. Användaren justerar gärna enskilda hopp ("mellan 11 och 12 …"): ändra då bara de raderna i `JQ_P`.
- **Bara en portal**, längst ned till vänster (tillbaka till Träskhuset). Ingen portal på toppen.
- **Regler på banan:**
  - Grundfart och grundhopp (inga bonusar från föremål, talanger, Vindbrygd eller Hökfjäder).
  - Förflyttningsförmågor spärras (`JQ_BLOCK` = Shadowstep, Rundhusspark, Bodyslam), och dubbelhoppet fungerar inte. Kullerbyttan fungerar.
- **Taggbuskar:** 10 st (`JQ_BUSH_ON` = plattform 4, 6, 8, 10, 13, 15, 18, 21, 24, 27 → `JQ_HAZ` med `jq:1–10`). **Alla taggbuskar i spelet** går inte att undvika med Agi (`noDodge`), men man rullar igenom dem. När `trj1` är aktivt: guldsken = inte riven än, grönt = riven (`jqAura`, `jqBush`, `q.bush`).
- **Höken:** en vanlig Hök (`['hok','top',[1360]]`) sitter vid flaggan och flyger mot den som når plattform 15 (`flyerAI`). Den återuppstår som vanligt och kan inte bli silver.
- **Giftdroppar:** `JQ_DRIP` under plattform 15 (vänsterkanten) och 20 (högerkanten), alltså kanten man hoppar upp mot.
  - Var 3:e s (`DRIP_CD=3`). Droppen växer synligt i 1,4 s (`DRIP_GROW`), släpper och stannar på första plattformen under.
  - Träff: 10 skada direkt + 10 skada per sekund i 2 tick (`p.jqDrip`). Varje tick knuffar till spelaren. Skadan är `raw` och går inte att undvika, men kullerbyttan skyddar. Duckning gör träffytan mindre.
- **Toppen:** att stå på `top` ger `jqTick` → `questEvent('jq_top')` och en toast.

### 3.7 Partyquest: Solrosens skydd (inspirerat av Henesys PQ)
- **Flöde:** prata med Tora (Solrosbacken) → välj nivå → `enterPq(dv)`. Med främlingar i kanalen körs `netLeave` först. I party: ledaren startar, `Net.auto=false` + `G.pqParty`, och gästerna följer med via `map` (som arenan). Gäster kan inte använda portaler.
- **Spelet:** försvara den strålande solrosen **Stråla** (`PQ_SUN` x 1200 på karta 33). Sniglar kommer från båda kanterna (`pqSpawnSlug`). Vattenhinkar dyker upp på plattformarna (`pqSpawnBucket`, livstid 30 s). Gå på en hink = bär den (en åt gången, syns ovanför huvudet). Gå till Stråla = vattna (+1). Hon växer för varje hink.
- **Nivåer (`PQ_DIFF`):**

  | Nivå | Kräver | Monster | Hinkar (ensam +per extra) | Tid | Gnag | Belöning |
  |---|---|---|---|---|---|---|
  | 1 Grodd | lvl 18 | `snigel` | 8 (+4) | 240 s | 3 % | 3 scrolls (pool 1), 8 % EXP, 400 guld |
  | 2 Planta | lvl 23 | `snigel2` | 10 (+4) | 240 s | 4 % | 4 scrolls (pool 2), 12 % EXP, 900 guld |
  | 3 Fullvuxen | lvl 27 | `snigel3` | 12 (+5) | 270 s | 5 % | 5 scrolls (pool 3) + 1 epic, 16 % EXP, 1600 guld |
- **Belöning:** varje spelare får sin egen (`pqReward(run, dv)`, en gång per runda via `G.pqPaid`). Scrollvikter i `PQ_SCROLLS[1|2|3|'epic']`. EXP = `expReq(level) × D.exp`.
- **Vinst:** sniglarna dör, portal ut öppnas (`pqPortal`). **Förlust** (Stråla 0 % eller tiden slut): alla skickas till Tora (`pqFail`).
- **Nät:** värden äger läget (`G.pq`) och skickar `{t:'pq', …, dv}` (`pqSync`, var 0,4 s och vid ändring). Gäster skickar `pqb` (ta hink) och `pqw` (vattna). `pqOnEnter(to)` anropas från både `changeMap` och `guestEnterMap`.
- **HUD:** `#pqHud` (på mobil längst ned i mitten). Tora-dialogen visar tre rader (`.pqrow`) med var sin Starta-knapp (`data-pqgo="1|2|3"`).

### 3.8 Stocktåget
- Biljett 400 guld (`TICKET_PRICE`) hos Sixten (23) eller Konduktören (25). Resan tar 20 s (`RIDE_T`) på karta 24.
- Bakgrunden tonas från skog till träsk (`rideMix`, `rideBg`). Laddar man om mitt i resan kommer man fram direkt.

### 3.9 Handlare och hantverk (`MERCH`, `RECIPES`)
- **Malm från minibossar** (`oreMob`: `d.mini` eller Stenpappa): 30 % (`ORE_P`) chans till en av `malmGuld`/`malmSilver`/`malmTitan` (lika chans). Epic-material.
- **Epic-recept (malm + mycket material + guld):** Guldvävda manteln (24), Titanhjälmen (26), Silverfjällsbrynjan (27) och klassvapen tier 5 `cr*5` (28, t.ex. Titanklyvaren).
- **Starka Rare-föremål (0,2 %)** för vanliga monster: tassvantar, vargkängor, björnpläd, fjäderhatt, Solkransen m.fl., Barkbältet (pinne/stock), Stenvantarna, Banditens ögonbindel, Ödlesprinters, Strålmanteln, Krokodilskinnsvästen, Krokomans giftring och **Varulvspälsen** (läggs till i blocket före `MOB_ORDER`).
- **Material från nyare monster** (för Crafting): `krokfjall` Krokodilfjäll (krokodil 9 %, krokoman 4 %), `krokland` Krokodiltand (krokodil 3 %, krokoman 4 %), `giftkortel` Giftkörtel (krokoman 9 %), `solstoft` Solstoft (solstråle 9 %), **`varulvsklo` Varulvsklo (varulv 8 %; varulven droppar även `vargpals` 12 %)**. Ikoner i `drawIcon`.
- **Zonernas material (2026-12-09):** `irrsken` (lyktgubbe), `vittrehar` (vittra), `trollmossa` (mossatroll), `rattsvans` (råtta), `kloakslem` (slem), `smuggelgods` (smugglare), `krut` (kobold), `trolltand` (gruvtroll), `kristall` (kristallspindel), `jarnmalm` (malmklump), `morkeressens` (mörkerväsen). Ikoner i `drawIcon`. Recept `c_troll1/2`, `c_klo1/2`, `c_gr1/2`, `c_gr3` (epic), klassvapen tier 6 (`cr*6`, lvl 35) och tier 7 (`cr*7`, epic, lvl 42). Utrustningsset via `zoneSet`: `TROLL_POOL` (18), `KLOAK_POOL` (19), `GRUVA1_POOL` (27), `GRUVA2_POOL` (33), `GRUVA3_POOL` (40); looks `troll`, `kloak`, `gruva`, `kristall`, `morker`. Rare 0,2 %: `irrlykta`, `vittreslojan`, `trollpals`, `rattring`, `slemhjalm`, `smuggelkappa`, `koboldbalte`, `gruvhjalm`, `kristallring`, `malmvantar`, `morkermantel`; minibossar: `trollkrona`, `rattkrona`, `gruvfrunring` (epic).
- **Recept (rare, mycket material, ofta guld):** Draktårshänget (5 draktårar, lvl 22), Solstoftshandskar och Strålbältet (23), Krokodilfjällsrustning och Träskvandrarna (26), Krokomanhuvan (27), klassvapen tier 4 (`cr*4`, 27), **Varulvsklorna (`c_glovvulv`, lvl 10)**. Utseenden i `LW_PAL`/`lookMark`: `tear`, `sunD`, `croc`, `kman`, **`vulv`**.
- **Butik Bob:** Lövbyn vid jämn level. 2 `scrAtk5` för 500 st, köper material, säljer uncommon/rare-utrustning.
- **Solveig Solstråle:** Solparken vid udda level. Själar och 2 `scrJew` för 1000.

### 3.10 Uppdrag
- **Format:** `QUESTS[id] = {npc, name, lvl?, prev?, text, goals, exp, gold?, cons?, give?, classWpn?, choose?, pick?, how?, info?, tutRec?, startCons?, startGold?}`. `how` ska vara en lista, men `renderQuest` tål även en sträng (`[].concat(Q.how)`).
- **`pick`** (valbar belöning som i WoW): `[{base, rar}|{base:'scrollId', n}]`. Kort med ikon och stats (`pickCard`, `pickTxt`). `claimQuest(id, index)`.
- **Uppdragslägen:** `offer` → `active` → `complete` (målen klara) → `claimed` (inlämnat). `questState(id)`.
- **Nytt uppdrag:** `QUESTS` (före EXP-omräkningen) + `QUEST_ORDER` + `QUEST_SHORT` + `QUEST_CHAINS`/`NPCS` (`QUEST_ORDER`/`QUEST_CHAINS` definieras *efter* EXP-omräkningen – lägg `push` där, som för Myra och Varulvslyan) + `LOOKS` för ny NPC + måltyp (`questEvent`, `goalName`, `goalShort`). **Kontrollera databasen.**
- **Måltyper:** monstertyp, `silver_<typ>`, `abil_<typ>`, `craft_<slot>`, `scroll`, `scroll_wpn`, `have_`/`item_`, `buy_`, `soul_wpn`, `roll_thorn`, `jump_bark`, `roll_stock`, `sol_eclipse`, `sol_nohit`, **`jq_bush`** (unika taggbuskar), **`jq_top`** (nå toppen), `whisky`, **`escort_ivar`**.
- **NPC:er:** `NPCS[id]={name, map, x, y, …}`. Nya möjligheter:
  - `show:()=>bool` döljer NPC:n (filtreras med `npcVis(id)` i `npcsOn`, `npcNear`, `drawNpcs`).
  - `map`/`x`/`y` kan vara getters, så att NPC:n flyttar beroende på uppdragsläget (Ivar).
  - `board:true` ritar en efterlysningstavla (`drawWantedBoard`) i stället för en figur.
  - `npcWhere(id)` ger texten om var NPC:n står (specialfall för 35 och 37).
- **`bar6` "Själar i det nya vapnet"** (Berit, efter `bar5`): ge det nya vapnet (`ch.qWpn`, från `bar4`) själ 3 gånger. Ger 6 små själar + 90 guld vid start (`startCons`/`startGold`) och ligger i `SOUL_TQ` (lyckas garanterat, guidas med `soulTutBar`).
- **Pil till nästa bana** (`PATH_ARROW`, `pathArrow()` i `drawPortalArrow`): på Gläntan (21) → JM I, JM I → JM II, JM II → JM III, när alla uppdrag hos NPC:erna på banan är `claimed` och man inte har tagit något uppdrag på nästa bana än.
- **Stenpappa-uppdraget (`sten2`):** 80 stenkulor + **2** Stenpappor (förut 3).
- **Leveransuppdrag `wh1` "En flaska för själen"** (lvl 8, efter `bar5`) **tas hos Krögaren Knut i Lövbyn** (`npc:'knut'`, `NPCS.knut` x 1620) och **lämnas in hos Berit** (`turnIn:'berit'`):
  - **`turnIn`** (nytt fält): `qNpc(id)` ger inlämnings-NPC:n när uppdraget är `complete`, annars `npc`. Används i `npcQuest`, `npcHere`, toasts och uppdragsfönstret.
  - `knutTalk()` returnerar `false` när uppdraget kan erbjudas (då öppnas vanliga dialogen). `acceptQuest('wh1')` → `knutGive()` ger flaskan direkt (`q.bottle`, mål `whisky` → klart). Går flaskan sönder ger Knut en ny.
  - `carryBottle()` gäller bara när uppdraget är `active`/`complete` (förut bars flaskan kvar efter inlämning).
  - Varje träff som gör skada (`whiskyHit` i `hurtPlayer`, inte gift-tick) räknas. Vid **3** (`WHISKY_HITS`) går flaskan sönder, uppdraget går tillbaka till aktivt utan flaska och du hämtar en ny hos Knut.
  - **Medan du bär flaskan** (`carryBottle()`) håller gubben den i famnen i stället för vapnet (`drawCarryBottle`, `o.bottle`, nät `bo`). Han kan inte anfalla eller använda förmågor och trinkets, men kan rulla och använda drycker (spärren sitter i början av `useAbility`).
  - Belöning: **dubbel EXP** (`QUESTS.wh1.exp*=2`), 300 guld och Spridflaskan. Mönstret kan återanvändas för fler leveransuppdrag.
- **Myra Rödlund (Träskhuset)**, två kedjor:
  - `trj1` Taggiga buskar (lvl 22): riv dig på **7** unika buskar → välj Hoppgrodan, Myras stickade tröja eller 2 × `scrAtk4`.
  - `trj2` Toppen av hoppbanan: nå flaggan → välj Hoppstövlarna eller Toppens ring.
  - `tro1` Ödlor i källaren (lvl 22): 80 ödlor + 1 silverödla → guld, 10 `hpPot3`, `scrInt5`.
  - `tro2` Krokodiltårar: 80 krokodiler + Krokoloco (som finns i Krokodilträsket 2) → guld, 10 `hpPot3`, `scrAtk4`.
- **Varulvslyan:**
  - **`vlw1` "Efterlyst: varulvar"** (`NPCS.efterlyst`, tavlan i Varulvslyan I, lvl 9): döda 20 varulvar → EXP, 700 guld, 10 `hpPot2` och **en fast portal vid lägret i Jaktmarken III** (`MAPS[3].portals` med `needQ:'vlw1'`, x 1450, y 780 → 35).
  - **`vlesc` "Hem till lägret"** (`NPCS.ivar` Jägaren Ivar, lvl 9, **eskortuppdrag**): följ Ivar från stenen i Varulvslyan III till lägret i Jaktmarken III → EXP (×3), 900 guld och valfritt Månskensringen eller Varulvspälsen. När uppdraget är `complete`/`claimed` står Ivar vid lägret (karta 3, x 1770, y 780, `ivarAtCamp()`), annars på stenen.
- **Eskortsystemet** (`G.escort`, sparas inte):
  - Konstanter `ESC={hp:630, speed:120, gap:60, fight:110, lure:220, chase:300, leash:450, cd:.8/.7, portal:110, far:520, …}` (farten sänkt 40 % 2026-12-06; HP −30 % och anfall 30 % långsammare 2026-12-08).
  - **Medan `vlesc` är aktivt på karta 35–37** (`escQuestOn()`): inga silvermonster, och `escExtraSpawns()` lägger till 50 % fler spawnpunkter på marken (`g1`), mitt emellan de befintliga (anropas i `initSpawns` och `startEscort`, bara värd/solo).
  - **Ivar går mot fiender:** en fiende på marken inom `chase` 300 px (hippiens pilar når 360) får Ivar att gå fram och slåss, så länge fienden är inom `leash` 450 px från spelaren. Annars följer han spelaren.
  - **Fiender riktar sig mot Ivar:** monster kan ha `m.aggro='esc'` (`aggroTarget` returnerar då `G.escort` när han står på marken). Var 0,5 s: fiender inom 220 px utan mål tar honom med 35 % chans, fiender som jagar en spelare byter med 8 %. Hans egna stötar ger 50 % chans (och behåller 'esc'). Bara hos värden/solo.
  - Startar när uppdraget accepteras (`acceptQuest` → `startEscort()`), eller när man pratar med Ivar på karta 37 medan uppdraget är aktivt och ingen eskort pågår (efter ett misslyckat försök eller en omladdning).
  - **`updateEscort(dt)`** (i `frame` efter `updateMonsters`): Ivar har lägen `e.mode` = `air` (hopp/fall med tyngdkraft, landar på plattformar), `plat` (går till kanten åt samma håll och hoppar ned), `roll` (kullerbytta 0,5 s när han landar på marken) och `ground`. Vid start hoppar han ned från stenen åt vänster (via `step`), rullar och **går sedan bara på marken** (`escGroundY`) mot spelarens x tills han är 60 px ifrån – han kan inte ta sig upp på plattformar. Efter ett kartbyte faller han ned från portalens höjd. Har han en fiende inom 110 px på samma höjd stannar han och slåss: var 0,8 s en spjutstöt (`e.swingT`, `ESC.swing`, ritas med `GFX.LOOKS.ivarF` = Ivar utan spjut på ryggen + spjut i handen som sticks fram); träffen `hitMonster(foe, rollAtk()*0,5, {proc:true, esc:true})` landar mitt i stöten (`e.hitPend`). Han tar fiendens beröringsskada en gång per sekund och helas 2 %/s utan strid. Är spelaren mer än 520 px bort ropar han "Vänta på mig!".
  - **Portaler:** man kan bara gå igenom en portal när Ivar står på marken inom 110 px i x-led. Då sätts `G.escortPass=true`, och `escortMapHook(to,x,y)` (först i `changeMap`) placerar honom på nya kartan, 40 px innanför, innan spelaren. Annat kartbyte (död, teleport, partyflytt) → `escortFail(...)` och Ivar går tillbaka till stenen.
  - **Framme:** kartbyte med eskort till karta 3 → `questEvent('escort_ivar')`, eskorten tas bort och Ivar står i lägret.
  - Ritning: `drawEscort()` (efter `drawNpcs()`, med HP-stapel och svärdsvep). `drawIvarHurt` visar 🩹 och "Hjälp… varulvarna…" på stenen. `GFX.LOOKS.ivar`.
  - **Bara lokalt:** andra spelare ser inte Ivar i multiplayer.
- **Trollskogen (sidval):** `trs1` (Sigrid, lvl 16: 40 lyktgubbar + 30 vittror). Sedan **antingen** Vittran Vira (`trv1` 60 mossatroll → `trv2` Bergatrollet + 20 mossatroll, valfri belöning) **eller** Trollet Tufs (`trt1` 60 vittror + 30 lyktgubbar → `trt2` hitta Trollkungens sal, mål `enter_trollsal`, valfri belöning). Nytt fält **`excl:'id'`**: uppdraget blir `locked` om det andra finns i `ch.quests` (`questState`), och `renderQuest` säger att man valt sida.
- **Kloakerna:** Algot `klo1` (lvl 18, 60 råttor) → `klo2` (lämna 15 kloakslem) → `klo3` (50 smugglare + 30 slem) → `klo4` (Råttkungen, valfri belöning).
- **Gruvan:** Gustav `gr1` (lvl 21, 60 kobolder) → `gr2` (hitta 5 hjälmar, mål `find_hjalm`, `q.found`) → `gr3` (70 gruvtroll, **öppnar hissen till 46**) → `gr4` (lvl 30, 80 kristallspindlar) → `gr5` (80 malmklumpar, **öppnar hissen till 47**) → `gr6` (lvl 39, 100 mörkerväsen) → `gr7` (Gruvfrun, valfri: Gruvfruns ring (epic), Mörkermanteln eller 3 `scrAtk4`).
- NPC med **`mob:'typ'`** ritas som det monstret (Tufs, Vira) i `drawNpc`.
- Äldre kedjor: Tilda, Berit, Siri, Holger, Ylva (med `vildcr`), Bo, Kerstin, Ruben, Stina, Sunniva, Gösta, Astrid (`solf1`, `solf2`).
- **Överge uppdrag** (`abandonQuest`). Uppdragsrutan på skärmen kan fällas ihop (`jaktmarken_qcol`, hopfälld på mobil).

### 3.11 Arenan
- 4 bossar: Jätteblåbäret, Mossjätten, Askdraken, **Banditernas bandit** (`bbandit`, karta 26, level 23).
- Banditens HP, EXP, guld, fart och skada = Askdrakens värden × (Askdraken / Mossjätten).
- AI: knivar i solfjäder (5 s), rökbomber (`k:'rock'`, 11 s), visslar in 2 banditer (15 s), rasar under 30 % HP.
- Loot (`arenaLoot`, `ARENA_DROPS`): en av epic-vapen lvl 24 med egenhet (30 %), `scrJew` (20 %) eller uncommon lvl 24 (50 %), **plus alltid 5 stora själar**.
- Fungerar i party (`G.arenaParty`, HP × antal spelare).

### 3.12 Party och multiplayer
- WebRTC P2P med Supabase Realtime för lobby och signalering. TURN via Metered. `NET_VER=3`, `PARTY_MAX=4`.
- **Automatiska kartkanaler**: alla på samma karta hamnar i en kanal med upp till 4 spelare. Värden är auktoritativ för monster, drops, EXP och guld. Gästerna kollar själva träffar mot sin egen spelare (beröring, varulvens klor, `G.mprojs`).
- **Spelarläge över nätet** (`myState`/`applyState`): position, `po` (pose, även `duck`), `bo` (bär whiskyflaskan), `av`, `rl`, `pl` (plantor) m.m. Skott via `netShot` (med `ng` för knivar utan gravitation).
- **Party:** bjud in genom att klicka på en spelare (`partyInvite`). Egen Supabase-kanal `jaktmarken-party-<pid>`. EXP och guld delas mellan partymedlemmar på samma karta (+5 %).
- Bocken "Se alla spelare på samma karta" (`autoWorldOn`). Handel med spelare i samma kanal. Loot låst i 5 s för den som fällde monstret.

### 3.13 Konton och sparning
- **Konto:** `{v, id, name, savedAt, talents(konto), chars[], bank, protName?, pinH?, keys?}`.
- **Gubbe:** `{id, name, cls, app, level, exp, xpv, gold, talents, inv, eq, hotbar, quests, kills, map, merch, rideTo, cbuff, qGiven, buyback?, …}`. Uppdrag kan ha extra fält (t.ex. `quests.trj1.bush`, `quests.wh1.bottle/hits`).
- `fixAccount()` och `startGame` migrerar gamla sparfiler.
- Inloggning: namn + pinkod, Google eller gäst. Namnkonton kan skyddas med Google (`protectGoogle`, `lockName`, `reconcileName`).
- Spelet sparar lokalt direkt och i molnet efter en kort fördröjning (`markDirty`, `saveNow`).
- **Speltid** `ch.playT` (sekunder, sparas per gubbe): `playTick(raw)` i `frame` räknar bara när senaste knapptryck/touch/musrörelse (`lastAct`) är högst `AFK_T=60` s gammal. Visas under klassnamnet i väskan (`#playTime`, `fmtPlay`).
- Körtid som **inte** sparas: `G.escort`, `G.tportal`, plantor, PQ-läge.

### 3.14 Grafiksäkerhet
- **`spriteFx`** ritar med `SPR_PAD=20` px marginal runt rutan och inom `save/restore`. Förut klipptes figurer som stack utanför (gav ett "streck" längs rutans kant).
- **HP-staplar** placeras ovanför figurens faktiska höjd: monster via `mobTop(m)`, spelaren via `charTop(cls, eq, app)`. Båda bygger på `measureDraw(fn)` och cachas.
- **Ikoner:** `iconCanvas` ritar på en större canvas och krymper motivet om det sticker utanför 64×64.
- **Porträtt** (`drawPortrait`) skalas efter figurens faktiska bredd och höjd (stora vapen får plats), cachat i `PORT_B`.
- **Spelarnas ögon** (`eyeN`) i samma stil som NPC:ernas: stort vitöga, iris mörk upptill/ljus nedtill, glansprickar, tunn kontur.

### 3.15 UI och kontroller
- Se 1.3 för tangenter och mobilknappar.
- **NPC-grafik** i `GFX.LOOKS` (`drawPerson`). Banditer ritas med spelarmodellen (`banditN`, `BANDIT_LOOK`, `BOSS_LOOK`, `BB_LOOK`). Håll NPC:er isär, minst ~120 px. `drawNpc(c0,id,n,face)` ritar efterlysningstavlan när `n.board` är satt.
- Fönster som täcker hela skärmen på mobil (`@media (max-height:520px)`): väskan, världskartan och talangerna.

### 3.17 Språk: svenska (standard) och engelska
- **Val:** språkväljaren `langPicker()` (🌐 + flaggor ritade i SVG: `FLAG_SE`, `FLAG_GB`) finns i inloggningsrutan (`showLogin`) och överst i **Meny → Inställningar** (`renderSettings`). Valet sparas i `localStorage.jaktmarken_lang` (`'sv'`/`'en'`, saknas = svenska) och gäller hela webbläsaren. Byte → `setLang(l)` sparar spelet och laddar om sidan.
- **Så fungerar det:** spelet är fortfarande skrivet på svenska i koden. Är engelska valt laddar `<script id="langLoader">` i `<head>` filen **`lang_en.js`** (`window.JM_EN = {svensk text: engelsk text}`, ~3 000 rader, ~215 kB – laddas bara på engelska). `I18N` (först i `<script>`) byter sedan ut texten **där den visas**: `innerHTML`/`insertAdjacentHTML` (bara texten mellan taggar + attributen `title`, `placeholder`, `aria-label`, `alt`, `data-mtip`), `textContent`, `innerText`, `title`, `placeholder`, `setAttribute`, canvasens `fillText`/`strokeText`/`measureText`, `alert`/`confirm`/`prompt`, och texten som redan står i sidans HTML vid start. **Logik, id:n, sparfiler och nätmeddelanden påverkas inte** – bara det som visas. På svenska är motorn helt avstängd (`I18N.on=false`).
- **Matchning (`I18N.t`):** först hela strängen exakt, annars delas texten i ord/tecken och den kombination av kända fraser som täcker flest bokstäver väljs (dynamisk programmering, längre fraser föredras). Frasen måste börja och sluta på ordgräns. Varianter läggs till automatiskt: `&amp;`/`&`, `"`/`&quot;`, liten begynnelsebokstav, allt i gemener (för `name.toLowerCase()`), `Silver`+namn i gemener (silvermonster), och beskrivningar utan `Använd: `. Genitiv-s: `"Annas party"` → `"Anna's party"` (nyckeln `"s party!"`). Efterputs `polish`: `"Kill 12 Wolf"` → `"Kill 12 Wolves"`, `"Kill 1 The Moss Giant"` → `"Kill the Moss Giant"`.
- **Nycklarna** i `lang_en.js` är exakt den svenska texten **utan inledande/avslutande mellanslag**, uppdelad där koden delar den: vid HTML-taggar och vid `${…}`/`+`. Exempel: `` `Döda ${n} ${namn} med förmågor (inte basattack)` `` behöver `"Döda"` och `"med förmågor (inte basattack)"` (namnet har en egen nyckel). Hela meningar översätts bäst – skriv gärna ny text så att de fasta delarna är hela meningar.
- **⚠️ Ny svensk text i spelet = lägg till engelsk text i `lang_en.js` i samma ändring** (ny rad `"svensk": "engelsk",` i objektet, ordningen spelar ingen roll). Det gäller namn på föremål, monster, kartor, NPC:er, uppdrag, talanger, toasts, fönstertexter – allt som syns. Saknas en rad visas den svenska texten (inget går sönder).
- **Hitta det som saknas:** öppna spelet med `?i18ndebug=1` och engelska valt, spela/öppna fönstren, kör `jmMissing()` i konsolen (texter där svenska ord blev kvar efter översättningen) eller `jmSeen()` (allt som visats). I test: `localStorage.setItem('jaktmarken_lang','en')` via `addInitScript` före `goto`.
- **Ordlista för namn (håll den konsekvent):** Jaktmarken I–IV = Hunting Grounds I–IV (spelets namn "Jaktmarken" behålls), Lövön/Lövbyn = Leaf Isle/Leafton, Solön = Sun Isle, Träskregionen = The Swamp Region, Underjorden = The Underground, Nybörjargläntan = Beginner's Glade, Drakslätten = Dragon Plains, Bandittornet = Bandit Tower, Stenmarken = Stonelands, Vindklippan = Windy Cliff, Pinnskogen = Stick Woods, Stockskogen = Log Forest, Solparken/Solrosängen/Solstrålehöjden/Solrosbacken/Solrosfältet = Sun Park/Sunflower Meadow/Sunbeam Heights/Sunflower Hill/Sunflower Field, Skogsrälsen = Forest Railway, Stocktåget = The Log Train, Träskhuset = The Swamp House, Hoppbanan = The Jump Course, Ödlekällaren = The Lizard Cellar, Krokodilträsket = Crocodile Swamp, Björngrottan = The Bear Cave, Varulvslyan = Werewolf Den, Trollskogen = Troll Forest, Kloakerna = The Sewers, Råttboet = The Rat Nest, Gruvlaven = Mine Head, Övre orten = Upper Drift, Djupa schaktet = The Deep Shaft, Avgrunden = The Abyss. Klasser: Skogshuggare = Lumberjack, Hippie, Viskare = Whisperer, Psykopat = Psycho, Gatuslagskämpe = Street Brawler, Kolonilottare = Gardener. NPC-titlar översätts, namnen behålls: Jägaren Berit = Hunter Berit, Krögaren Knut = Innkeeper Knut, Spårerskan Ylva = Tracker Ylva, Butik Bob = Shopkeeper Bob, Gruvfogden Gustav = Mine Foreman Gustav osv. Termer: nedkylning = cooldown, basattack = basic attack, snabbfält = hotbar, själ = soul, gubbe = character, Potionär = Potioneer, Kullerbytta = Roll, laddning = charge, silvermonster = silver monster.
- **Tal:** `LOC` (`'en-US'`/`'sv-SE'`) används i `toLocaleString` (`fmtSv`, `pct`, sparklockan). Fasta texter med decimalkomma (”0,5 s”) är översatta till decimalpunkt i ordlistan.

### 3.16 Checklistor för nytt innehåll
- **Gäller allt nytt innehåll:** lägg till den engelska texten i `lang_en.js` (se 3.17).
- **Ny klass:** `CLASSES`, `SPELLS`, `TREES`, `ABIL_USE`, vapentyp (se 3.3, `WT_ALL` m.fl.), läge i `calcStats`, `ACCT_BONUS`, `LOOK`/`DEF_APP`/`HAT_NAME`/`CLS_RIM`/`TORSO`, `TAG` och `apps` i skaparskärmen, ikon i `drawIcon`, vapen i handen (`drawWeapon`), ljud i `SFX.skill`. Testa skapande, porträtt, mobilknappar, uppdrag med `classWpn` och nät.
- **Ny förmåga eller talang:** `SPELLS` eller `TREES` (`active:true` för förmåga) → `ABIL` → `ABIL_USE` → effekt och nätverks-fx → beskrivning `d` → tooltip → mobilknapparna. Laddningar: `abilMaxChg`. T4-liknande passiva effekter: lägg dem i `t4*`-hookarna om det går.
- **Ny talang med krav:** `need:['id',n]`. Tänk på gamla poäng och att `tv(id)` ger värdet för nuvarande nivå.
- **Nytt monster (logik):**
  1. `mobDefine` och lägg det **sist i `MOB_ORDER`** (definiera det efter materialomräkningen, före `MOB_ORDER`).
  1b. **Varje nytt vanligt monster ska ha:** ett eget **crafting-material** (`mat`/`matP`, ev. `extra`) som används i minst ett recept, och ett **starkt Rare-föremål med 0,2 %** (`loot:[[id,.002,'rare']]`, fasta stats + en extra egenskap, `req` = monstrets level, eget `look`). Nya minibossar får automatiskt malm (`d.mini`).
  2. Ritning i `GFX`, se **Monstergrafik** nedan, och en rad i `MOB`-tabellen (`typ: wrap((c,t,o)=>fnN(c,t,o), skala)`).
  3. Spawns (`MAPS[id].spawns`) och `map:` i `mobDefine` (databasens "var").
  4. AI hos värden i `updateMonsters` (flagga i `MOBS`, t.ex. `m.d.spit`, `m.d.wolfman`). Laddning via `m.chargeT` (synkas till gäster och ger `o.charge` i ritningen). Projektiler i `G.mprojs` + `sendMProj(f)`. Ny projektiltyp `k:'x'` behöver: rörelse/partiklar i `updateMProjs` (else-if-kedjan före `shard`), ritning i `drawMProj` (före generiska fallet) och ev. effekt vid träff. Närstridsattacker som ska fungera för gäster: kolla dem i spelarens kontaktloop (som varulvens klor).
  5. Text i `MOB_SPECIAL`.
  6. Drops (`pool`, `extra`, `loot`, `oneOf`, `rwpn`).
  7. Kontrollera databasen (Monster-fliken) och världskartans ruta.
- **Monstergrafik – så håller du samma kvalitet som varg, björn, katt, ödla, krokodil och varulv:**
  1. **Teknik:** rita hela kroppen som **EN siluett** med `renderCre(c, nyckel, box, former, fill, shade, line, lw)`. Formerna är `Path2D` från `sm(punkter)` (mjuk kurva), `tube(lista, punkter, bredder)` (svans/hals), `chain(lista, x, y, [[längd,vinkel]...], bredder)` (ben/armar, vinkel 0 = rakt nedåt, + = framåt) och `paw(...)`. Alla former fylls i samma färg och får **en gemensam kontur** – inga linjer mellan kropp, huvud och ben.
  2. **Lager bakifrån och fram:** skugga (`shadow`) → bortre ben/arm/öra i en egen `renderCre` med **mörkare** färg → saker bakom kroppen (ryggtaggar `spikeRow`, underkäke med munhåla) → huvudsiluetten → kläder/bälten (`pp`) → närmre arm i egen `renderCre` om den ligger över bålen → detaljer (ögon `eyeM`, tänder `teethRow`, klor `clawsAt`, näsborrar, mun).
  3. **Skuggning i `shade`-funktionen** (ritas bara inuti siluetten): mörkare ovansida → ljus mage med `vgradY`, ljusfläckar med `rad(x,…,'rgba(255,255,220,.3)')` på huvud/rygg, mönster (ränder, prickar, pansarplattor), textur med `strands(…)`, och mörkare underkant.
  4. **Proportioner (chibi/MapleStory):** stort huvud, stora glansiga ögon (`eyeM` med `slit:true` för reptiler, `lid`/`lidS` för arg blick), synliga ben som bär kroppen (inte en platt korv), tydlig siluett. Rita i stora koordinater (ca 2× hitboxen) med fötterna på y=0 och nosen åt +x, skala ned i `wrap(fn, ~.5–.6)`.
  5. **Kontur:** mörk, nästan svart variant av huvudfärgen, `lw` 3–3,8 för kroppen (wrap multiplicerar med `LWM=.62`).
  6. **Animation:** gång (`o.walk`, fas `t*7–10`), andning/gungning, blink (`blinkM`), laddning (`o.charge`: darrning, öppen mun, glöd). Skademin och silverversion sköts automatiskt (`HURT` i `eyeM`, `silverTint`), men lägg gärna `R?SVP.eye:…` på ögonglöden.
  7. **Jämför alltid i galleri** (se 2.4) och titta sedan i spelet på kartan.
- **Nytt uppdrag:** se 3.10.
- **Ny karta:** se 3.5. Testa världskartan på **alla** flikar.
- **Nytt fönster:** HTML `.win[data-w]` + `openWin`-tabellen + mobil-CSS.

---

## 4. Viktiga beslut och regler vi har kommit överens om

### 4.1 Hur användaren vill ha det
- **Språk:** svenska i allt – speltexter, kodkommentarer och svar.
- **Varje runda** ger användaren en lista med önskemål. Då gäller:
  1. Implementera **allt** i listan.
  2. Testa (se 2.4). Kort test vid små ändringar, annars dator + båda mobilstorlekarna + multiplayer. **Titta på skärmdumparna.**
  3. Svara **kort på svenska**: vad som ändrats, och flagga tydligt där du har tolkat något.
  4. Pusha till `main` och uppdatera den här filen (se 0).
- **När användaren ber om en stor genomgång** (förr: "ny kontextfil"): gör först en **mer omfattande testrunda**. Testa alla klasser, alla fönster, nya kartor, mobilens båda storlekar, multiplayer och att en gammal sparfil fungerar.
- **Svara kort** för att spara usage. Instruktioner ska vara tydliga steg-för-steg-listor som säger exakt var man klickar.
- **Säg till när konversationen/sessionen börjar bli för lång.**
- Användaren behöver inte ladda upp något själv – Claude pushar till `main`. Säg kort att ändringen syns på webbplatsen om någon minut (installerad app: stäng och öppna igen).
- Är en önskan tvetydig: välj den rimligaste tolkningen, genomför den och **flagga tolkningen**. Fråga inte i onödan.
- Ber användaren om analys eller förslag: ge förslag, men ändra inget.
- Användaren spelar WoW och använder WoW-termer som "proc", "on use", "CD", "stacks", "charges", "overgive quest", "escort quest". Tolka dem som i WoW.
- "(3) uppgraderingar om inget annat anges" = talanger har 3 nivåer om inget annat sägs.
- **Siffror:** gör exakt de siffror som anges. Stämmer inte användarens egen uträkning med spelets formler: följ principen, och flagga skillnaden med konkreta exempel.
- Användaren är inte rädd för större ändringar ("vi kan alltid ändra tillbaka"), till exempel när världskartan gjordes om.

### 4.2 Regler som inte får brytas
- **Användaren testar ofta på mobil.** Allt ska fungera och synas på 740×360 utan att man behöver scrolla.
- **Gamla sparfiler måste alltid fungera.** Rör aldrig manifestets `id` (`"/jaktmarken/"`).
- **Säkerhet:**
  - Googles **Client secret** hör bara hemma i Supabase. Det ska aldrig in i spelet eller till Claude.
  - Metered-nyckeln för TURN får ligga i klienten.
- Allt ska fungera solo, som värd och som gäst, med gamla och nya sparfiler.
- **Spelet ska vara fullt spelbart på engelska:** all ny text som syns får en engelsk rad i `lang_en.js` (se 3.17).
- `MOB_ORDER`: nya monster alltid sist (snapshot-index).
- Dolda kartor (hidden maps) ska vara **något mindre** än vanliga kartor och ha **extra många spawnpunkter** (MapleStory-stil).

### 4.3 Balans och stil
- **Balans pågår.** Användaren justerar skada, EXP och stats löpande och testar själv. Gör exakt de siffror som anges.
- **Trinkets:** starka, nischade egenheter, inte "stat sticks".
- **Varje nytt vanligt monster** ska ha eget material + ett starkt rare-föremål med 0,2 % (se 3.16).
- **Skadeformel i MapleStory-stil** är föreslagen men **inte** genomförd. Gör det bara om användaren ber om det.
- Stilen ska vara MapleStory-lik och chibi (stora huvuden, glansiga ögon, en siluett med en kontur).

### 4.4 Kända fallgropar i koden
- **`//` som äter kod** på samma rad.
- **Ordning och TDZ:** `ART[n]={...ART[m]}` efter `ART[m]`. `const`/`let` som används vid laddning måste stå tidigare. Funktioner hoistas, konstanter gör det inte. (`QUEST_ORDER`/`QUEST_CHAINS` definieras efter EXP-omräkningen av uppdrag.)
- **GFX-modulens interna namn** (`TAU`, `pp`, `eyeM` …) finns inte utanför modulen.
- Huvudloopen sväljer fel, så **lyssna på `console.error` i testerna**.
- **Enheter:** `slowMonster` tar en andel 0–1. `tv()` ger talangens värde. `rangedTarget(range, ned, upp)`.
- **Snabbfältet läser nedtryckta knappar varje bildruta**, så förmågor i två steg eller med laddningar behöver släpp-logik (`p.chgHold`, `p.rund.rel`).
- **Mobil-CSS** måste ligga efter de vanliga reglerna.
- Använd `yAt`/`groundY` på kartor med höjdprofil, och `GY` i stället för 900 på kartor med annan marknivå (hoppbanan har 2300).
- CSS-klassen `.tiers` är upptagen – talangrutnätet heter `.ttiers`.
- `canLearn` kollar inte klassens träd (bara krav och poäng).
- Portaler: använd `curPortals()`, inte `curMap().portals`, så att `needQ` och vargportalen kommer med.

---

## 5. Kända buggar (inte lösta)
- Användaren rapporterade ett **"streck i fåglarnas hitbox ibland"**. Två troliga orsaker är lagade (klippning i `spriteFx` och HP-stapel genom figuren), men det är inte bekräftat. Be om en skärmdump om det kommer igen.
- **Eskorten syns bara för den egna spelaren** i multiplayer (Ivar synkas inte). Gör man eskorten i party ser de andra honom inte.
- **Vargportalen** placeras på vargens plattform. Dör vargen i en grop hamnar portalen där (inget fel, men den kan vara svår att se).
- Silvervarianten av varulven är generisk (ingen egen silverdesign).
- Zonmonstrens silvervarianter är generiska (ingen egen silverdesign). Vittrans teleport syns som en snabb glidning hos gäster i multiplayer.
- Världskartan: på Lövön på mobil kan några namnskyltar ligga tätt (t.ex. Jaktmarken I och 📍-markeringen) – inget överlapp som döljer något, men det är trångt.

- **Engelska (2026-12-11):** några dynamiskt ihopsatta meningar får svensk ordföljd eller fel plural på engelska (t.ex. "Kill 30 walking stick with abilities"). En spelare som heter som ett svenskt ord (t.ex. "Varg") visas översatt ("Wolf") för den som spelar på engelska. Små skyltar på canvas (efterlysningstavlan) kan bli trånga med längre engelska ord.

## 6. Påbörjat men inte klart
- **`visk_c`** (Viskarens tredje träd) är en tom platshållare – inga talanger och inga T4.
- **T4-talangerna** har rimliga startvärden men är **inte balanssimulerade**.
- **Klassjämförelse i level 20** (rare-vapen lvl 20, ingen rustning, 11 poäng i ett träd, skada/s mot 1 / 3 fiender, ±10 %, gjord före T4 och före den här omgångens ändringar): Gatuslagskämpe bäst mot en fiende (`gata_b` 100/145), Skogshuggare `smash` 85/166, Psykopat `kast` 93/113 men `tjur` svagast (65/76), Kolonilottare `lott_a` 81/121, Hippie Boomer ~76/120–169, **Viskaren svagast** (talangerna ger nästan inget: 74–77 / 81–92). **Ingen balans är ändrad** – användaren har fått siffrorna och kan be om justering.
- Epic-attackscrollen (`scrAtk4`) ger samma som rare (+3). Användaren har fått frågan om den ska ge mer – inget svar.
- Gigantisk själ finns, men inga monster eller föremål över level 30 finns ännu. Inget Krokoman-uppdrag finns ännu.
- Förmågor över level 12 saknas.
- Förslagen om världens layout (se 7): **Trollskogen, Kloakerna och Gruvan är byggda** (2026-12-09). Resten av förslagen (fler zoner för level 25–50) är inte påbörjade.
- **Zonernas balans** (monstrens HP/skada/EXP, gasfickornas skada 8 %, mörkrets styrka, hissarnas lås) är startvärden och inte speltestade av användaren.
- Trinkets för de nya monstren saknas.

## 7. Idéer och önskemål inför framtiden
- **Nästa steg (fråga användaren först):** dela upp `index.html` i mindre filer (t.ex. strid, monster, grafik, UI, sparning), så att framtida ändringar kräver mindre läsning.
- **Långsiktigt:** en app med riktig backend. Den gamla öppna tabellen `jaktmarken_accounts` bör på sikt fasas ut eller säkras.
- **Världen ska byggas ut** så att man når fler zoner och kan välja alternativa levelvägar (som cirkeln av zoner i MapleStory). Förslag som användaren har fått (2026-12-06):
  1. **En ring av öar** (Victoria Island): Lövbyn i mitten och en region med eget levelspann i varje väderstreck. Båtar/tåg knyter ihop ringen, så att man kan gå medsols eller motsols.
  2. **Huvudled med sidogrenar:** tydlig huvudväg (Lövön → Solön → Träsket → …) där varje region har 2–3 grenar med olika monster i samma levelspann.
  3. **Navstäder:** en stad per region (butik, bank, uppdrag) med snabbresor (tåg, båt, luftballong). Banorna runt varje stad bildar en egen liten ring.
  4. **Lager på höjden** (som El Nath och Aqua Road): undre värld (grottor, kloaker, hav) och övre värld (bergstoppar, molnriken) på samma ö.
  - **Rekommendationen** var en blandning av 1 och 3: en ring av regioner, var och en med en navstad och 4–6 banor runt. Världskartan klarar det redan eftersom den har en flik per region.
- **Träskregionen fortsätter:** fler banor, NPC:er och uppdrag (de flesta via Myra Rödlund i Träskhuset), troligen fler minibossar och utrustning upp mot level 30. Hoppbanan finjusteras av användaren genom att referera till plattformsnummer.
- **PQ:** fler PQ:n eller nya belöningar (användaren skrev "random scrolls till att börja med").
- **Trinkets:** de nya zonmonstren (lyktgubbe, vittra, troll, råtta, slem, kobold, spindel, malmklump, mörkerväsen) saknar trinkets. Solstrålen, ödlan, krokodilen, Krokoloco och varulven saknar ännu egen trinket.
- **Uppdragsidéer som användaren fått men inte valt än:** utforska/hitta gömda föremål, jakt på namngivet elitmonster, utmaning med villkor (t.ex. utan att stå i giftpölar), hantverk/bryggande åt en NPC, flera NPC:er med val, försvar i vågor, dagliga uppdrag, party-uppdrag. Redan byggt: leverans med träffgräns (`wh1`), eskort (`vlesc`), efterlysningstavla (`vlw1`).
- Möjlig förbättring: synka eskorten i multiplayer.
- Materialet *Fjäder* (skata/hök, Vindklippan) används inte i något recept än ("kanske användbar för hantverkare i framtiden").

## 8. Ändringslogg (nyast sist)

**Före 2026-12-04 (tidigare konversationer, i ordning):**
1. Stockrullning rullar till väggen. HP-reg från Str är dubbel för närstridsklasser. Kraftslag och Stockrullning kostar 10 % av bas-HP.
2. Skogshuggarens tredje träd **Djungelvrål**. Laddningssystem för förmågor (Jordskalv får 2 laddningar), en laddning per tryck.
3. Sälja direkt från väskan och **återköp** i butiken.
4. Arenans fjärde boss **Banditernas bandit** med epic-vapen (level 24) som har WoW-inspirerade egenheter.
5. **Träskregionen:** Träskhuset med Myra Rödlund, Hoppbanan (jumpquest med numrerade plattformar, taggbuskar, valbara belöningar), Ödlekällaren (ödlor som rusar) och Krokodilträsket (giftiga krokodiler, minibossen Krokoloco med giftflaskor och giftpölar). Nya utrustningsset i level 22/24/25, scrolls `scrAtk4`/`scrInt5` och trinketen Hoppgrodan.
6. Taggbuskar går inte att undvika med Agi. `trj1` kräver 7 buskar. Hök på hoppbanans topp. Giftdroppar under plattform 15 och 20. Ingen portal på toppen.
7. Giftdroppar var 3:e s. Armor minskar bara beröringsskada. Ny karta **Krokodilträsket 2** (31) med **Krokoman** (spottar gift). Krokoloco flyttad dit. Ödlan och krokodilen omritade (och Krokoloco förbättrad) i samma teknik som vargen/björnen.
8. Gigantisk själ (`sjal4`). Krokodilträsket 2 ⅔ krokodiler. Nya material och recept (inkl. Draktårshänget). Armor skalas med level. Nytt Träskhus och dörröppningsportaler.
9. Butiksscrolls +2 stat / +1 attack, monsterscrolls minst +3 stat / +3 attack. Level 15+ ingen Common. Starka Rare (0,2 %) för monster som saknade. Malm från minibossar och epic-recept. Förslag på varierande uppdrag gavs.
10. Extra smällare skjuts 0,22 s efter pilen med egen animation och väljer inte mål som redan kommer att dö. Bombpil har egen animation. Leveransuppdraget med whisky (Knut → Berit) och trinketen Spridflaskan. Monsterboken har nivåer vid 3 000 och 10 000.
11. Ny klass **Kolonilottaren** (`lott`, Int, vattenkanna, plantor i 3 steg, 3 träd balanserade med simulering) och vattenkannor på alla vapennivåer.
12. Spelarnas ögon som NPC:ernas. Grafiköversyn: marginal i `spriteFx`, HP-staplar ovanför figuren, ikoner och porträtt krymps så att inget klipps. **Partyquest Solrosens skydd** (Solrosbacken/Solrosfältet, Tora, Stråla, Mördarsnigel).
13. Whiskyuppdraget kraschade dialogen (lagat). Vapenattack-scrolls från monster −1. Kolonilottaren: vattnar närmaste ofullvuxna planta, planterar på närmaste plattform i luften, plantor ersätts inte, Pumpaland = laddningar. PQ i 3 nivåer. Klassjämförelse i level 20.

**2026-12-04 (runda 1):**
14. Stark vänsterhand: andra handens kniv +10/20/30 % attack och attackhastighet (i stället för skada).
15. Pumpan bedövar 0,5/0,75/1 s, +30 % skada, står i 3 min.
16. Flygande monster −30 % beröringsskada.
17. Stenkulornas taggar syns tydligt (`drawThornShell`).
18. Stenpappa-uppdraget kräver 2 fällningar.
19. Ogräs överallt: snåren är fullvuxna och kan inte vattnas.
20. **Ducka** (↓/S/joystick nedåt): halverad träffyta mot projektiler.
21. Whiskyflaskan bärs i famnen (inga anfall, rullning okej) och uppdraget ger dubbel EXP.
22. EXP-kravet +5 % från level 10.
23. Själar: nya procentregler, räknat med tidigare själar men utan scrolls.
24. Gödselvatten staplas 3 gånger. Nässlor slow 20/30/40 % och högre träffyta mot flygare.
25. Kolonilottaren +20 % attackhastighet när den står still och håller inne attack.
26. Knivig sits under kullerbyttan skjuter rakt åt sidorna.

**2026-12-05:**
27. Själar: vapnets attack räknas som attack (+10 %), bara armor får +20 %.

**2026-12-06:**
28. **Världskartan omgjord:** utspridd layout (`WM_POS`), dolda kartor visas inte (Solrosfältet blev "🌻 PQ" vid Solrosbacken), cirklar med level och svårighetsfärg, en förklaring av färgerna, helskärm med Info-panel på mobil och mer grafik i Träskregionen.
29. **Björngrottan** (dold, från Jaktmarken IV uppe till höger).
30. **T4-talanger**: 2 per träd (33 nya) och talangfönstret som rutnät utan scroll på mobil.
31. Förslag på hur världen kan byggas ut (inget ändrat).
32. **Varulvslyan I–III** (dolda kartor via 1 % vargportal), **varulven** (klor, rusning, egna drops och recept), **efterlysningstavlan** (`vlw1` → fast portal vid lägret) och **eskortuppdraget** `vlesc` med Jägaren Ivar (nytt eskortsystem).
33. Den här CLAUDE.md skrevs inför flytten till Claude Code, efter en bred testrunda (alla klasser, alla fönster, kartorna 1–37, 1280×720, 915×412, 740×360, multiplayer och en gammal sparfil – inga fel).

**2026-12-06 (Claude Code):**
34. Flytt till Claude Code: `CLAUDE.md` lagd i repot (kontextfilen från chatten + arbetsregler i avsnitt 0). Ändringar pushas direkt till `main`, och filen uppdateras vid varje uppladdning. Inga ändringar i spelet.
35. **Rep i Varulvslyan I–III** (`VL1/VL2/VL3_ROPES`) så att alla plattformar går att nå (även `step` och `rock` vid Ivar). **Ivar flyger inte längre:** hoppar ned från stenen, rullar och går bara på marken; spjutstöt som attackanimation. Förklarade EXP-kurvan för användaren (inget ändrat).
36. **Ny EXP-kurva** (v4, se 3.2): från level 10 +28 % / 15 +22 % / 20 +15 % per level, gamla gubbar behåller sin andel. **Ivar:** 40 % långsammare, slåss bara mot fiender inom 80 px, och fiender ger sig oftare på honom.
37. Ivars räckvidd tillbaka till 110 px (förra ändringen var en feltolkning). I stället **går han nu mot fiender inom 300 px** och slåss, om fienden är inom 450 px från spelaren.

**2026-12-08:**
38. Eskorten (`vlesc` aktivt, Varulvslyan I–III): inga silvermonster och 50 % fler monster på marken. Ivar −30 % HP (630) och anfaller 30 % långsammare. Pil mot nästa bana på Gläntan, JM I och JM II när alla uppdrag där är klara. Nytt uppdrag `bar6` (själ i nya vapnet 3 gånger). Whiskyuppdraget tas hos Knut i Lövbyn (nytt `turnIn`-fält) och flaskan försvinner nu efter inlämning. Tålamod ger bara basattacken bonusskada. Aktiv speltid per gubbe visas i väskan.

**2026-12-09:**
39. **Tre nya zoner** (förslagen från förra rundan): **Trollskogen** (Trollskogen I–II via Stockskogen II, dolda Trollkungens sal; lyktgubbar, vittror som teleporterar, mossatroll som kastar sten, miniboss Bergatrollet; sidval mellan Vittran Vira och Trollet Tufs), **Kloakerna** (via brunnslocket i Lövbyn, Kloakerna I–II, dolda Råttboet, smugglargång till Hidden Bandit lair; jätteråttor i flock, slemklumpar som delar sig, smugglare, miniboss Råttkungen; Alkemisten Algot) och **Gruvan** (via Stenmarken: Gruvlaven med hissar → Övre orten 22–26, Djupa schaktet 31–35, Avgrunden 41–45; mörker, gasfickor, kobolder med dynamit, gruvtroll, kristallspindlar, malmklumpar, mörkerväsen, miniboss Gruvfrun; Gruvfogden Gustav med 7 uppdrag inkl. hjälmjakt och hisslås). 15 nya monster, 11 material, 5 utrustningsset, 14 rare-föremål, 9 recept (inkl. klassvapen tier 6–7), 16 uppdrag och två nya flikar på världskartan.

**2026-12-11:**
40. **Engelska som språkval:** språkväljare med 🌐 och svensk/brittisk flagga i inloggningen och i Inställningar. Engelska gör hela spelet engelskt (≈3 000 texter: föremål, monster, kartor, NPC:er med engelska titlar som Hunter Berit, uppdrag, talanger, förmågor, fönster, toasts, databasen, världskartan, hjälptexter). Ny fil `lang_en.js` och språkmotorn `I18N` som översätter det som visas (logik och sparfiler orörda). Testat: alla 6 klasser, alla fönster, alla uppdrag i alla lägen, alla föremål, databasen, världskartans alla flikar, 1280×720, 915×412, 740×360 och multiplayer med en svensk och en engelsk spelare.

**2026-12-14:**
41. **Discord-länk** till servern "Simply Complicated Games" (delas med de andra spelen). Konstanten `DISCORD_URL` och hjälpfunktionen `discordBtn(txt,cls)` ligger först i `<script>`. Knappen finns på inloggningsskärmen (under Databas/Topplista), på Välj gubbe (i knappraden) och i Menyn (Esc, ovanför Logga ut). Stil `.btn.discord` sist i `<style>`. Engelska: "Gå med i vår Discord" → "Join our Discord" i `lang_en.js`.
