# TODO — Svensk ordklocka

Ordningen är medveten: bygg grunden först, sen mjukvarulyxen. Från steg 2 och
framåt rörs aldrig hårdvaran igen — allt är firmware/HA (OTA efter första flashen).

**Status 2026-09-02: klockan hänger på väggen och visar svensk tid.** Steg 1, 3
och det mesta av 4–5 är klara. Kvar är automationerna och simulatorkortet.

## 1. Färdigställ bygget ✅
- [x] Top Shell printad (svart + transparenta bokstäver, AMS)
- [x] Bakplatta v2: piggslitsar fixade, stripband, ficka nere, tratt-krok
- [x] Printa om Top Shell (`PRINTA/1_` + `2_`) — kabelslitsar per rad,
      bred matningsslits vid LED 0, stripurtag i kolumnväggarna
- [x] Printa om bakplattan (`PRINTA/3_` + `4_`) — 12,5 mm ram,
      13 mm USB-C-öppning, ESP32-bay med limplatta och krok
- [x] Vänta in leverans: WS2812B 74/m 2 m + ESP32 DevKit v1
- [x] Klipp 10 rader à 11 LEDs, klistra i banden, löd serpentin
- [x] Testa alla 110 LEDs INNAN plattan skruvas fast
- [x] ESP32 i fickan, skruva M3 i hörnpelarna
- [x] Häng på tratt-kroken

> Nio skarvar, alla mätta och verifierade rad för rad. Rutinen och fällorna
> ligger i [`docs/KOPPLING.md`](docs/KOPPLING.md) — särskilt att ett
> kontinuitetspip inte räcker på strömledare (en fog på 80 Ω piper glatt och
> stryper ändå raden) och att pilarna ska växla varannan rad.

## 2. Firmware steg 1 — johniak + svensk patch ⏭️ ÖVERHOPPAT
Medvetet hoppat över. Kortet kom med WLED, och steg 3 hade ändå ersatt den här
firmwaren. `PATCH.md` (johniak-patchen) ligger nu i git-historiken —
tidslogiken där är samma som usermoden använder.

## 3. Firmware steg 2 — WLED med svensk word clock-usermod ✅
- [x] Custom-bygg av WLED 16.0.1 med egen usermod
- [x] Porta svenska ordtabellen till usermodens layout (rad/kolumn, inte LED-index)
- [x] Konfigurera 2D-matris 11×10, serpentin, första LED nere till vänster
- [x] Kuratera 17 presets — 5 klocklägen, 5 figurer, 7 helmatriseffekter
- [x] Figurlägen: hjärta, stjärna, gran, snöflinga, katt, blixt, utropstecken
- [x] Sifferdisplay — timer, temperatur och nedräkning är samma tvåsiffriga läge
- [x] `script.ordklockan_timer`, `script.ordklockan_visa_sensor` och
      automationen som håller talet färskt
- [x] Exponera aktuell fras och tänd-mask i `/json/info` för Home Assistant
- [x] OTA-flasha
- [x] NTP + tidszon CET/CEST med automatisk sommartid
- [x] Boot-preset `Klockläge` — klockan kommer tillbaka likadan efter strömavbrott
- [x] Lokal NTP-källa: NAS:en (`192.168.1.30`, DSM:s NTP-server). Krävde en ny
      brandväggsregel `AUTO IoT till NAS NTP` i GrimSQL/udm-firewall — UDM:en kör
      ingen egen NTP-server, verifierat med SNTP-probe mot alla tre VLAN

Källkod och byggguide: [`firmware/wled-usermod/`](firmware/wled-usermod/README.md).
Presets skapas om med [`tools/presets.py`](tools/presets.py).

## 4. Home Assistant-integration
- [x] WLED-integrationen → `light.ordklockan` + 17 entiteter till
- [x] `packages/ordklockan.yaml`: rest_command för klockläget, `sensor.ordklockan_text`
      (aktuell fras), `binary_sensor.ordklockan_klocklage`
- [x] `script.ordklockan_scen` — sätter preset OCH klockläge i ett anrop
- [x] `input_boolean.ordklockan_manuell` — manuell styrning vinner alltid över
      automationerna. Kortets knappar går via script som tänder flaggan;
      automationerna anropar tjänsterna direkt och rör den aldrig
- [x] Automation: släck när huset larmas **borta** (skalskydd undantaget — då är
      någon hemma). Nollställer också flaggan, så hemkomsten börjar rent
- [x] Automation: Lugn kväll efter solnedgången, Klockläge i dagsljus
- [x] Automation: släpp manuell styrning kl 04 som säkerhetsnät
- [x] Automation: rätta tiden om den glidit. WLED:s `Toki::millisecond()`
      räknade upp sekunder utan lås trots att den anropas från både
      Arduino-loopen och AsyncTCP-tasken — en tappad uppdatering flyttade
      klockan exakt 49 dygn 17:02:47 framåt, två gånger natten till 3 sep 2026.
      Firmwaren är patchad (`toki-threadsafe.patch`), automationen är nätet
      under: enheten NTP-synkar bara var 11,7:e timme
- [ ] Automationer kvar: larmblink (röd puls vid utlöst larm), hemkomst-puls,
      tvätt-klar. Alla tre vill ha en **figur** nu när klockan kan visa ❗ och ✓,
      inte bara en färg

## 5. Lovelace-dashboard
- [x] Effektväljare som knappgrid, scenknappar (Klockläge / Party / Lugn kväll / Natt),
      ljusstyrka, palett, hastighet — i `lampor`-vyn, Viktors button-card-stil
- [x] Simulatorn som live-kort — ritar firmwarens **egen** mask (`u.OrdklockanRutnat`,
      110 tecken i läsordning) via `sensor.ordklockan_rutnat`. Kortet duplicerar
      alltså ingen ordtabell i JavaScript och kan inte säga emot väggen
- [x] Kortet speglar väggens **faktiska pixlar** via `/json/live`
      (`sensor.ordklockan_pixlar`, 110 färger i attributet `leds`, en pollning
      per sekund). Masken räckte inte: den säger vad usermoden ritar, inte vad
      väggen lyser med. I läge `av` maskerar usermoden ingenting och publicerar
      en helt tänd mask — masken sa 110 tända celler medan Eld i verkligheten
      tände 53. Elva av sjutton presets kör en effekt och gick inte att återge
      med mask + en färg. Noteringen ovan om att kortet "inte kan säga emot
      väggen" gällde bokstäverna, inte ljuset
- [x] Knapparnas accentfärg följer väggens färg i stället för fast bärnsten,
      med läsbarhetsvakt för ljust tema
- [ ] Automations-togglar + ev. plats på floorplanen
- [ ] WLED:s webb-UI som iframe-flik för finlir

## 6. Ordklocka nr 2, till mamma o pappa
Andra exemplaret, samma firmware och layout. Byggs och testas hemma på vårt
nät, flyttas sen till deras.
- [x] Ny ESP32 flashad med samma WLED-bygge (USB 2026-12-05, sen OTA).
      MAC `d4:e9:f4:b1:26:b4`. Kortet gick inte in i flashläge själv: håll
      BOOT när flashningen startar
- [x] På IoT-nätet hemma: `Ordklockan Mamma Pappa`, `192.168.30.18`,
      `http://ordklocka-foraldrar.local`. Config och de 17 presetsen kopierade
      från klocka 1, visar svensk tid
- [x] Strip lödd, alla 110 LEDs testade vita (2026-12-05). Första inkopplingen
      hade + och GND omkastade vid strippen (se KOPPLING.md), och två
      högerskarvar släppte under bygget: rad 10→9 och rad 8→7. Säkra
      skarvarna med smältlim innan plattan skruvas
- [x] Skruvad och klar 2026-12-05, ESP32:n fäst med dubbelhäftande tejp.
      Alla 110 testade vita efter ihopskruvningen
- [ ] **Lägg in mamma o pappas WiFi** när allt är helt klart, sist av allt.
      Gör det på plats eller med deras SSID i förväg, och kolla samtidigt:
  - ~~NTP: byt från NAS:en~~ Klart 2026-12-05: `pool.ntp.org`, som funkar
    både här och hos dom. Verifierat med omstart, synkade inom 24 s
  - Deras nät kan läggas in redan nu som **andra** nät (Config → WiFi Setup
    → `+`), så behålls IoT här hemma. ESP32:n klarar bara **2,4 GHz**: har
    deras router separata nät för 2,4 och 5 GHz, välj 2,4-nätet
  - Hittar den inget nät startar den `WLED-AP` (`wled1234`, `4.3.2.1`)
  - Home Assistant och `/json/live`-kortet når den inte där. Inget att
    göra, men automationerna här hemma rör bara klocka nr 1
  - Ta bort den fasta IP:n/klientnamnet ur vår UniFi när den flyttat

## Lösa trådar
- **330 Ω på datalinjen** är medvetet överhoppad. Klockan har gått felfritt utan
  den; är den första åtgärden om flimmer dyker upp.
- **`ordtest.py` mot `--all`** har aldrig körts hela varvet med plattan på.
  Värt att göra en gång för att se alla tolv femminutersblock.
- **WLED backar av 5 minuter** efter varje misslyckad NTP-uppslagning. Testa
  alltid NTP-ändringar med en omstart — annars mäter du backoffen och drar fel
  slutsats om nätverket.
