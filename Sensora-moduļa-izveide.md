# SENSORA MODUĻA IZSTRĀDE

## 1. Sensora moduļa elektrisko un mehānisko komponenšu izvēles un iegādes komentāri

Veidojot bezvadu sensora moduli, pirmām kārtām nepieciešams iegādāties un sagatavot uzstādīšanai visas nepieciešamās elektriskās un mehāniskās sensora moduļa komponentes. Sensora moduļa komponenšu saraksts ir redzams zemāk redzamā tabulā.

| Komponente | Modelis/nomināls | Skaits |
| :--- | :--- | :--- |
| Kontrolleris | ATmega328 (Arduino PRO mini 3.3V 8MHz vai 5V 16MHz versija) | 1 |
| Radio modulis | HC-12 SI4438/4463 433MHz | 1 |
| Akumulatoru uzlādes/aizsardzības modulis | TC4056A Lithium Battery Charger Module Charging Board With Protection Functions | 1 |
| Akumulatoru baterijas | 18650 2600mAh+ 1-2 gab. | 1-2 |
| PCB plate | Elektriskā plate sensora moduļa komponenšu montāžai | 1 |
| Korpuss 118*78*24mm ABS | 118*78*24mm ABS vai 118*78*33mm ABS vai cits ar atbilstošiem izmēriem | 1 |
| Vadi | Silikona izolācijas montāžas vadi (ap 0.1mm² sensoram un ap 0.5mm² barošanai) | 1 |
| Skrūves | M2.5 5mm plastmasai paredzēta pašvītņgriezes skrūve (Plastic thread-forming screw) PCB montāžai korpusā | 2 |
| Rezistors | 100KOm SMD1206 | 2 |
| Rezistors | 200Om SMD1206 | 2 |
| Rezistors | 100Kom SMD1206 | 1 |
| Rezistors | 33Kom SMD1206 | 1 |
| Tranzistors | SMD SOT23 BSS138 | 2 |
| Sensors | (atkarībā kurš – TH, THCO2, SH(augsnes mitruma), PH, EC) | 1 |

Papildus pie detaļu saraksta var tikt pieskaitīts ISP (In-System Programming) programmators (skat. att. zemāk), vai kāda no Arduino platformām (piemēram Arduino Nano), kura var tikt izmantota ISP programmatora lomā, lai ielādētu jaunu kodolu mikrokontrolelrī.

***
*Att. 1.1. ISP programmators*

Līdzīgi, vēlākai mikrokontrollera programmēšanai, būs nepieciešams CP2102 USB/TTL adapteris vai cits saderīgs programmētājs.

*Att. 1.2. CP2102 USB/TTL adapteris*

Radikomponentes ir iegādājamas vai nu Latvijas radiodetaļu veikalos vai nu ārzemju internet veikalos (Farnell, Mouser Electronics, Ebay, Aliexpress utml.)

### 1.1 PCB plate

Viens no sensoru moduļa elektriskās daļas pamat elementiem ir PCB (Printed Circuit Board) plate, kas tiek pasūtīta pie PCB ražotājiem. Labu cenu un piegādes termiņus piedāvā serviss jlcpcb.com (Ķīna), kur 5 sensora moduļa PCB plates ar piegādi var izmaksāt tikai dažus eur (piegādes laiks līdz dažām nedēļām).

Lai to paveiktu, ir jāizmanto instrukciju pielikumos atrodamais Gerber faila arhīvs .zip, pēc kura ražotājs izgatavos nepieciešamo PCB plati.

*Att. 1.3. IRIS-2 sistēmas sensora moduļa PCB plate*

Sensoru moduļa izveide ir iespējama arī bez PCB plates, (savienojot visas radio komponentes savā starpā ar montāžas vadiem, vai uz salodējot tos uz speciālas maketplates (skat. att. zemāk)), tomēr tas nebūs tik parocīgi, it īpaši veidojot sensora moduli izmantojot radio komponentes SMD formfaktorā.

*Att. 1.4. Lodējamās maketplates piemērs*

### 1.2 Mikrokontrollera platforma Arduino PRO mini

Arduino PRO mini mikrokontrollera platformas pieejamas dažādās versijās no dažādiem ražotājiem.

Iegādei pieejamas divas pamatversijas:

1) 3.3V 8MHz versija;
2) 5V 16MHz versija.

Tās atšķiras savā starpā ar iebūvētā sprieguma stabilizatora izejas spriegumu (3.3V vai 5V) un ārējā takts ģeneratora darba frekvences (8MHz vai 16MHz). Izejot no tā, ka sprieguma stabilizators tiek atslēgts un netiek izmantots, bet arējā takts ģeneratora vietā tiek izmantots iekšējais (uz 8MHz), seko, ka šim projektam **derēs abas šīs versijas!**

**Ieteicams izmantot tieši šo oriģinālo platformas versiju**, jo tā ar vienu darbību ir viegli modificējama tās maksimāli energoefektīvam darba režīmam.

Izmantojot minēto oriģinālo platformas versiju (skat att. zemāk), tās maksimālai darbības energoefektivitātei ir nepieciešams pārliecināties, ka kontakts SJI ir brīvs (atlodēts).

*Att. 1.5. Oriģinālā Arduino PRO mini mikrokontrollera platforma*

Tas atslēdz barošanas shēmas daļu (skat. att. zemāk) un indikācijas gaismas diodi no mikrokontrollera, tādējādi barojot mikrokontrolleri caur Vcc kontaktu mikrokontrollera dziļā miega režīmā tiek iegūta maksimālā visas mikrokontrollera platformas shēmas darbības energoefektivitāte bez liekiem patērētājiem.

*Att. 1.6. Oriģinālās Arduino PRO mini mikrokontrollera platformas elektriskā shēma*

Neoriģinālajās platformās tāds kontakts var nebūt izveidots, tad ir nepieciešams veikt **divas** sekojošas darbības (skat. att. zemāk):

a) Atlodēt barošanas indikācijas gaismas diodi vai tās rezistoru, pārtraucot gaismas diodes barošanas ķēdi;
b) Atlodēt visu sprieguma stabilizatora mikroshēmu, vai kā minimums tās izejas kontaktu.

*Att. 1.7. Neoriģinālās Arduino PRO mini mikrokontrollera platformas versija*

Uzreiz der piezīmēt, ka programmas kodola ielādēšanu mikrokontrollerī (kas aprakstīts zemāk) nepieciešams veikt **PIRMS** mikrokontrollera platformās ielodēšanas PCB platē.

### 1.3 Radio modulis HC-12 SI4438/4463

Gatavojot sensora moduļa elementus montāžai, radio modulim *HC-12 SI4438/4463* ir nepieciešams pieslēgt antenu. Antenas lomu var pildīt vai nu komplektā nākošās uztītā antena (att. 1.8.) (kas nav tik efektīva), vai nu vienkāršākajā gadījumā tas var būt **173mm** garš tieva vada gabals (att. 1.9.), kuram **maksimālai efektīvai** datu raidīšanai un iztveršanai ir jābūt iztaisnotā stāvoklī (ārpus sensora moduļa korpusa, vai tā iekšienē (ja tas nav metāla), ja ļauj korpusa izmēri). Pieļaujas arī, ka šis antenas vads nav taisns, bet tad maksimālais datu pārraides attālums samazināsies.

*Att. 1.8. HC-12 radio modulis ar uztīto antenu*

*Att. 1.9. HC-12 radiomodulis ar vada antenu gatavā sensora moduļa PCB platē*

Tāpat kopā ar šo moduli var tikt izmantota arī ārējā antena (skat. att. zemāk), izmantojot SMA-to-IPEX pāreju, taču veicot tās izvēli jāseko līdzi tam lai tā atbilst HC-12 radiomoduļa raidīšanas frekvencei (433MHz) un jaudai.

*Att. 1.10. HC-12 radiomodulis ar ārējo antenu*

### 1.4 Sensoru moduļa korpuss 118*78*24(33)mm ABS

Norādītais korpuss ir viens no kompaktākajiem variantiem, ko ar izmantot dotā sensora moduļa izstrādei. Iespējams izmantot arī citus korpusus, galvenais nodrošinot visu komponenšu izvietošanu un pēc iespējas labāku gaisa cirkulāciju ap sensoru (ja tas ir saistīts ar gaisa parametru mērīšanu), lai nodrošinātu pēc iespējas precīzākus mērījumus. Šim nolūkam arī norādītajam korpusam jāveic perforācija sensora tuvumā, nodrošinot svaiga gaisa cirkulāciju.

*Att. 1.11. Sensoru moduļa korpusa variants*

Detaļu izvietojuma piemērs ar TH sensoru redzams zemāk redzamajā attēlā.

*Att. 1.12. Gatava TH sensoru moduļa piemērs*

### 1.5 Akumulatoru baterijas

Par barošanas elementu dotajā sensoru modulī paredzēts izmantot litija jonu akumulatoru baterijas ar nominālo spriegumu 3.7V (3-4.2V). Piedāvātajā korpusā iespējams uzstādīt 1-2 akumulatoru baterijas populārajā formfaktorā 18650 (skat. att. zemāk).

*Att. 1.13. Akumulatoru baterija formfaktorā 18650un tās turētājs*

Parasti pieslēdzoties šāda veida akumulatoru baterijām (att. 1.13. a) izmanto punktmetināšanas metodi, kas ļauj izveidot labu elektrisko savienojumu nepārkarsējot pašu bateriju. Ja pieejas pie šādas tehnoloģijas nav, iespējams pasūtīt šādas akumulatoru baterijas ar jau piemetinātiem kontaktiem (att. 1.13. b), pie kuriem turpmāk var drošāk pielodēt vadus, kas baros elektrisko shēmu.

Ja atļauj izvēlētā sensora moduļa korpusa izmēri, tad iespējams izmantot arī speciālus akumulatoru bateriju turētājus (att. 1.13. c), kas pie tam ļaus arī perspektīvā operatīvi nomainīt minētās akumulatoru baterijas.

## 2 PROGRAMMNODROŠINĀJUMA SAGATAVOŠANA DATORĀ

### 2.1 Arduino IDE instalēšana

Arduino IDE ir Arduino mikrokontrollera platformu programmas kodu izstrādes un ielādes vide, tāpēc, ja šī programmatūra nav pieejama Jūsu datorā, to nepieciešams uzinstalēt. Lai to veiktu, izpildiet sekojošas darbības:

1. Atveriet pārlūku un dodieties uz: https://www.arduino.cc/en/software
2. Lejupielādējiet un instalējiet Arduino IDE (vēlams versiju 1.x.x, t.i. kādu no pēdējām pirmās paaudzes pēdējām versijām, jo uz tās pamata sagatavota turpmākā instrukcija).
3. Palaidiet Arduino IDE programmatūru pēc tās instalēšanas.

### 2.2 Programmas koda bibliotēku sagatavošana

Programmas koda izstrādes laikā tiek izmantotas vairākas ārējās programmas koda bibliotēkas, kuras jāpievieno kopējam bibliotēku sarakstam, lai piedāvātais programmas kods varētu tikt veiksmīgi nokompilēts pirms tā ielādes mikrokontrollerī.

Lai to izpildītu, lejuplādējiet piedāvāto zip arhīvu ar sensora moduļa programmas kodu un tam nepieciešamajām bibliotēkām. Lai pievienotu augstāk minētās bibliotēkas sekojiet zemāk redzamajām norādēm:

1. Piedāvātajā arhīva .zip mapē atrodiet mapi “libraries”, izpakojiet to un kopējiet tās saturu (mapes ar bibliotēkām) uz:
   - Windows: `Documents\Arduino\libraries\`
   - Mac/Linux: `~/Arduino/libraries/`
2. Alternatīvi Arduino IDE vidē atveriet:
   `Sketch` → `Include Library` → `Add .ZIP Library...`
   un izvēlieties katru bibliotēku `.zip` formātā un pievienojiet to.

Pēc bibliotēku pievienošanas ir nepieciešams restartēt Arduino IDE vidi, lai tās tiktu akceptētas.

### 2.3 Arduino IDE vides sagatavošana programmas koda ielādei mikrokontrollerī

Pirmām kārtām Arduino IDE ir nepieciešams pievienot ārējo mikrokontrollera kodolu (kodola nosaukums MiniCore). Tas ir nepieciešams, jo esošajā oriģinālajā kodolā nekorekti strādā WDT taimeris, kas neļaus mikrokontrollerim pareizi strādāt ar piedāvāto programmas kodu.

Lai pievienotu MiniCore kodolu Arduino IDE videi sekojiet sekojošām norādēm:

1. Atveriet Arduino IDE iestatījumus:
   - Dodieties uz `File` → `Preferences`
2. Pievienojiet MiniCore URL (Uniform Resource Locator):
   - Meklējiet lauku: "Additional Board Manager URLs" (Papildu plates pārvaldnieka URL)
   Ievietojiet šādu URL: `https://mcudude.github.io/MiniCore/package_MCUdude_MiniCore_index.json`

Ja tur jau ir citi URL, atdaliet tos ar komatu vai nospiediet uz pogas pa labi (maza ikoniņa ar sarakstu), lai pievienotu vairākas saites.

*Att. 2.1. Pievienotie URL Arduino IDE vidē*

## 3 MINICORE KODOLA IELĀDE MIKROKONTROLLERĪ

Tagad nepieciešams ielādēt pieejamo MiniCore kodolu pašā Arduino PRO mini mikrokontrollera platformā aizstājot ar to tā oriģinālo kodolu. Lai to paveiktu, ir nepieciešams izmantot ārējo programmatoru vai citu Arduino mikrokontrollera platformu, piemēram Arduino Nano. Zemāk seko piemērs tieši šim variantam.

Šajā gadījumā pirmām kārtām ir jāielādē programmas kods ArduinoISP no kodu piemēru saraksta (skat att. zemāk) iekš Arduino Nano, kas lai tas varētu turpmāk tikt izmantots kā ISP (In-System Programming) programmators.

*Att. 3.1. Arduino Nano mikrokontrollera platforma*

Un, lai ielādētu izvēlēto kodu ArduinoISP, ir jāveic pareizi iestatījumi komunikācijā starp Aduino IDE (datoru) un mikrokontrollera platformu Arduino Nano (skat. att. zemāk) sadaļā Tools.

*Att. 3.2. Arduino Nano mikrokontrolelra platforma*

Dodieties uz **Tools** → un izvēlieties:

1.  **Board:** Arduino Nano no apakšsadaļas Arduino AVR Boards
2.  **Processor:** ATmega328 (old bootloader) vai vienkārši ATmega328 (atkarībā no konkrētās platformas versijas)
3.  **Port:** to kuram pieslēgta mikrokontrollera platforma
4.  **Programmer:** AVRISP mkII.

Tagad var ielādēt šo programmas kodu nospiežot Arduino IDE vidē pogu `Upload`.

*Att. 3.3. Arduino Nano mikrokontrollera platforma*

Pēc veiksmīgas programmas koda ielādes, Arduino IDE apakšējā logā parādīsies uzraksts `Done Uploading`. Tas nozīmēs, ka programmas kods ir veiksmīgi ielādēts Arduino Nano platformā, un tā turpmāk var tikt izmantota programmatora lomā.

Tagad var pievērsties veicamajam pamatuzdevumam – MiniCore kodola ielādei Arduino PRO mini mikrokontrollera platformā.

Šim nolūkam jāizveido sekojoša slēguma shēma piemēram izmantojot maketēšanas platformas un maketēšanas vadus:

*Att. 3.4. Arduino Nano mikrokontrollera platforma*

Detalizēts apraksts atrodams šeit:
https://qdtutorial.blogspot.com/2015/12/how-to-program-arduino-pro-mini-using.html

Arduino IDE izvēlieties pareizo mikrokontrolleri un konfigurāciju, izmantojot pievienoto MiniCore kodolu:

1.  Dodieties uz `Tools` → `Board` → `MiniCore` un izvēlieties `ATmega328`
2.  Zem `Tools` izvēlieties arī šādus parametrus:
    *   **Board:** “ATmega328"
    *   **Clock:** 8 MHz Internal (tiks izmantots iekšējais takts ģenerators uz 8MHz)
    *   **BOD:** Brown-out detektora slieksnis BOD 2.7V
    *   **EEPROM:** “EEROM retained"
    *   **Compiler LTO:** “LTO Enabled"
    *   **Variant:** "328P/328PA"
    *   **Bootloader:** Yes (UART0)
    *   **Baud rate:** "Default"
    *   **Port:** to kuram pieslēgts programmators (programmējošā mikrokontrollera platforma)
3.  Turpat `Tools` sadaļā izvēlaties arī pareizo `Programmer` – ja izmantojat citu Arduino platformu, tad `Arduino as ISP`.
4.  Ierakstiet jauno kodolu/bootloader.
    *   Dodieties uz `Tools` → `Burn Bootloader`.

Veiksmīga `Bootloader`/kodola ielāde tiks apstiprināta ar uzrakstu `"Burning bootloader successful"`.

Turpmāk programmas kodu varēs ielādēt ar standartu `USB/TTL UART` programmatoru (slēguma shēma un programmas koda ielādes process norādīts instrukcijā zemāk).

## 4 SENSORA MODUĻA PROGRAMMAS KODA ATVĒRŠANA UN SAGATAVOŠANA IELĀDEI

Lai atvērtu sensora moduļa programmas kodu Arduino IDE vidē sekojiet zemāk redzamajām norādēm:

1.  Izpakojiet .zip failu jebkurā mapē (piemēram, uz darbvirsmas (desktop)), sensoru moduļu universālais kods ir pievienots arī šīs pamācības pielikumā.
2.  Atveriet Arduino IDE programmēšanas vidi.
3.  Izvēlieties: `File` → `Open` un atveriet `.ino` failu no izpakotās mapes.

Pēc tam, kad programmas kods ir atvērts Arduino IDE vidē, nepieciešams veikt modifikācijas tajā, atbilstoši sensora veidam, kurš tiks izmantots konkrētajā sensora modulī (piedāvātais programmas kods ir universāls priekš visiem paredzētajiem sensoru moduļu veidiem, un prasa tikai atsevišķu iestatījumu izmaiņu veikšanu tajā).

Šim nolūkam koda sākumā ir jāatrod sadaļa ar sensoru iestatījumiem, kas redzama zemāk:

```cpp
// *********************** SENSOR SETTINGS **********************************
22 char groupID[] = "$EC"; // EC(0...9) PH(10...19) TH(20...29)
// THCO2(30...39) SH(40...49) CV(50...59)
23 char sensID[] = "1"; // 0 1 2 3 .... 59
24 long sendPeriodMinutes = 2; // Datu sūtīšanas periods minūtēs
```

**22. koda rindā** tiek iestatīts izvēlētais sensora moduļa veids, kas jānorāda pēdiņās aiz $ simbola. Koda rindas komentārā (aiz //) norādīti visi iespējamie sensoru viedi, ko atbalsta programmas kods. Iekavās aiz katra sensoru veida norādīts nosacītais diapazons ar to kārtas numuriem numuru sistēmā, ko iestata nākamajā koda rindā nr. 23