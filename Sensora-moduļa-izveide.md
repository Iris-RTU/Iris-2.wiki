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
<img src="https://github.com/user-attachments/assets/4942ceda-4f2b-4ea9-a24f-691d6b04b540" />

*Att. 1.1. ISP programmators*

Līdzīgi, vēlākai mikrokontrollera programmēšanai, būs nepieciešams CP2102 USB/TTL adapteris vai cits saderīgs programmētājs.

<img src="https://github.com/user-attachments/assets/35c915e0-d8f0-40a1-b424-d4f1b8249a29" />

*Att. 1.2. CP2102 USB/TTL adapteris*

Radikomponentes ir iegādājamas vai nu Latvijas radiodetaļu veikalos vai nu ārzemju internet veikalos (Farnell, Mouser Electronics, Ebay, Aliexpress utml.)

### 1.1 PCB plate

Viens no sensoru moduļa elektriskās daļas pamat elementiem ir PCB (Printed Circuit Board) plate, kas tiek pasūtīta pie PCB ražotājiem. Labu cenu un piegādes termiņus piedāvā serviss jlcpcb.com (Ķīna), kur 5 sensora moduļa PCB plates ar piegādi var izmaksāt tikai dažus eur (piegādes laiks līdz dažām nedēļām).

Lai to paveiktu, ir jāizmanto instrukciju pielikumos atrodamais Gerber faila arhīvs .zip, pēc kura ražotājs izgatavos nepieciešamo PCB plati.

<img src="https://github.com/user-attachments/assets/c5cff445-174d-48af-8cec-817789850d57" />

*Att. 1.3. IRIS-2 sistēmas sensora moduļa PCB plate*

Sensoru moduļa izveide ir iespējama arī bez PCB plates, (savienojot visas radio komponentes savā starpā ar montāžas vadiem, vai uz salodējot tos uz speciālas maketplates (skat. att. zemāk)), tomēr tas nebūs tik parocīgi, it īpaši veidojot sensora moduli izmantojot radio komponentes SMD formfaktorā.

<img src="https://github.com/user-attachments/assets/7fdadcd7-a574-4175-bb13-f8da89d4e5a6" />

*Att. 1.4. Lodējamās maketplates piemērs*

### 1.2 Mikrokontrollera platforma Arduino PRO mini

Arduino PRO mini mikrokontrollera platformas pieejamas dažādās versijās no dažādiem ražotājiem.

Iegādei pieejamas divas pamatversijas:

1) 3.3V 8MHz versija;
2) 5V 16MHz versija.

Tās atšķiras savā starpā ar iebūvētā sprieguma stabilizatora izejas spriegumu (3.3V vai 5V) un ārējā takts ģeneratora darba frekvences (8MHz vai 16MHz). Izejot no tā, ka sprieguma stabilizators tiek atslēgts un netiek izmantots, bet arējā takts ģeneratora vietā tiek izmantots iekšējais (uz 8MHz), seko, ka šim projektam **derēs abas šīs versijas!**

**Ieteicams izmantot tieši šo oriģinālo platformas versiju**, jo tā ar vienu darbību ir viegli modificējama tās maksimāli energoefektīvam darba režīmam.

Izmantojot minēto oriģinālo platformas versiju (skat att. zemāk), tās maksimālai darbības energoefektivitātei ir nepieciešams pārliecināties, ka kontakts SJI ir brīvs (atlodēts).

<img src="https://github.com/user-attachments/assets/5739ad8b-c8c0-45a3-a4ca-945c2acda1a9" />

*Att. 1.5. Oriģinālā Arduino PRO mini mikrokontrollera platforma*

Tas atslēdz barošanas shēmas daļu (skat. att. zemāk) un indikācijas gaismas diodi no mikrokontrollera, tādējādi barojot mikrokontrolleri caur Vcc kontaktu mikrokontrollera dziļā miega režīmā tiek iegūta maksimālā visas mikrokontrollera platformas shēmas darbības energoefektivitāte bez liekiem patērētājiem.

<img src="https://github.com/user-attachments/assets/be8cf183-ab86-45d1-a80c-436fd7b4b1f5" />

*Att. 1.6. Oriģinālās Arduino PRO mini mikrokontrollera platformas elektriskā shēma*

Neoriģinālajās platformās tāds kontakts var nebūt izveidots, tad ir nepieciešams veikt **divas** sekojošas darbības (skat. att. zemāk):

a) Atlodēt barošanas indikācijas gaismas diodi vai tās rezistoru, pārtraucot gaismas diodes barošanas ķēdi;
b) Atlodēt visu sprieguma stabilizatora mikroshēmu, vai kā minimums tās izejas kontaktu.

<img src="https://github.com/user-attachments/assets/1d658a9e-c0f9-4e61-a996-94d7cc5fadce" />

*Att. 1.7. Neoriģinālās Arduino PRO mini mikrokontrollera platformas versija*

Uzreiz der piezīmēt, ka programmas kodola ielādēšanu mikrokontrollerī (kas aprakstīts zemāk) nepieciešams veikt **PIRMS** mikrokontrollera platformās ielodēšanas PCB platē.

### 1.3 Radio modulis HC-12 SI4438/4463

Gatavojot sensora moduļa elementus montāžai, radio modulim *HC-12 SI4438/4463* ir nepieciešams pieslēgt antenu. Antenas lomu var pildīt vai nu komplektā nākošās uztītā antena (att. 1.8.) (kas nav tik efektīva), vai nu vienkāršākajā gadījumā tas var būt **173mm** garš tieva vada gabals (att. 1.9.), kuram **maksimālai efektīvai** datu raidīšanai un iztveršanai ir jābūt iztaisnotā stāvoklī (ārpus sensora moduļa korpusa, vai tā iekšienē (ja tas nav metāla), ja ļauj korpusa izmēri). Pieļaujas arī, ka šis antenas vads nav taisns, bet tad maksimālais datu pārraides attālums samazināsies.

<img src="https://github.com/user-attachments/assets/40bc118d-ea82-4053-a42c-af810d6218b5" />

*Att. 1.8. HC-12 radio modulis ar uztīto antenu*

<img src="https://github.com/user-attachments/assets/6c044497-cff8-4d7d-a836-c79c5d81839c" />

*Att. 1.9. HC-12 radiomodulis ar vada antenu gatavā sensora moduļa PCB platē*

Tāpat kopā ar šo moduli var tikt izmantota arī ārējā antena (skat. att. zemāk), izmantojot SMA-to-IPEX pāreju, taču veicot tās izvēli jāseko līdzi tam lai tā atbilst HC-12 radiomoduļa raidīšanas frekvencei (433MHz) un jaudai.

<img src="https://github.com/user-attachments/assets/97ce9fe9-6f31-4360-9254-eebbf31ccf93" />

*Att. 1.10. HC-12 radiomodulis ar ārējo antenu*

### 1.4 Sensoru moduļa korpuss 118*78*24(33)mm ABS

Norādītais korpuss ir viens no kompaktākajiem variantiem, ko ar izmantot dotā sensora moduļa izstrādei. Iespējams izmantot arī citus korpusus, galvenais nodrošinot visu komponenšu izvietošanu un pēc iespējas labāku gaisa cirkulāciju ap sensoru (ja tas ir saistīts ar gaisa parametru mērīšanu), lai nodrošinātu pēc iespējas precīzākus mērījumus. Šim nolūkam arī norādītajam korpusam jāveic perforācija sensora tuvumā, nodrošinot svaiga gaisa cirkulāciju.

<img src="https://github.com/user-attachments/assets/e288a38d-b74f-4a5a-84f3-e8640355af97" />
<img src="https://github.com/user-attachments/assets/2bcdf65c-ef35-4bbf-9465-3d63e66f7932" />

*Att. 1.11. Sensoru moduļa korpusa variants*

Detaļu izvietojuma piemērs ar TH sensoru redzams zemāk redzamajā attēlā.

<img src="https://github.com/user-attachments/assets/629b2271-b309-413e-9a9c-9fbcdf707ac0" />

*Att. 1.12. Gatava TH sensoru moduļa piemērs*

### 1.5 Akumulatoru baterijas

Par barošanas elementu dotajā sensoru modulī paredzēts izmantot litija jonu akumulatoru baterijas ar nominālo spriegumu 3.7V (3-4.2V). Piedāvātajā korpusā iespējams uzstādīt 1-2 akumulatoru baterijas populārajā formfaktorā 18650 (skat. att. zemāk).

<img src="https://github.com/user-attachments/assets/29a3346b-f724-4c5b-9268-43c97b331bcd" />
<img src="https://github.com/user-attachments/assets/15abf37d-3f97-4eac-87eb-e8963bd41aa7" />
<img src="https://github.com/user-attachments/assets/02457d5d-a8b2-4197-93b7-cd5109652530" />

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

<img src="https://github.com/user-attachments/assets/295f3172-0cd5-498d-b771-91af6097c0f1" />

*Att. 2.1. Pievienotie URL Arduino IDE vidē*

## 3 MINICORE KODOLA IELĀDE MIKROKONTROLLERĪ

Tagad nepieciešams ielādēt pieejamo MiniCore kodolu pašā Arduino PRO mini mikrokontrollera platformā aizstājot ar to tā oriģinālo kodolu. Lai to paveiktu, ir nepieciešams izmantot ārējo programmatoru vai citu Arduino mikrokontrollera platformu, piemēram Arduino Nano. Zemāk seko piemērs tieši šim variantam.

Šajā gadījumā pirmām kārtām ir jāielādē programmas kods ArduinoISP no kodu piemēru saraksta (skat att. zemāk) iekš Arduino Nano, kas lai tas varētu turpmāk tikt izmantots kā ISP (In-System Programming) programmators.

<img src="https://github.com/user-attachments/assets/fb87744e-4af5-4bd1-af95-7cee331d84ab" />

*Att. 3.1. Arduino Nano mikrokontrollera platforma*

Un, lai ielādētu izvēlēto kodu ArduinoISP, ir jāveic pareizi iestatījumi komunikācijā starp Aduino IDE (datoru) un mikrokontrollera platformu Arduino Nano (skat. att. zemāk) sadaļā Tools.

<img src="https://github.com/user-attachments/assets/0acc66c8-301d-4fd5-89ba-93022b3639d0" />

*Att. 3.2. Arduino Nano mikrokontrolelra platforma*

Dodieties uz **Tools** → un izvēlieties:

1.  **Board:** Arduino Nano no apakšsadaļas Arduino AVR Boards
2.  **Processor:** ATmega328 (old bootloader) vai vienkārši ATmega328 (atkarībā no konkrētās platformas versijas)
3.  **Port:** to kuram pieslēgta mikrokontrollera platforma
4.  **Programmer:** AVRISP mkII.

Tagad var ielādēt šo programmas kodu nospiežot Arduino IDE vidē pogu `Upload`.

<img src="https://github.com/user-attachments/assets/d1b217cd-8db1-4161-bbb6-421ff1a8568d" />

*Att. 3.3. Arduino Nano mikrokontrollera platforma*

Pēc veiksmīgas programmas koda ielādes, Arduino IDE apakšējā logā parādīsies uzraksts `Done Uploading`. Tas nozīmēs, ka programmas kods ir veiksmīgi ielādēts Arduino Nano platformā, un tā turpmāk var tikt izmantota programmatora lomā.

Tagad var pievērsties veicamajam pamatuzdevumam – MiniCore kodola ielādei Arduino PRO mini mikrokontrollera platformā.

Šim nolūkam jāizveido sekojoša slēguma shēma piemēram izmantojot maketēšanas platformas un maketēšanas vadus:

<img src="https://github.com/user-attachments/assets/f6359dad-1556-4c8a-9cfe-b0314cad3c08" />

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

**22. koda rindā** tiek iestatīts izvēlētais sensora moduļa veids, kas jānorāda pēdiņās aiz $ simbola. Koda rindas komentārā (aiz //) norādīti visi iespējamie sensoru viedi, ko atbalsta programmas kods. Iekavās aiz katra sensoru veida norādīts nosacītais diapazons ar to kārtas numuriem numuru sistēmā, ko iestata nākamajā koda rindā nr. 23:

*   EC(0...9) - laistīšanas sastāva elektrovadītspējas sensors;
*   PH(10...19) - laistīšanassastāva PH sensors;
*   ΤΗ (20...29) - gaisa temperatūras un mitruma sensors;
*   THCO2 (30...39) - gaisa temperatūras, mitruma un CO2 sensors ;
*   SH(40...49) - augsnes mitruma sensors;
*   CV(50...59) - kaitēkļu datorredzes sensors (šis sensora veids darbojas uz citas platformas bāzes)

**23. koda rindā** tiek iestatīts sensora moduļa individuālais identifikācijas numurs. Tā diapazons ir no 0 līdz 59. Ieteicamais diapazons katrai sensoru grupai ir norādīts iepriekš, taču tas netraucē izveidot nepieciešamības gadījumā arī visus 60 sensorus piemēram TH tipa piešķirot tiem ID no 0 līdz 59. Galvenais ir uzmanīgi sekot tam, lai katram atsevišķam sensora modulim ir savs individuāls identifikācijas numurs.

**24. koda rindā** tiek iestatīts datu sūtīšanas periods, kur minimālā vērtība ir 1 min. Jāatceras, ka jo lielāks ir šis periods, jo ilgāk sensora modulis spēs darboties no vienas akumulatoru baterijas uzlādes.

## 5 SLĒGUMA SHĒMAS SAGATAVOŠANA SENSORA MODUĻA PROGRAMMAS KODA IELĀDEI MIKROKONTROLLERĪ

### 5.1 Nepieciešamais aprīkojums un tā slēguma shēma

#### 5.1.1 Nepieciešamais aprīkojums

Lai veiktu programmnodrošinājuma instalēšanu mikrokontrollera platformā, pēc tam kad tā tikusi sagatavota darbam (tajā tika ielādēts MiniCore kodols) turpmāk būs nepieciešams sekojošs aprīkojums:

*   Dators ar Windows, macOS vai Linux
*   Arduino Pro Mini (derēs gan 3.3V gan 5V versija).
<img src="https://github.com/user-attachments/assets/d6251567-4bc6-4604-b133-e4eba7c9758e" />

    *Att. 5.1. Arduino PRO mini mikrokontrollera platforma*
*   CP2102 USB/TTL adapteris vai cits saderīgs programmētājs
<img src="https://github.com/user-attachments/assets/a1469314-eee3-4669-8029-ee79366f961e" />

    *Att. 5.2. CP2102 USB/TTL adapteris*
*   4-5 savienojošie maketēšanas vadi (Dupont vai līdzīgi)
<img src="https://github.com/user-attachments/assets/f4074726-5e48-43f0-a9b0-95795d069c4d" />

    *Att. 5.3. Dupont maķetēšanas vadi*

## 6 PROGRAMMAS KODA IELĀDE MIKROKONTROLLERA PLATFORMĀ ARDUINO PRO MINI

Tagad, kad nepieciešamais kodols jau ir ielādēts izvēlētajā Arduino PRO mini mikrokontrollerī, programmas kods ir sakonfigurēts atbilstoši konkrētajam sensoru modulim, ir iespēja kompilēt un lejuplādēt programmas kodu ar MiniCore kodola palīdzību.

### 6.1 Aprīkojuma saslēgšana

Arduino Pro Mini un CP2102 USB/TTL adaptera savienošana notiek atbilstoši zemāk redzamajai tabulai. Pievērsiet uzmanību, ka RX(datu saņemšana) un TX(datu nosūtīšana) kontaktu savienošana abiem moduļiem notiek apgriezti RX->TX un TX->RX.

**Tabula 2: Arduino Pro Mini un CP2102 USB/TTL adaptera savienošana**

| CP2102 | Arduino Pro Mini |
| :--- | :--- |
| GND | GND |
| VCC | VCC (3.3V vai 5V) |
| TXD | RX |
| RXD | TX |
| DTR (ja pieejams) | RST |

CP2102 USB/TTL adapteris pie datora tiek pieslēgts izmantojot USB spraudņa savienojumu. Rezultātā tiek iegūta zemāk redzamā shēma.

<img src="https://github.com/user-attachments/assets/29802b67-020a-471e-a0a0-fe57655c6ed8" />

*Att. 6.1. Arduino Pro Mini un CP2102 USB/TTL adaptera savienošanas shēma*

Ja uz programmas koda ielādes brīdi nav pieejami citi barošanas avoti, mikrokontrolleris Arduino Pro mini un tam pieslēgtā perifērija (sensori) var tikt baroti šajā gadījumā no 3.3V vai 5V CP2102 USB/TTL adaptera kontakta, ja vien mikrokontrollera platformai **nav** pieslēgts **cits atšķirīga sprieguma barošanas avots (piemēram baterija)!**

Ja cits barošanas avots (piemēram baterija) ir pieslēgts, tad pirms tam bateriju vai nu ir jāatslēdz no mikrokontrollera Vcc kontakta, vai nu lādējot iekša programmas kodu mikrokontrolleris Arduino Pro mini un tam pieslēgtā perifērija (sensori) var tikt baroti no šīs baterijas, tad VCC kontakti CP2102 USB/TTL adapterim un mikrokontrollerim savā starpā **netiek savienoti**, tiek savienoti **tikai** kontakti:

*   RX->TX,
*   TX-RX,
*   GND-GND,
*   DTR-RST.

<img src="https://github.com/user-attachments/assets/71c00aa1-509b-4770-9eaf-b7f178415a04" />

*Att. 6.2. Arduino Pro Mini un CP2102 USB/TTL adaptera savienošanas shēma ar ārējo MK platformas barošanu*

### 6.2 Programmas koda ielāde

Lai rastos iespēja izveidot veiksmīgu komunikāciju starp jūsu datoru un mikrokontrolleri, ir jāveic atbilstoši iestatījumi Arduino IDE programmatūrā. Šim nolūkam:

1.  Dodieties uz `Tools` → `Board` → `MiniCore` un izvēlieties `ATmega328`
2.  Zem `Tools` izvēlieties arī šādus parametrus:
    *   **Board:** “ATmega328”
    *   **Clock:** 8 MHz Internal (šis iestatījums ļaus mikrokontrollerim korekti darboties arī pie pazeminātā baterijas sprieguma)
    *   **BOD:** Brown-out detektora slieksnis BOD 2.7V
    *   **EEPROM:** “EEROM retained”
    *   **Compiler LTO:** “LTO Enabled”
    *   **Variant:** “328P/328PA”
    *   **Bootloader:** Yes (UART0)
    *   **Baud rate:** “Default”
    *   **Port:** to kuram pieslēgts programmators (programmējošā mikrokontrollera platforma). Izvēlieties COM portu, kas parādījies, pieslēdzot CP2102 USB/TTL adapteri. \*Pārbaudīt var: `Device Manager` → `Ports (COM & LPT)` Windows sistēmā), vat apskatīties kādi porti ir aizņemti prims adaptera pieslēgšanas, un kādi pēc. Ports kas parādīsies pieejams izvēlei pēc adaptera pieslēgšanas arī būs īstais.
3.  Turpat `Tools` sadaļā izvēlēties arī pareizo programmatora veidu, šoreiz – `Programmer` → `AVRISP mkII` (ja programmas koda ierakstīšanai mikrokontrollera platformā izmantosiet iepriekšminēto CP2102 USB/TTL adapteri).
4.  Ielādējiet programmas kodu. Ja izmantojamajam CP2102 USB/TTL adapterim nav DTR kontakts, tad ielādējot programmas kodu mikrokontrollera pārstartēšana vajadzīgajā brīdī ir jāveic manuāli, nospiežot restarta (reset) pogu uz tā. Tas ir jāizdara precīzi momentā, kad tiek pabeigta programmas koda kompilēšana un īsi pirms programmas koda ielādes sākuma mikrokontrollerī. Šim procesam var sekot līdzi Arduino IDE informācijas izvades konsolē.

Pēc veiksmīgas programmas koda ielādes Arduino IDE vides interfeisa dialoga logā parādīsies paziņojums *Done uploading*, kas nozīmēs to, ka programmas kods ir veiksmīgi ielādēts mikrokontrollerī un tas ir gatavs darbam.

## 7 SENSORI UN TO PIESLĒGŠANAS SHĒMAS

Sensors ir viens no pamatelementiem sensora modulī, no tā izvēles, pieslēguma un fiziskā izvietojuma būs atkarīgs tas, cik precīzi dati par mērāmo parametru tiks iegūti.

IRIS-2 sistēmā tiek piedāvāti 6 sensoru moduļu pamatveidi:

a) TH - gaisa temperatūras un gaisa mitruma sensors (tiek izmantots modulis SHT31);
b) THCO2 – gaisa temperatūras, gaisa mitruma un CO2 sensors (tiek izmantots modulis SCD30 vai SCD40);
c) EC – laistīšanas sastāva elektrovadītspējas sensors;
d) PH – laistīšanas sastāva PH sensors;
e) SH – augsnes mitruma sensors;
f) CV – kaitēkļu fiksācijas datorredzes sensors (šis sensors tiek realizēts atsevišķi uz vienplates datora un videokameras bāzes, tā izstrādes process tiks aprakstīts atsevišķā sadaļā).

Atkarībā no izvēlētā sensora veida, datu apmaiņai ar to tiek izmantots kāds no uz PCB plates sagatavotajiem datu apmaiņas interfeisiem.

Tā piemēram TH, THCO2 un SH sensoru pieslēgums datu apmaiņai notiek izmantojot I2C interfeisu. Elektriskā pieslēguma shēma izskatās sekojoši:

<img src="https://github.com/user-attachments/assets/d3da8b75-a072-46ba-b4ba-c50d2bc180f2" />

*Att. 7.1. TH, THCO2 un SH sensoru pieslēguma shēma*

PH sensors ir analogais sensors, tāpēc datu nolasīšanai tiek izmantota mikrokontrollera analogā ieeja A1 (skat. zemāk redzamo shēmu).

<img src="https://github.com/user-attachments/assets/e96bb34e-56c7-4d19-9fff-f1881cd8671d" />

*Att. 7.2. PH sensoru pieslēguma shēma*

EC sensora datu apmaiņa notiek izmantojot UART datu apmaiņas interfeisu, tāpēc tā pieslēgšanai tiek izmantoti PCB plates kontakti RX2, TX2 (skat. shēmu zemāk).

<img src="https://github.com/user-attachments/assets/fd8328e7-bf79-4e74-8e61-3d0c01b46c7c" />

*Att. 7.3. EC sensoru pieslēguma shēma*

Tādā veidā, atkarībā no izvēlētā sensoru moduļa, jāizmanto pieslēgums pēc vienas no iepriekš piedāvātajām pieslēguma shēmām.

## 8 SENSORA MODUĻA PALAIŠANA EKSPLUATĀCIJĀ

Pēc veiksmīgas programmas koda ielādes mikrokontrollera platformā un PCB plates izstrādes un komponenšu salodēšanu uz tās, pievienojot tai izvēlēto sensora moduli, var tikt pilnvērtīgi pabeigta sensora moduļa izstrāde.

Mikrokontrollera platforma Arduino PRO mini ir jāuzstāda PCB platē tai paredzētajā vietā (foto).
Jāpieslēdz barošana shēmai, iespraužot savienojumu.
Jāuzstāda sensors monitoringa vietā, tādā attālumā no vadības centra moduļa, kurā tiek veiksmīgi nodrošināta radiosakaru kanāla darbība (atkarībā no ārējiem apstākļiem un vides (metāla konstrukcijas, biezas dzelzsbetona sienas utml.) šis attālums var svārstīties no 20 līdz 500m).
Kā tikko sensora modulim tiks pieslēgta barošana, tas ar programmas kodā noradīto periodu sāks raidīt datus ar veiktajiem mērījumiem, iekļaujot savu individuālo ID un akumulatoru baterijas spriegumu.

Raidāmo datu pakete satur informāciju arī par baterijas uzlādes līmeni. Kad šis līmenis tuvosies 3.0V atzīmei, būtu jāieplāno akumulatoru baterijas uzlāde.

Šim nolūkam ir jāveic sekojošas darbības:

1) Jāatver sensora korpuss;
2) Jānoņem džamperi (Jumper), lai atslēgtu barošanu mikrokontrollera platformai un pārējiem sensora moduļa elementiem, lai netiktu veikta nekorektu datu sūtīšana, kamēr notiek sensoru moduļa uzlāde, kas iespējams tikt veikta kādā citā lokācijā;
3) Jānoņem sensoru moduļa korpusa sānu vāks, kas atvērs pieeju uzlādes konektori Type-C formfaktorā (vai tam, kas tika izvēlēts pasūtot TC4056A moduli, kas atbild par akumulatoru baterijas uzlādes, un izlādes līmeņa kontroli);
4) Jāpieslēdz jebkurš telefona lādētājs, kas nodrošina izejas strāvu 2A un spriegumu 5V.
5) Uzlādes laikā uz moduļa TC4056A degs sarkanā gaismas diode, bet kad uzlādes process tiks pabeigts iedegsies zilas krāsas gaismas diode.
6) Pabeidzot sensora moduļa uzlādi, jāatslēdz lādētājs, jāpievieno atpakaļ džamperi, jāsaliek korpuss un jāuzstāda sensora modulis atpakaļ tam paredzētajā monitoringa vietā.

---

## 1. Pielikums

### Sensoru moduļu universālais programmas kods

```cpp
#include <avr/eeprom.h>
#include <avr/wdt.h>
#include <GyverPower.h>

#include <SoftwareSerial.h>
#include <Wire.h>

#include "SparkFun_SCD30_Arduino_Library.h" //Click here to get the library:
//http://librarymanager/All#SparkFun_SCD30
SCD30 airSensor;

#include "Adafruit_SHT31.h"
bool enableHeater = false;
uint8_t loopCnt = 0;
Adafruit_SHT31 sht31 = Adafruit_SHT31();

SoftwareSerial radio(3, 2); // RX, TX

#include "FDC2214.h"
FDC2214 capsense(FDC2214_I2C_ADDR_0); // Use FDC2214_I2C_ADDR_1

// ************************ SENSOR SETTINGS *******************************
char groupID[] = "$SH";      // EC(0...9) PH(10...19) TH(20...29) THCO2(30...39)
// SH(40...49) CV(50...59) TEST
char sensID[] = "40";       // 0 1 2 3 .... 59
long sendPeriodMinutes = 1;

float temp = 20;
float hum = 50;
float co2 = 400;
float co2read;
float voltage;
float f_ec;

const int radioSetPin = 4;
const int voltagePin = 5;
const int sensorPowerPin = 8;
const int radioPowerPin = 7;
const int voltageReadPin = A0;
const int analogSensorPin = A1;

char sendData[31] = "";
char pData[10] = "";

long targetSecond;
long epochSeconds;
long epochMilliseconds;
long extraSleepTime;
long sleepCorrection;

uint32_t sleepTime = 60000;

unsigned long tmr;
unsigned long tmr2;
unsigned long tmr3;
unsigned long tmr4;
unsigned long tmr5;

boolean answRec = false;
boolean dataReady = false;
unsigned long extraDelay;
int sensIDint;
byte counterr = 4;

//********************** PH ************
// #define USE_PULSE_OUT

#ifdef USE_PULSE_OUT
#include "ph_iso_surveyor.h"
Surveyor_pH_Isolated pH = Surveyor_pH_Isolated(A0);
#else
#include "ph_surveyor.h"
Surveyor_pH pH = Surveyor_pH(analogSensorPin);
#endif

int volt_avg_len = 1000;

// *********************** EC *******************
#define rx2 11
#define tx2 10
SoftwareSerial myserial(rx2, tx2);
String sensorstring = "";
boolean sensor_string_complete = false;

// *********************** SH *******************
#define CHAN_COUNT 1
float cap_min;
float cap_max;
bool calibration;
float capacitance;
int moisture;

void setup() {
  power.setSleepMode(POWERDOWN_SLEEP); // sūta neprecīzi (+ 5-6s), tērē 20-30uA
  // power.setSleepMode(POWERSAVE_SLEEP); // sūta neprecīzi (+ 5-6s), tērē 0.9mA
  //power.autoCalibrate();
  // power.setSleepMode(STANDBY_SLEEP); // sūta precīzi, tērē 0.8mA
  power.calibrate(power.getMaxTimeout());
  // power.setSleepMode(STANDBY_SLEEP);
  // power.setSleepMode(POWERDOWN_SLEEP);
  // // power.setSleepResolution(SLEEP_512MS);
  power.setSleepResolution(SLEEP_16MS);

  sensIDint = atoi(sensID);
  targetSecond = sensIDint;

  Serial.begin(250000);
  //power.setSleepMode(POWERDOWN_SLEEP);
  //int timeout = power.getMaxTimeout();
  //Serial.println(timeout);
  //power.calibrate(timeout);

  analogReference(INTERNAL);
  radio.begin(9600);
  radio.setTimeout(100);

  pinMode(sensorPowerPin, OUTPUT);
  digitalWrite(sensorPowerPin, LOW);
  pinMode(13, OUTPUT);
  pinMode(radioSetPin, OUTPUT);
  digitalWrite(radioSetPin, HIGH);
  pinMode(voltagePin, OUTPUT);
  pinMode(radioPowerPin, OUTPUT);
  pinMode(voltageReadPin, INPUT);

  delay(2000); // sensor restart after MC restart
  digitalWrite(sensorPowerPin, HIGH);
  delay(1000);
  Wire.begin();

  // ******** SCD30 ***********
  if (strcmp(groupID, "$THCO2") == 0) {
    Serial.println("SCD30 test");
    delay(4000);
    if (airSensor.begin() == false)
    {
      Serial.println("Air sensor not detected. Please check wiring. Freezing...");
      while (1);
    }
  }

  // ******** SHT31 ***********
  if (strcmp(groupID, "$TH") == 0) {
    delay(100);
    Serial.println("SHT31 test");
    if (!sht31.begin(0x44)) { // Set to 0x45 for alternate i2c addr
      Serial.println("Couldn't find SHT31");
      while (1) delay(1);
    }
    Serial.print("Heater Enabled State: ");
    if (sht31.isHeaterEnabled())
      Serial.println("ENABLED");
    else
      Serial.println("DISABLED");
  }

  // ******** Analog PH ***********
  if (strcmp(groupID, "$PH") == 0) {
    if (pH.begin()) {
      Serial.println("Loaded EEPROM");
    }
  }

  // ******** EC ***********
  if (strcmp(groupID, "$EC") == 0) {
    Serial.println("EC test");
    myserial.begin(9600); //set baud rate for the software serial port to 9600
    sensorstring.reserve(30); //set aside some bytes for receiving data from Atlas Scientific product
    myserial.print("L,0"); //Lai izsledz
    myserial.print('\r'); //diodi
    delay(500);
    digitalWrite(sensorPowerPin, LOW);
    delay(100);
  }

  // ******** SH ***********
  if (strcmp(groupID, "$SH") == 0) {
    Serial.println("Starting SH sensor");
    calibration = 1;
    bool capok = capsense.begin(0xF, 0x6, 0x5, true); //setup all four channels, autoscan with 4 channels, deglitch at 10MHz, internal oscillator
    Serial.println("SH sensor Started");
  }

  // ******** RADIO SETTINGS ************
  digitalWrite(radioPowerPin, HIGH);
  radio.listen();
  delay(500);
  digitalWrite(radioSetPin, LOW);
  Serial.println("Radio Settings:");
  delay(500);
  radio.print("AT+C100");
  delay(100);
  radio.print("AT+P8");
  delay(100);
  radio.print("AT+RX");
  delay(100);
  // while (radio.available() == 0) {
  // delay(100);
  // Serial.println("waiting radiomodule...");
  // }
  Serial.println(radio.readString());
  delay(100);
  digitalWrite(radioSetPin, HIGH);
  delay(100);
  digitalWrite(radioPowerPin, LOW);

  // ***** TEST data sending
  // strcat(sendData, groupID);
  // strcat(sendData, "/");
  // strcat(sendData, sensID);
  //
  // strcat(sendData, "/00/");
  // itoa(strlen(sendData) + 2, pData, DEC); // CRC datu paketei
  // strcat(sendData, pData);
  // // Serial.println(strlen(sendData)); // CRC datu paketei ar pašu CRC
  // strcat(sendData, ";");
}

void loop() {
  // Serial.println("Wake!");
  if (millis() - tmr5 > sendPeriodMinutes * 60 * 1000 * 3) { // ja atbildes no RPi nav ilgāk par 3 sūtīšanas periodiem/mēģinājumiem, taisam restartu
    wdt_enable(WDTO_15MS);
    delay(500);
  }

  if (millis() > 20000) { // pēc sensora palaišanas nedaudz nogaidām rādījumu stabilizēšanos
    tmr3 = millis(); // fiksēsim laiku, ko konkrētais sensors patērē mērīšaanai un datu nosūtīšanai, lai atņemtu no
    //if (dataReady == true) {
    digitalWrite(radioPowerPin, HIGH);
    // Serial.println("");
    // Serial.println("WakeUp");
    delay(250);
    while (radio.available()) radio.read(); // laicīgi iztīra UART buferi
    radio.write(sendData);
    tmr = millis();
    Serial.print("Send data: ");
    Serial.println(sendData);

    //Serial.println("Start Waiting Answer");
    while (millis() - tmr < 1000 && answRec == false) {
      if (radio.available()) {
        tmr2 = millis();
        delay(20);
        String receivedData = radio.readStringUntil('\n'); // Nolasām datus līdz '\n'
        // Serial.print("Ans.received: ");
        // Serial.println(receivedData);
        int firstCommaIndex = receivedData.indexOf(','); // Meklējam pirmo komatu, lai sadalītu datu
        if (firstCommaIndex != -1) {
          String recSensIDstr = receivedData.substring(0, firstCommaIndex); // Izdalām pirmo daļu kā sensora ID
          int recSensID = recSensIDstr.toInt();
          if (recSensID == sensIDint) { // Salīdzinām ar mūsu sensora ID
            answRec = true;
            tmr5 = millis();
            String remainingData = receivedData.substring(firstCommaIndex + 1); // Ja sensora ID sakrīt, turpinām ar pārējām daļām
            int secondCommaIndex = remainingData.indexOf(','); // Meklējam otro komatu, lai sadalītu sekundes un milisekundes
            if (secondCommaIndex != -1) {
              String secondsPart = remainingData.substring(0, secondCommaIndex); // Izdalām sekunžu un milisekunžu daļas
              String millisPart = remainingData.substring(secondCommaIndex + 1);
              // Pārvēršam uz skaitļiem
              epochSeconds = strtoul(secondsPart.c_str(), NULL, 10); // Izmantojam strtoul
              epochMilliseconds = millisPart.toInt(); // Milisekundēm int pietiek
              // Parādām rezultātu
              // Serial.print("Answer is: RecSensor ID: ");
              // Serial.print(recSensID);
              // Serial.print(" Epoch Seconds: ");
              // Serial.print(epochSeconds);
              // Serial.print(" Epoch Milliseconds: ");
              // Serial.println(epochMilliseconds);
            }
            // kkur šei būtu jārēķina koriģētais sleepDelay laiks un pie else jāpieņem defaultais sūtīšanas perioda laiks - neliela korekcija apstrādei
          } else {
            // Ja sensora ID nesakrīt, iztīram buferi un ignorējam ziņojumu
            Serial.println("Sensor ID mismatch. Flushing buffer...");
            while (radio.available()) { // Iztiram buferi, lasot visus datus no tā, līdz tas ir tukšs
              radio.read(); // Lasām nevajadzīgos datus no bufera
            }
          }
        }
      }
    }
    digitalWrite(radioPowerPin, LOW); // izsledzam radiomoduli
    //}
    if (answRec != true) Serial.println("No answer from Master");

    // ***************************************************
    // *********************************** SENSORS reading
    // ***************************************************
    memset(sendData, 0, sizeof(sendData)); // Visu masīvu piepilda ar nullēm
    memset(pData, 0, sizeof(pData));

    // ********************** VOLTAGE reading
    digitalWrite(voltagePin, HIGH);
    delay(10);
    voltage = analogRead(voltageReadPin);
    digitalWrite(voltagePin, LOW);
    voltage = 1.1 * 43 / 10.1 * voltage / 1023; // Uref * R1 / R2 * ADC / 1023 33K vs 10K
    Serial.print("V:");
    Serial.println(voltage);

    // ********************** THCO2 (SCD30)
    if (strcmp(groupID, "$THCO2") == 0) {
      wdt_enable(WDTO_8S); // sākam čekot uzkaršanos
      digitalWrite(sensorPowerPin, HIGH);
      pinMode(SDA, OUTPUT);
      pinMode(SCL, OUTPUT);
      digitalWrite(SDA, HIGH);
      digitalWrite(SCL, HIGH);
      Wire.begin(); // Sāk I2C komunikāciju no jauna
      // Serial.println("Sensor starting");
      while (airSensor.begin() != true) {
        // Serial.print(".");
        delay(1);
      }
      // Serial.println("");
      //airSensor.begin();
      counterr++;
      if (counterr > 2) {
        delay(6000);
        counterr = 0;
      }
      //airSensor.beginMeasuring();
      // Serial.println("Make measurments");
      while (airSensor.dataAvailable() != true) {
        // Serial.print(".");
        delay(10);
      }
      // Serial.println("");
      //Serial.println("Save data");
      // if (airSensor.dataAvailable()) {
      co2read = airSensor.getCO2();
      if (counterr == 0) co2 = co2read;
      temp = airSensor.getTemperature();
      hum = airSensor.getHumidity();
      Wire.end(); // Atspējo I2C
      pinMode(SDA, INPUT);
      pinMode(SCL, INPUT);
      digitalWrite(sensorPowerPin, LOW);
      wdt_disable(); // beidzam čekot uzkaršanos
      Serial.print("C:");
      Serial.print(counterr);
      Serial.print(" T:");
      Serial.print(temp);
      Serial.print(" H:");
      Serial.print(hum);
      Serial.print(" CO2:");
      Serial.print(co2);
      Serial.print(" CO2read:");
      Serial.println(co2read);
      strcat(sendData, groupID);
      strcat(sendData, "/");
      strcat(sendData, sensID);
      strcat(sendData, "/");
      itoa(int(temp * 100), pData, DEC);
      strcat(sendData, pData);
      strcat(sendData, "/");
      itoa(int(hum * 100), pData, DEC);
      strcat(sendData, pData);
      strcat(sendData, "/");
      itoa(int(co2), pData, DEC);
      strcat(sendData, pData);
      strcat(sendData, "/");
      itoa(int(voltage * 100), pData, DEC);
      strcat(sendData, pData);
      strcat(sendData, "/");
      itoa(strlen(sendData) + 2, pData, DEC); // CRC datu paketei
      strcat(sendData, pData);
      // Serial.println(strlen(sendData)); // CRC datu paketei ar pašu CRC
      strcat(sendData, ";");
      dataReady = true;
    }

    // ********************** TH (SHT31)
    if (strcmp(groupID, "$TH") == 0) {
      wdt_enable(WDTO_8S);
      digitalWrite(sensorPowerPin, HIGH);
      delay(10);
      pinMode(SDA, OUTPUT);
      pinMode(SCL, OUTPUT);
      digitalWrite(SDA, HIGH);
      digitalWrite(SCL, HIGH);
      Wire.begin(); // Sāk I2C komunikāciju no jauna
      temp = sht31.readTemperature();
      hum = sht31.readHumidity();
      Wire.end(); // Atspējo I2C
      pinMode(SDA, INPUT);
      pinMode(SCL, INPUT);
      digitalWrite(sensorPowerPin, LOW);
      wdt_disable();
      delay(100);
      strcat(sendData, groupID);
      strcat(sendData, "/");
      strcat(sendData, sensID);
      strcat(sendData, "/");
      itoa(int(temp * 100), pData, DEC);
      strcat(sendData, pData);
      strcat(sendData, "/");
      itoa(int(hum * 100), pData, DEC);
      strcat(sendData, pData);
      strcat(sendData, "/");
      itoa(int(voltage * 100), pData, DEC);
      strcat(sendData, pData);
      strcat(sendData, "/");
      itoa(strlen(sendData) + 2, pData, DEC); // CRC datu paketei
      strcat(sendData, pData);
      // Serial.println(strlen(sendData)); // CRC datu paketei ar pašu CRC
      strcat(sendData, ";");
      dataReady = true;
    }

    //********************** EC(......)
    if (strcmp(groupID, "$EC") == 0) {
      wdt_enable(WDTO_8S);
      digitalWrite(sensorPowerPin, HIGH);
      delay(2500);
      myserial.listen();
      delay(10);
      // Serial.println("EC start");
      myserial.print("R"); //manuali definets, lai sataisa
      myserial.print('\r'); //single reading
      Serial.println("Call sensor");
      // while (myserial.available() == 0) {
      // Serial.print(".");
      // delay(5);
      // }
      // Serial.println("");
      delay(500);
      while (myserial.available() > 0) { //if we see that the Atlas Scientific product has sent a character
        char inchar = (char)myserial.read(); //get the char we just received
        sensorstring += inchar; //add the char to the var called sensorstring
        Serial.print(inchar);
        if (inchar == '\r') { //if the incoming character is a <CR>
          sensor_string_complete = true; //set the flag
          Serial.println("Receive Data");
        }
      }
      digitalWrite(sensorPowerPin, LOW);
      wdt_disable();
      radio.listen();
      if (sensor_string_complete == true) { //if a string from the Atlas Scientific product has been received in its entirety
        if (isdigit(sensorstring[0]) == false) { //if the first character in the string is a digit
          Serial.println(sensorstring); //send that string to the PC's serial monitor
        }
        else { //if the first character in the string is NOT a digit
          print_EC_data(); //then call this function
        }
        sensorstring = ""; //clear the string
        sensor_string_complete = false; //reset the flag used to tell if we have received a completed string from the Atlas Scientific product
      }
      strcat(sendData, groupID);
      strcat(sendData, "/");
      strcat(sendData, sensID);
      strcat(sendData, "/");
      itoa(int(f_ec * 10), pData, DEC);
      strcat(sendData, pData);
      strcat(sendData, "/");
      itoa(int(voltage * 100), pData, DEC);
      strcat(sendData, pData);
      strcat(sendData, "/");
      itoa(strlen(sendData) + 2, pData, DEC); // CRC datu paketei
      strcat(sendData, pData);
      // Serial.println(strlen(sendData)); // CRC datu paketei ar pašu CRC
      strcat(sendData, ";");
      dataReady = true;
    }

    // ********************** PH(......)
    if (strcmp(groupID, "$PH") == 0) {
      Serial.println("Start measuring...");
      digitalWrite(sensorPowerPin, HIGH);
      delay(4000);
      float ph = pH.read_ph();
      // Serial.print("pH=");
      // Serial.println(pH);
      digitalWrite(sensorPowerPin, LOW);
      strcat(sendData, groupID);
      strcat(sendData, "/");
      strcat(sendData, sensID);
      strcat(sendData, "/");
      itoa(int(ph * 100), pData, DEC);
      strcat(sendData, pData);
      strcat(sendData, "/");
      itoa(int(voltage * 100), pData, DEC);
      strcat(sendData, pData);
      strcat(sendData, "/");
      itoa(strlen(sendData) + 2, pData, DEC); // CRC datu paketei
      strcat(sendData, pData);
      // Serial.println(strlen(sendData)); // CRC datu paketei ar pašu CRC
      strcat(sendData, ";");
      dataReady = true;
    }

    // *************************************** SH (soil humidity)
    if (strcmp(groupID, "$SH") == 0) {
      Serial.println("Start Communication with SoilH");
      wdt_enable(WDTO_8S);
      digitalWrite(sensorPowerPin, HIGH);
      delay(100);
      Wire.begin(); // Sāk I2C komunikāciju no jauna
      delay(100);
      bool capok = capsense.begin(0xF, 0x6, 0x5, true);
      Serial.println("Start Measuing SoilH");
      unsigned long capa[CHAN_COUNT]; // variable to store data from FDC
      for (int i = 0; i < CHAN_COUNT; i++) { // for each channel
        // ### read 28bit data
        capa[i] = capsense.getReading28(i); //
        //************Kā Ričardam bija*****************
        // kā piedāvā chat GPT
        // float frequency = capa[i] * 0.149f * 1e-6f; // Hz
        // float omega = 2.0f * 3.14159265f * frequency; // w = 2nf
        // capacitance = 1.0f / (omega * omega * 0.000018f); // F
        // capacitance *= 1e9f; // µF
        // paņemot pa tiešo ričarda kodu tikai iazstājot 10^12 (priekš pf) uz 1000000 (10^6) priekš uF
        float frequency = capa[i] * 0.149f;
        frequency = frequency / 1000000.0f;
        capacitance = 2.0f * 3.14159265359f * frequency;
        capacitance = capacitance * capacitance;
        capacitance = 1000000.0f / (capacitance * 0.000018f);
        //*************************************************
        if (calibration == 1) { //ja mēra pirmo reizi, tad palaižas kalibrācijas process
          cap_min = capacitance;
          cap_max = cap_min + 1;
          calibration = 0;
        }
        if (capacitance < cap_min) {
          cap_min = capacitance;
        }
        if (capacitance > cap_max) {
          cap_max = capacitance;
        }
        moisture = map(capacitance, cap_min, cap_max, 0, 100);
        String outputstring = "";
        outputstring = outputstring + "Capacitance: " + String(capacitance) + " µF, Moisture: " + String(moisture) + "%";
        Serial.println(outputstring);
        outputstring = "";
        Serial.print("C1:");
        Serial.println(capacitance);
      }
      Serial.print("C2:");
      Serial.println(capacitance);
      Wire.end(); // Atspējo I2C
      digitalWrite(sensorPowerPin, LOW);
      wdt_disable(); // beidzam čekot uzkaršanos
      strcat(sendData, groupID);
      strcat(sendData, "/");
      strcat(sendData, sensID);
      strcat(sendData, "/");
      ltoa(long(capacitance), pData, DEC);
      strcat(sendData, pData);
      strcat(sendData, "/");
      itoa(int(moisture), pData, DEC);
      strcat(sendData, pData);
      strcat(sendData, "/");
      itoa(int(voltage * 100), pData, DEC);
      strcat(sendData, pData);
      strcat(sendData, "/");
      itoa(strlen(sendData) + 2, pData, DEC); // CRC datu paketei
      strcat(sendData, pData);
      // Serial.println(strlen(sendData)); // CRC datu paketei ar pašu CRC
      strcat(sendData, ";");
      dataReady = true;
    }

    // *************************************** TEST(......)
    if (strcmp(groupID, "$TEST") == 0) {
      digitalWrite(sensorPowerPin, HIGH);
      delay(1000);
      //float pH = read_ph(read_voltage());
      // Serial.print("pH=");
      // Serial.println(pH);
      digitalWrite(sensorPowerPin, LOW);
      strcat(sendData, groupID);
      strcat(sendData, "/");
      strcat(sendData, sensID);
      strcat(sendData, "/");
      itoa(55, pData, DEC);
      strcat(sendData, pData);
      strcat(sendData, "/");
      itoa(int(voltage * 100), pData, DEC);
      strcat(sendData, pData);
      strcat(sendData, "/");
      itoa(strlen(sendData) + 2, pData, DEC); // CRC datu paketei
      strcat(sendData, pData);
      // Serial.println(strlen(sendData)); // CRC datu paketei ar pašu CRC
      strcat(sendData, ";");
      dataReady = true;
    }

    // ********************** Sleep time calculation ***************
    if (answRec == true) {
      // sleepCorrection = sleepCorrection + targetSecond * 1000 - (epochSeconds * 1000 + epochMilliseconds);
      // if (sleepCorrection) < 10000) sleepCorrection = 0;
      if (targetSecond * 1000 - (epochSeconds * 1000 + epochMilliseconds) < -30000) {
        sleepCorrection = sleepCorrection + targetSecond * 1000 + (60000 - (epochSeconds * 1000 + epochMilliseconds));
      }
      else if (targetSecond * 1000 - (epochSeconds * 1000 + epochMilliseconds) > 30000) {
        sleepCorrection = sleepCorrection + (targetSecond * 1000 - 60000) - (epochSeconds * 1000 + epochMilliseconds);
      }
      else (sleepCorrection = sleepCorrection + targetSecond * 1000 - (epochSeconds * 1000 + epochMilliseconds));
      //Serial.print("Correction:");
      //Serial.println(sleepCorrection);
      if (abs(sleepCorrection) > 15000) {
        sleepCorrection = 0;
      }
      Serial.print("Correction:");
      Serial.println(sleepCorrection);
      sleepTime = (millis() - tmr3) + epochSeconds * 1000 + epochMilliseconds; // laiks ms tekošajā minūtē (sūtīšanas periodā?!)
      // Serial.print("calcTime:");
      // Serial.print(millis() - tmr2);
      // Serial.print(" goSleepMom:");
      // Serial.println(sleepTime);
      sleepTime = targetSecond * 1000 + (sendPeriodMinutes * 60 * 1000 - sleepTime) + sleepCorrection; // +250 ms pamošanās
    }
    else {
      sleepTime = sendPeriodMinutes * 60 * 1000 - (millis() - tmr3);
    }
    if (sleepTime < 5000) sleepTime = sendPeriodMinutes * 60 * 1000 + sleepTime;
    if (sleepTime > sendPeriodMinutes * 60 * 1000 * 2) sleepTime = sendPeriodMinutes * 20 * 1000;
    answRec = false;
    //Serial.print("Sleep Time:");
    // Serial.println(sleepTime);
    delay(10);
    //Serial.flush();
    power.sleepDelay(sleepTime);
    //Serial.flush();
    // power.sleepDelay(sleepTime);
    // delay(sleepTime);
    // Serial.println(millis());
    //delay(sleepTime);
    // delay būtu jākoriģē atbilstoši laikam, ko aizņem mērījuma izpilde (laiks kopš pamošanās līdz datu nosūtīšanai)
  }
}

void print_EC_data(void) { //this function will pars the string
  char sensorstring_array[30]; //we make a char array
  char *EC; //char pointer used in string parsing
  char *TDS; //char pointer used in string parsing
  char *SAL; //char pointer used in string parsing
  char *GRAV; //char pointer used in string parsing
  // float f_ec; //used to hold a floating point number that is the EC
  sensorstring.toCharArray(sensorstring_array, 30); //convert the string to a char array
  EC = strtok(sensorstring_array, ","); //let's pars the array at each comma
  TDS = strtok(NULL, ","); //let's pars the array at each comma
  SAL = strtok(NULL, ","); //let's pars the array at each comma
  GRAV = strtok(NULL, ","); //let's pars the array at each comma
  //Serial.print("EC:"); //we now print each value we parsed separately
  //Serial.println(EC); //this is the EC value
  //Serial.println(); //this just makes the output easier to read
  f_ec = atof(EC); //uncomment this line to convert the char to a float
}
```