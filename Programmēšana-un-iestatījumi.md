
## 3.4 Programmēšana un iestatījumi

### 3.4.1 Arduino IDE instalēšana

Arduino IDE ir Arduino mikrokontrollera platformu programmas kodu izstrādes un ielādes vide, tāpēc, ja šī programmatūra nav pieejama Jūsu datorā, to nepieciešams uzinstalēt. Lai to veiktu, izpildiet sekojošas darbības:

1. Atveriet pārlūku un dodieties uz: https://www.arduino.cc/en/software
2. Lejupielādējiet un instalējiet Arduino IDE (vēlams versiju 1.x.x, t.i. kādu no pēdējām pirmās paaudzes pēdējām versijām, jo uz tās pamata sagatavota turpmākā instrukcija).

>[!WARNING]
`Ir pārbaudītas 1.8.19 un 2.3.8. arduinoIDE versijās, vēlākas versijas iespējams neatbalstīs bibliotēkas, kuras lietotas šajā projektā. 
 
3. Palaidiet Arduino IDE programmatūru pēc tās instalēšanas.

### 3.4.2 Programmas koda bibliotēku sagatavošana

Programmas koda izstrādes laikā tiek izmantotas vairākas ārējās programmas koda bibliotēkas, kuras jāpievieno kopējam bibliotēku sarakstam, lai piedāvātais programmas kods varētu veiksmīgi tikt kompilēts pirms tā ielādes mikrokontrollerī.

Lai to izpildītu, lejuplādējiet piedāvāto zip arhīvu ar sensora moduļa programmas nepieciešamajām [bibliotēkām](), kā arī moduļa [programatūru](). Lai pievienotu augstāk minētās bibliotēkas sekojiet zemāk redzamajām norādēm:

1. Piedāvātajā arhīva .zip mapē atrodiet mapi “libraries”, izpakojiet to un kopējiet tās saturu (mapes ar bibliotēkām) uz:
   - Windows: `Documents\Arduino\libraries\`
   - Mac/Linux: `~/Arduino/libraries/`
2. Alternatīvi Arduino IDE vidē atveriet:
   `Sketch` → `Include Library` → `Add .ZIP Library...`
   un izvēlieties katru bibliotēku `.zip` formātā un pievienojiet to.

Pēc bibliotēku pievienošanas ir nepieciešams restartēt Arduino IDE vidi, lai tās tiktu pieņemtas.

### 3.4.3 Arduino IDE vides sagatavošana programmas koda ielādei mikrokontrollerī

Pirmām kārtām Arduino IDE ir nepieciešams pievienot ārējo mikrokontrollera kodolu (kodola nosaukums - MiniCore). 

>[!IMPORTANT]  
>MiniCore kodols ir obligāti nepieciešams, jo oriģinālais Arduino kodols nepareizi apstrādā WDT taimeri. Bez MiniCore mikrokontrolleris nedarbosies pareizi ar šo programmas kodu.

Lai pievienotu MiniCore kodolu Arduino IDE videi sekojiet sekojošām norādēm:

1. Atveriet Arduino IDE iestatījumus:
   - Dodieties uz `File` → `Preferences`
2. Pievienojiet MiniCore URL (Uniform Resource Locator):
   - Meklējiet lauku: "Additional Board Manager URLs" (Papildu plates pārvaldnieka URL)
   Ievietojiet šādu URL: `https://mcudude.github.io/MiniCore/package_MCUdude_MiniCore_index.json`

Ja tur jau ir citi URL, atdaliet tos ar komatu vai nospiediet uz pogas pa labi (maza ikoniņa ar sarakstu), lai pievienotu vairākas saites.

<img src="https://github.com/user-attachments/assets/295f3172-0cd5-498d-b771-91af6097c0f1" />

*Att. 2.1. Pievienotie URL Arduino IDE vidē*

## 3.4.4 MINICORE KODOLA IELĀDE MIKROKONTROLLERĪ

Tagad nepieciešams ielādēt pieejamo MiniCore kodolu pašā Arduino PRO mini mikrokontrollera platformā aizstājot ar to tā oriģinālo kodolu. Lai to paveiktu, ir nepieciešams izmantot ārējo programmatoru vai citu Arduino mikrokontrollera platformu, piemēram Arduino Nano. Zemāk seko piemērs tieši šim variantam.

Šajā gadījumā jāsāk ar programmas "ArduinoISP" koda ielādes no kodu piemēru saraksta (skat att. zemāk) iekš Arduino Nano, kas tad varētu turpmāk tikt izmantots kā ISP (In-System Programming) programmators.

<img src="https://github.com/user-attachments/assets/fb87744e-4af5-4bd1-af95-7cee331d84ab" />

*Att. 3.1. Arduino Nano mikrokontrollera platforma*

Un, lai ielādētu izvēlēto kodu ArduinoISP, ir jāiestata pareizi iestatījumi komunikācijā starp Aduino IDE (datoru) un mikrokontrollera platformu Arduino Nano (skat. att. zemāk) sadaļā Tools.

<img src="https://github.com/user-attachments/assets/0acc66c8-301d-4fd5-89ba-93022b3639d0" />

*Att. 3.2. Arduino Nano mikrokontrollera platforma*

Dodieties uz **Tools** → un izvēlieties:

1.  **Board:** Arduino Nano no apakšsadaļas Arduino AVR Boards
2.  **Processor:** ATmega328 (old bootloader) vai vienkārši ATmega328 (atkarībā no konkrētās platformas versijas)
3.  **Port:** to kuram pieslēgta mikrokontrollera platforma
4.  **Programmer:** AVRISP mkII.

Tagad var ielādēt šo programmas kodu nospiežot Arduino IDE vidē pogu `Upload`.

<img src="https://github.com/user-attachments/assets/d1b217cd-8db1-4161-bbb6-421ff1a8568d" />

*Att. 3.3. Arduino Nano mikrokontrollera platforma*

Pēc veiksmīgas programmas koda ielādes, Arduino IDE apakšējā logā parādīsies uzraksts `Done Uploading`. Tas nozīmēs, ka programmas kods ir veiksmīgi ielādēts Arduino Nano platformā, un tas var turpmāk tikt izmantots programmatora lomā.

Tagad var pievērsties oriģinālajam pamatuzdevumam – MiniCore kodola ielādei Arduino PRO mini mikrokontrollera platformā.

Šim nolūkam jāizveido sekojoša slēguma shēma, piemēram izmantojot maketēšanas platformas un maketēšanas vadus:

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

>[!NOTE]  
`Burn Bootloader` **neielādē** jūsu programmas kodu. Tas tikai ieraksta MiniCore kodolu un konfigurāciju mikrokontrollerī.

>[!WARNING]
`Var arī sanākt ka nevar ieladēt bootloader - Varētu pielikt 10nF kondensātoru pie programmējamā MikroKontrolera reset pin. Vai, ja iespējams, izmantot kvalitatīvus arduino par programmētāju, jo pakaļdarinājumi mūsu pieredzē nestrādā tā lomā.

Turpmāk programmas kodu varēs ielādēt ar standartu `USB/TTL UART` programmatoru (slēguma shēma un programmas koda ielādes process norādīts instrukcijā zemāk).

## 3.4.5 SENSORA MODUĻA PROGRAMMAS KODA ATVĒRŠANA UN SAGATAVOŠANA IELĀDEI

Lai atvērtu sensora moduļa programmas kodu Arduino IDE vidē sekojiet zemāk redzamajām norādēm:

1.  Ja vēl nav lejuplādēts sensora moduļa unversālais kods, tad to var lejupielādēt šeit: [Sensoru kods](https://github.com/Iris-RTU/Iris-2/blob/main/SensorCodeFinal_060226.ino)
2.  Atveriet Arduino IDE programmēšanas vidi.
3.  Izvēlieties: `File` → `Open` un atveriet lejuplādēto `.ino` .

Pēc tam, kad programmas kods ir atvērts Arduino IDE vidē, nepieciešams veikt modifikācijas atbilstoši sensora veidam, kurš tiks izmantots konkrētajā sensora modulī (piedāvātais programmas kods ir universāls priekš visiem paredzētajiem sensoru moduļu veidiem, un prasa tikai atsevišķu iestatījumu izmaiņu veikšanu tajā).

Šim nolūkam koda sākumā ir jāatrod sadaļa ar sensoru iestatījumiem, kas redzama zemāk:

```cpp
// *********************** SENSOR SETTINGS **********************************
22 char groupID[] = "$EC"; // EC(0...9) PH(10...19) TH(20...29)
// THCO2(30...39) SH(40...49) CV(50...59)
23 char sensID[] = "1"; // 0 1 2 3 .... 59
24 long sendPeriodMinutes = 2; // Datu sūtīšanas periods minūtēs
```

**22. koda rindā** tiek iestatīts izvēlētais sensora moduļa veids, kas jānorāda pēdiņās aiz `$` simbola. Koda rindas komentārā (aiz //) norādīti visi iespējamie sensoru viedi, ko atbalsta programmas kods. Iekavās aiz katra sensoru veida norādīts nosacītais diapazons ar to kārtas numuriem numuru sistēmā, ko iestata nākamajā koda rindā nr. 23:

*   EC(0...9) - laistīšanas sastāva elektrovadītspējas sensors;
*   PH(10...19) - laistīšanas sastāva PH sensors;
*   ΤΗ (20...29) - gaisa temperatūras un mitruma sensors;
*   THCO2 (30...39) - gaisa temperatūras, mitruma un CO2 sensors ;
*   SH(40...49) - augsnes mitruma sensors;
*   CV(50...59) - kaitēkļu datorredzes sensors (šis sensora veids darbojas uz citas platformas bāzes)

**23. koda rindā** tiek iestatīts sensora moduļa individuālais identifikācijas numurs. Tā diapazons ir no 0 līdz 59. Ieteicamais diapazons katrai sensoru grupai ir norādīts iepriekš,  tomēr tas netraucē izveidot nepieciešamības gadījumā arī visus 60 sensorus, piemēram, TH tipa, piešķirot tiem ID no 0 līdz 59. Galvenais ir uzmanīgi sekot tam, lai katram atsevišķam sensora modulim ir savs individuāls identifikācijas numurs.

**24. koda rindā** tiek iestatīts datu sūtīšanas periods, kur minimālā vērtība ir 1 min.

>[!TIP]
> Jāatceras, ka jo lielāks ir šis periods, jo ilgāk sensora modulis spēs darboties no vienas akumulatoru baterijas uzlādes.

## 3.4.6 SLĒGUMA SHĒMAS SAGATAVOŠANA SENSORA MODUĻA PROGRAMMAS KODA IELĀDEI MIKROKONTROLLERĪ

### 3.4.6.1 Nepieciešamais aprīkojums un tā slēguma shēma

#### 3.4.6.2 Nepieciešamais aprīkojums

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

## 3.4.7 PROGRAMMAS KODA IELĀDE MIKROKONTROLLERA PLATFORMĀ ARDUINO PRO MINI

Tagad, kad nepieciešamais kodols jau ir ielādēts izvēlētajā Arduino PRO mini mikrokontrollerī, programmas kods ir konfigurēts atbilstoši konkrētajam sensoru modulim, to vajag kompilēt un augšupielādēt programmas kodu ar MiniCore kodola palīdzību.

### 3.4.8 Aprīkojuma saslēgšana

Arduino Pro Mini un CP2102 USB/TTL adaptera savienošana notiek atbilstoši zemāk redzamajai tabulai. Pievērsiet uzmanību, ka RX(datu saņemšana) un TX(datu nosūtīšana) kontaktu savienošana abiem moduļiem notiek apgriezti `RX->TX` un `TX->RX`.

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

Ja uz programmas koda ielādes brīdi nav pieejami citi barošanas avoti, mikrokontrolieris **Arduino Pro Mini** un tam pieslēgtā perifērija (sensori) var tikt baroti šajā gadījumā no **3.3V vai 5V CP2102 USB/TTL adaptera kontakta**, _ja vien mikrokontrollerim nav pieslēgts cits atšķirīga sprieguma barošanas avots (piemēram, baterija)_.

> [!WARNING]  
> **Ja Arduino Pro Mini tiek barots no cita avota (piemēram, baterijas), tad VCC kontakti starp CP2102 USB/TTL adapteri un mikrokontrolieri **nedrīkst** tikt savienoti.**  
> Tas var sabojāt USB/TTL adapteri, akumulatoru vai mikrokontrollera barošanas ķēdi.

Ja tiek izmantots cits barošanas avots (piemēram, baterija), tad koda ielādes laikā ir jāievēro viens no diviem variantiem:
1. atvienot bateriju no mikrokontrollera VCC kontakta, **vai**
2. nodrošināt, ka mikrokontrolieris un tam pieslēgtā perifērija (sensori) tiek baroti **no baterijas** koda ielādes laikā.
Šādā gadījumā:
- VCC kontakti CP2102 USB/TTL adapterim un mikrokontrolierim savā starpā **netiek savienoti**.
- Tiek savienoti tikai šie kontakti:
    - **RX → TX**
    - **TX → RX**
    - **GND → GND**
    - **DTR → RST**

<img src="https://github.com/user-attachments/assets/71c00aa1-509b-4770-9eaf-b7f178415a04" />

*Att. 6.2. Arduino Pro Mini un CP2102 USB/TTL adaptera savienošanas shēma ar ārējo MK platformas barošanu*

### 3.4.9 Programmas koda ielāde

Lai varētu izveidot veiksmīgu komunikāciju starp jūsu datoru un mikrokontrolleri, ir jāveic atbilstoši iestatījumi Arduino IDE programmatūrā. Šim nolūkam:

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
    *   **Port:** to kuram pieslēgts programmators (programmējošā mikrokontrollera platforma). Izvēlieties COM portu, kas parādījies, pieslēdzot CP2102 USB/TTL adapteri. \*Pārbaudīt var: `Device Manager` → `Ports (COM & LPT)` Windows sistēmā), var apskatīties kādi porti ir aizņemti prims adaptera pieslēgšanas, un kādi pēc. Ports kas parādīsies pieejams izvēlei pēc adaptera pieslēgšanas arī būs īstais.
3.  Turpat `Tools` sadaļā izvēlēties arī pareizo programmatora veidu, šoreiz – `Programmer` → `AVRISP mkII` (ja programmas koda ierakstīšanai mikrokontrollera platformā izmantosiet iepriekšminēto CP2102 USB/TTL adapteri).
4.  Augšupielādējiet programmas kodu. 

>[!IMPORTANT]  
Ja izmantotajam CP2102 USB/TTL adapterim nav DTR kontakta, tad programmas koda ielādei nepieciešams manuāli pārstartēt mikrokontrolleri, nospiežot tā `reset` pogu. Pārstartēšana jāveic precīzi pēc kompilācijas pabeigšanas un tieši pirms augšupielādes sākuma. Procesa norisi var vērot Arduino IDE konsoles izvadē.

Pēc veiksmīgas augšupielādes Arduino IDE parādīs paziņojumu _Done uploading_, kas apliecina, ka kods ir ielādēts un mikrokontrolieris ir gatavs darbam.