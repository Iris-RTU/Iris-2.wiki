# RELEJU MODUĻA IZSTRĀDE

## 1. Releju moduļa elektrisko un mehānisko komponenšu izvēles un iegādes komentāri

IRIS-2 sistēma ir paredzēta ne tikai siltumnīcu parametru monitoringam, bet arī dažādu izpildmehānismu (sūkņi, ventilatori, sildītāji utml.) vadībai. Šim nolūkam tiek piedāvāts izmantot atsevišķu releju moduli, ar kura palīdzību varētu tikt vadīta (ieslēgta un izslēgta) augstāk minētie izpildmehānismi, saņemot attiecīgos vadības signālus no centrālā vadības bloka. Signāli var tikt pārsūtīti vai nu pa bezvadu radio sakaru kanālu, vai nu pa badiem (UART interfeisu (tādā gadījumā releju blokam un centrālajam vadības blokam ir jāatrodas tiešā tuvumā, piemēram vienā elektriskās sadales skapī), ja nepieciešama lielāka uzticamība tam, ka vadības signāli tiek tiešām pārsūtīti.

Lai atvieglotu un paātrinātu gala lietotājam šāda moduļa izstrādes procesu, tiek piedāvāts izmantot vienu no gataviem tehniskiem risinājumiem, uzstādot uz to mikrokontrollera platformu ar specifiski IRIS-2 sistēmai izstrādāto vadības algoritma kodu.

Veidojot releju vadības moduli, pirmām kārtām nepieciešams iegādāties un sagatavot uzstādīšanai visas nepieciešamās elektriskās un mehāniskās releju moduļa komponentes. Šo komponenšu saraksts ir redzams zemāk redzamā tabulā.

**Tabula**

**Komponenšu saraksts**

| Komponente | Modelis/nomināls | Skaits |
| :--- | :--- | :--- |
| Releju modulis | 8-kanālu releju modulis DN22D08 ar stiprinājumu uz DIN sliedi | 1 |
| Kontrolleris | ATmega328 (Arduino Nano platforma) | 1 |
| Radio modulis | HC-12 SI4438/4463 433MHz | 1 |
| Barošanas bloks | AC/DC barošanas bloks 12V 1.25A ar stiprinājumu uz DIN sliedi | 1 |
| Vadi | Barošanas vadi (piemēram 1-1.5mm^2) | 1 |

Radio komponentes ir iegādājamas vai nu Latvijas radiodetaļu veikalos, vai nu ārzemju internet veikalos (Farnell, Mouser Electronics, Ebay, Aliexpress utml.)

### 1.1 Releju modulis DN22D08

Galvenais elements šajā gadījumā ir pats releju modulis, kura lomu šajā gadījumā pilda rūpnieciski ražots releju modulis DN22D08. Šis releju bloks satur 8 relejus, kur katrs no tiem spēj komutēt maiņsprieguma slodzi līdz 10A (ja nepieciešamas lielākas strāvas, tad tās būtu jākomutē caur atsevišķu elektromagnētisko palaidēju).

Tāpat releju modulis satur 8 optiski izolētas digitālās ieejas (INI–IN8), kas ļauj pievienot dažādus digitālos devējus (galaslēdžus, spiedpogas utml), un balstoties uz saņemtiem datiem par to nostrādi veidot savu individuālu algoritmu slodzes vadībai.

*Att. 1.1. Releju modulis DN22D08*

IRIS-2 projektā šis releju modulis tiek izmantots kā bāze, uz kuras darbojas vadības mikrokontrollera platforma Arduino Nano, ar speciāli izstrādāto algoritmu.
Detalizētāka informācijas par šo releju moduli atrodama pielikumos.

### 1.2 Mikrokontrollera platforma Arduino Nano un radio modulis HC-12 SI4438/4463

Releju moduļa “smadzenes” veido minētā Arduino Nano mikrokontrollera platforma. Tā šajā gadījumā pamatā veic tikai datu saņemšanu (piemērā caur HC-12 radio moduli, līdzīgi kā šī datu apmaiņa notiek starp sensoru moduļiem un vadības centru) no vadības centra par to, kuri releji un kurā brīdī ir jāieslēdz vai jāizslēdz un ģenerē atbilstošos vadības signālus. Vadības algoritms darbojas pašā vadības centra vienplates datorā.

Datu pakete no vadības centra satur sekojošu struktūru:
`<ID>/<relay1>/<relay2>/<relay3>/<relay4>/<relay5>/<relay6>/<relay7>/<relay8>\n`

Kā var redzēt, ziņojums sākas ar ID numuru, kurš ir individuāls konkrētā releju moduļa identifikācijas numurs (tas nedrīkst sakrist ne ar vienu citu (tai skaitā sensoru moduļu ID numuru)), kuram seko 8 vērtības ar releju stāvokļiem (1 – ieslēgts vai 0 – izslēgts). Ziņojumā beigās seko obligāts `\n` simbols, kas apzīmē ziņojuma beigas.

Mikrokontrollera platformā jābūt ielādētam programmas koda, kas arhivā arhīvs.zip atrodams ar nosaukumu "RelayRadioControl". Detalizēts programmas koda ielādes algoritms Arduino Nano platformā aprakstīts sensora moduļa izstrādes dokumentācijā.

Sagatavojot programmas kodu ielādei mikrokontrollera platformā, jāveic izmaiņas tajā.
Kodā sākumā jāatrod programmas koda rinda:

`#define MODULE_ID 60 // Moduļa unikālais ID`

MODULE_ID vērtība ir jānomaina uz kādu, kasbūtu individuāla konkrētajam releju modulim, un nesakristu ne ar vienu citu sensoru (ja sensoru moduļu numerācija ir 0 – 59, tad releju moduļiem piemēram to var uzsākt sākot ar nr. 60.

### 1.3 Barošanas bloks

Visu minēto elementu barošanai nepieciešams attiecīgais barošanas bloks. Sakarā ar to, ka izvēlētais releju modulis paredzēts darboties no 12V līdzsprieguma, tad attiecīgā sprieguma barošanas bloks, kas nodrošinās arī attiecīgo barošanas strāvu, spējot nobarot visus relejus, Arduino Nano mikrokontrollera platformu un HC-12 radio moduli u.c. perifēriju ar vismaz 20% rezervi.
Tādējādi izvēle krīt uz MeanWell barošanas bloku DR-15-12, kura maksimālā izejas strāva ir 1.25A.

*Att. 1.2. Barošanas bloks Meanwell DR-15-12*

Šis barošanas bloks ir raksturīgs arī ar to, ka tā montāža (tāpat kā releju modulim DN22D08) uz DIN sliedi, kas ļauj tos ērti uzstādīt elektriskās sadales skapī, kur pārsvarā arī notiek slodzes komutācija.

## 2 Releju moduļa elektrisko un mehānisko komponenšu savienošana

Pirmām kārtām ir jāveic Arduino Nano platformas un radiomoduļa HC-12 savienošana savā starpā pēc sekojošas shēmas.

*Att. 2.1 Arduino Nano platforma un radiomodulis HC-12 savienpojuma elektriskā shēma*

Datu apmaiņai tiek izmantots Software serial UART interfeisu (kontakti D2→RX, D3→TX). Tāpat tiek savienots Arduino Nano platformas kontakts D4 ar radiomoduļa HC-12 kontaktu SET, kas ļauj pārslēgt radiomoduli no konfigurācijas režīma uz darba režīmu un atpakaļ.

Šo shēmu var izpildīt izmantojot sekojošu montāžu, kas ļauj realizēt visus nepieciešamos savienojumus neizmantojot papildus PCB plates.

*Att. 2.1. Arduino Nano un HC-12 radio modulis pēc lodēšanas*

Jāseko, lai Arduino Nano platformas kontakti D2, D3 un D4 nevar tikt iesprausti releju modulī DN22D08, lai tā shēma netraucētu komunikācijai starp mikrokontrollera platformu un radiomoduli.

Rezultātā, pēc Arduino Nano platformas uzstādīšanas releju modulī tiek iegūta sekojoša konstrukcija, kas ir gatava uzstādīšanai elektriskajā sadalnē.

*Att. 2.2. Nokomplektēts releju modulis*

## 3 RELAY-CONTROL INTERFEISS UN TĀ LIETOŠANAS INSTRUKCIJA

Izveidots slodzes vadības releju kontroles vadības interfeiss, izmantojot Node-Red programmatūras funkcijas, kā arī veicot sasaisti ar datubāzē glabājamiem sensoru datiem.

*Att. 3.1. Node-red programmatūras vide, relay-control vadības blokshēma*

Zemāk redzamā instrukcija apraksta visu galveno slodzes vadības releju kontroles elementu lietošanu un to darbības principu, kā arī to iespējamos ierobežojumus.

Lai piekļūtu slodzes vadības releju kontroles interfeisam, galvenajā IRIS-2 sistēmas lietotāja interfeisa logā kreisajā augšējā stūrī jāizvēlas izvēlne “relay-conrol” (skat. att. zemāk).

*Att. 3.2. IRIS-2 sistēmas vadības centra lietotāja interfeisa relay-control izvēlnes aktivācija*

*Att. 3.3. IRIS-2 sistēmas vadības centra lietotāja interfeisa relay-control galvenais vadības logs*

Atvērsies vadības logs, kas sastāv no trīs galvenajām daļām:

1) Izvēlne “Main”;
2) Indikatoru tabula “relay-status";
3) Un viena papildus izvēlne atbilstoši izvēlētajam darba režīmam (“Sensor based” vai “Schedule).

Zemāk apskatīsim sīkāk, katru no šiem elementiem.

### 3.1 “Main” izvēlne un tās vadības elementi

*Att. 3.4. Izvēlne “Main”*

“Main” ir galvenā kontroles izvēlne. Tā sastāv sekojošiem vadības elementiem:

1) **relay id** - releja kārtas numurs (1-8), numurācijas secību releju modulī skat. attēlā zemāk;

*Att. 3.5. Releju numerācija releju modulī*

2) **ON-OFF** - pamat slēdzis, kas ieslēdz vai izslēdz izvēlēto releju;
3) **mode** – izvēlne ar izvēlētā releja darba režīmiem, kur iespējams izvēlēties vienu no 3 sekojošiem darba režīmiem:
   *   **Manual** - pārvalda vai ir ieslēgts/izslēgts, tas ir ieslēgts visu laiku vai izmanto On time(PWM)
   *   **Schedule** - ieslēdz papildus laika kontroli – var izvēlēties pulksteņlaiku, kad ir ieslēgta relay controle. Ievadītie dati ir redzami relay-status logā. Izvēloties šo režīmu atveras Schedule logs.
   *   **Sensor-based** – nolasa jaunākās sensora vērtības no datubāzes. Izvēloties šo režīmu atveras Sensor-based izvēlnes logs.

*Att. 3.6. Darba režīmu “mode” izvēlnes opcijas*

4) **Constant** – šī poga nosaka, ka relejs ir ieslēgts visu laiku atkarībā no izvēlētā darba režīma (manual, schedule, sensor based), vai strādā ar cikliski, būdams ieslēgts un izslēgts to laiku, kas norādīts izvēlnē zemāk. Cikliska darbība var būt nepieciešama piemēram tādai slodzei, kā laistīšanas sūknis vai tml, kas noteiktā laika nogrieznī (piemēram pa dienu), vai kādam sensoram pārsniedzot iestatīto vērti’bas slieksni, var tikt darbināts cikliski, 5min ieslēgts, 55min izlēgts vai tml.

**on/off time** - izvēlētās laika periodu vērtības slodzes cikliskai darbībai.

### 3.2 Indikatoru tabula “relay-status”

Nākamais galvenais elements lietotāja interfeisā ir indikatoru tabula “relay-status, kas apkopo visu informāciju par releju darba režīmiem un to iestatījumiem.

*Att. 3.7. Relay-status indikatoru tabula*

Kolonnas tabulā satur sekojošu informāciju:

1.  **Releja kārtas numurs** (1 – 8);
2.  **on/off** – releja darba režīms, izslēgts vai ieslēgts kādā no zemāk iestatītajiem darba režīmiem
3.  **mode** – parāda kāds darba režīms ir izvēlēts konkrētajam relejam:
    1.  Manual (cipari atbilst releja tipam)
    2.  Schedule
    3.  Sensor-based
4.  **Start time** – schedule režīma releja ieslēgšanās laiks
5.  **End time** – schedule režīma releja izslēgšanas laiks
6.  **On time** - ja ir izvēlēts cikliskais darba režīms, šis stabiņš parāda cikos ieslēdzas ieslēgsies relejs
7.  **Off time** – ja ir izvēlēts cikliskais darba režīms, šis stabiņš parāda cikos izslēdzas ieslēgsies relejs
8.  **reset time** – ja ir izvēlēts cikliskais darba režīms, šis stabiņš parāda cikos nākamais on/off periods
9.  **enable/disable** – parāda faktisko releja statusu (ieslēgts vai zislēgts) konkrētajā momentā (informācija atjaunojas reizi 6s).

### 3.3 Schedule darba režīma izvēlnes logs

Schedule izvēlnes logs parādās, kad ir izvēlēts attiecīgais darba režīms. Tas ļauj iestatīt kopējo diennakts ieslēgšanas un izslēgšanas laiku. Laiks šajā gadījumā tiek iestatīts 0-12 *M formātā, pēc amerikāņu sistēmas.

*Att. 3.8. Schedule izvēlnes logs*

Padoms: var nomainīt no AM, PM uz tā uzklikšķinot un uz tastatūras nospiežot “a”(priekš AM) vai “p” (priekš PM).

### 3.4 Sensor-based darba režīma izvēlnes logs

Izvēloties **sensor-based** darba režīmu **main** logā, parādās atsevišķs atbilstošais iestatījumu logs (skat. att. zemāk). Tas satur sekojošus iestatījumus:

1.  **condition type** – iestata nosacījumu, pēc kura balstoties uz kāda sensora datiem tiek ieslēgts relejs, salīdzinot to ar ievadīto robežvērtību
    **Iespējamie varianti:**
    1.  **<** – sensora vērtība augstāka par iestatīto
    2.  **<=** – sensora vērtība augstāka vai vienāda par iestatīto
    3.  **=** - sensora vērtība vienāda ar iestatīto
    4.  **>=** – sensora vērtība zemāka vai vienāda par iestatīto
    5.  **>** – sensora vērtība zemāka par iestatīto
2.  **which value** – norāda konkrētu sensora parametru, pret kuru tiks salīdzināta zemāk ievadītā robežvērtība
3.  **Treshhold input** – vesela skaitļa ievade priekš salīdzināšanas.

*Att. 3.9. Schedule izvēlnes logs*