# Inköpslista: svensk ordklocka

Allt som behövs för en klocka, från printern till väggen. Mått och siffror är
hämtade från [`BYGGE.md`](BYGGE.md) och [`KOPPLING.md`](KOPPLING.md).

## Elektronik

| Antal | Del | Viktigt att kolla |
|---|---|---|
| 2 m | WS2812B LED-strip, 5 V | **74 LEDs/m** för standardklockan (13,51 mm cellavstånd). Säljs nästan bara från Kina; med vanlig 60/m-strip bygger du [60/m-varianten](#60-ledsm-varianten) i stället. 144/m passar inte. Max 10 mm bred. 110 LEDs går åt, resten är marginal |
| 1 | ESP32 DevKit v1 | 52 × 28,7 mm, bayen är måttad för exakt det kortet. Helst **utan lödda stiftlistor**, annars får de klippas korta (ramen är 12,5 mm) |
| 1 | 5 V 3 A USB-C-laddare | Matar ESP32:n och strippen. WLED begränsar strömmen till 2 A |
| 1 | USB-C-kabel | Går ut genom öppningen i ramens underkant |
| 1 | Resistor 330 Ω | I serie på datakabeln (GPIO16 → DIN) |
| ca 2 m | 24 AWG silikonkabel, röd/vit/grön | Till de 9 radskarvarna (~6 cm per ledare) och matningen till ESP32:n |

## 60 LEDs/m-varianten

Samma klocka med strip som går att köpa i Sverige. Bygget beskrivs i
[`BYGGE.md`](BYGGE.md#60-ledsm-varianten). Det här skiljer sig från listan ovan:

| Antal | Del | Viktigt att kolla |
|---|---|---|
| 2 m | WS2812B LED-strip, 5 V, **60 LEDs/m** | **Max 10 mm bred**: 12 mm-strip (vanligt på 144/m, finns även på 60/m) ryms inte i banden. 110 LEDs = 1,83 m. 2 m räcker om en rad får gå över en fabriksskarv; vill du undvika skarvarna (oftast var 0,5 m = 30 LEDs, alltså 2 rader per bit) behövs 2,5 m |
| | Svart PLA | Ungefär 40 % mer än standardklockan, plattan är 222 × 210 mm |

Allt annat (ESP32, laddare, kabel, skruvar, verktyg) är detsamma.

## Filament

| Färg | Till | Åtgång |
|---|---|---|
| Svart PLA (opak) | Skal + bakplatta | Under 350 g (det är massivt räknat, slicern visar exakt) |
| **Transparent** PLA | Bokstäverna | ca 10 g + purge. Transparent, **inte vit**, annars blir ljuset grumligt |
| Vit PLA (valfri kontrast) | Markeringsband för strippen | Några gram. Utan AMS kan filen skippas |

AMS (eller annat flerfärgssystem) behövs för att printa bokstäverna på plats i fronten.

## Montering

| Antal | Del | Till |
|---|---|---|
| 4 | M3 självgängande skruv, 8-10 mm | Bakplattan i skalets hörnpelare |
| 1 | Väggskruv eller spik, huvud max 9 mm | Tratt-kroken, ska sticka ut 3-4 mm från väggen |
| | Krympslang, tunn | Över varje skarv |
| | Superlim | ESP32:ns metallburk mot limplattan |
| | Smältlim | Avlastning i varje radände |

## Verktyg

| Verktyg | Varför |
|---|---|
| Lödkolv + tenn | 9 skarvar à 3 ledare + matningen |
| Flussmedel | Gör förtenningen av strippens lödöar mycket lättare |
| Avlödningsfläta | Tar bort bryggor mellan lödöarna |
| Multimeter med summer | Kontrollera varje skarv innan ström, se KOPPLING.md |
| Avbitare + skalartång | Klippa strip och kabel |
| Värmepistol eller tändare | Krympa slangen |
