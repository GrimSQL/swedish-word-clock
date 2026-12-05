# MakerWorld-beskrivning

Färdig text att klistra in när modellen läggs upp. Varje fält ligger i ett eget
kodblock. Bilder och 3MF med printprofil fixar du själv.

**Innan publicering**
- Lägg upp den som **Remix** av johniaks "Word Clock" på MakerWorld.
- Kolla licensen på hans MakerWorld-sida och välj samma eller en som den tillåter.
  Hans GitHub-repo (johniak/word-clock) har ingen licensfil alls, så MakerWorld-sidan
  är det som gäller. STL-filerna här är genererade från noll av `generator/generate.js`,
  men de följer hans mått och monteringsmetod, så remix är det ärliga valet.
- Ladda upp de fyra filerna i `PRINTA/74-LEDs-per-meter/` plus din 3MF.
- Brag-videorna: `brag-output/brag-en.mp4` (engelska) och `brag-output/brag.mp4` (svenska).

## Titel

```text
Swedish Word Clock (Svensk Ordklocka) - WLED, 110 LEDs, letters printed in place
```

## Kort sammanfattning

```text
A word clock that tells the time in Swedish. Letters are printed in place in transparent filament, 10 uncut rows of 74 LEDs/m strip, ESP32 running WLED with a custom Swedish usermod. Works with Home Assistant.
```

## Beskrivning

```markdown
## Svensk Ordklocka

A word clock that tells the time in Swedish, the way people actually say it. At 16:25 it reads KLOCKAN ÄR FEM I HALV FEM ("five to half five"). Every five-minute step lights the matching words, and the clock runs on an ESP32 with WLED.

It is a Swedish remix of johniak's Word Clock. The outer size, cell pitch and assembly method are the same, so his build approach carries over. The letters, the 11 x 10 layout and the time logic are new.

### What makes it different

- **Letters printed in place.** The front is one object with two parts: black body and transparent letters. No stencils, no bridges, real letter shapes. Needs AMS or another multi-colour setup.
- **No cut strips inside a row.** The 13.51 mm cell pitch matches a 74 LEDs/m strip, so each row is one uncut piece of 11 LEDs. You only solder at the row ends: 9 splices in total.
- **Strip guides printed into the back plate.** Ten white bands in the first layer show exactly where each LED row goes. No measuring.
- **Electronics live in the back plate.** A 12.5 mm rim forms the box. There is a bay for the ESP32 DevKit v1, a USB-C opening and a self-centring funnel hook for the wall screw.
- **Verified layout.** The grid comes from a browser simulator, and the generator refuses to build if a single cell differs. All 288 five-minute times are checked on every run.

### Firmware

Stock WLED 16 with a small Swedish word clock usermod (source on GitHub). Besides the time it can show a heart, a star, a Christmas tree and a two-digit number, all controllable from Home Assistant over the JSON API. After the first USB flash, every update goes over the air.

### Files

1. `1_topshell-SVART.stl`: front body, black
2. `2_topshell-bokstaver-TRANSPARENT.stl`: letters, transparent
3. `3_bakplatta-SVART.stl`: back plate, black
4. `4_bakplatta-markeringar-VIT.stl`: strip guide bands, white or any contrast colour

Import 1 + 2 together as one object with multiple parts, and 3 + 4 the same way.

### Print settings

- PLA, 0.2 mm layers, no supports, brim
- Front: face down on the plate. The letters look mirrored in the slicer. That is correct, the face is printed against the plate.
- Use **transparent** PLA for the letters, not white. White makes the light dull and blotchy.
- Back plate: strip side (with the bands) down.
- No AMS for the back plate? Skip file 4. The bands then become 0.2 mm recessed grooves instead.
- Fits a 256 mm bed with room for the prime tower.

### Bill of materials

- WS2812B LED strip, 5 V, **74 LEDs/m**, max 10 mm wide, 2 m (110 LEDs used)
- ESP32 DevKit v1 (52 x 28.7 mm), preferably without soldered pin headers
- 5 V 3 A USB-C charger and a USB-C cable
- 330 ohm resistor (in series on the data line)
- About 2 m of 24 AWG silicone wire (red, white, green)
- 4x M3 self-tapping screws, 8-10 mm
- Heat shrink, super glue, hot glue
- One wall screw, head max 9 mm

Other strip densities (60 or 144 LEDs/m) will not line up with the cells.

### Assembly in short

1. Cut the strip into 10 rows of 11 LEDs. Never cut inside a row.
2. Stick each row on its band. LED 0 (data in) is the bottom row, next to the cable hole, running left to right. Then serpentine upwards.
3. Solder 5V, GND and DIN between row ends. The loops go out through the slots in the outer walls and rest in the side channel.
4. Wire to the ESP32: 5V to VIN, GND to GND, DIN through the 330 ohm resistor to GPIO16 (labelled RX2 on most boards).
5. Glue the ESP32 into the bay, metal can down. Close with 4x M3. Hang it on a screw that sticks out 3-4 mm.

Check every splice with a multimeter before you connect power. The full wiring guide on GitHub has a step-by-step check for each row.

### Source and docs

Everything is on GitHub: github.com/GrimSQL/swedish-word-clock

- Simulator: grimsql.github.io/swedish-word-clock
- Build guide and wiring plan (Swedish): docs/
- WLED usermod: firmware/wled-usermod/
- Home Assistant package: homeassistant/
- Generator (Node.js) if you want to change the font or the layout: generator/

### Credits

Based on johniak's Word Clock (dimensions and assembly method). Swedish time logic inspired by machosallad/tidsram.

---

**På svenska:** Ordklocka som visar tiden på svenska, som man faktiskt säger den. Bokstäverna printas på plats i transparent filament, och varje rad är en hel bit av en 74 LEDs/m-strip, så det blir bara 9 skarvar att löda. Den kör WLED med en egen svensk usermod och kan styras från Home Assistant. Byggguide och kopplingsplan på svenska finns på GitHub.
```

## Taggar

```text
word clock, wordclock, swedish, svenska, clock, wled, esp32, ws2812b, home assistant, led, multicolor, ams
```

## Kategori

```text
Household > Decor (eller Gadgets > Clocks om den finns)
```
