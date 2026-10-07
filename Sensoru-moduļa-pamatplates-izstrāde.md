# 3. Sensoru moduļa pamatplates izstrāde

## Īss funkcionāls apraksts — Sensora modulis

Sensora modulis ir enerģētiski efektīvs, mobilais IoT (Internet of Things) sensora elements, kas paredzēts vides parametru mērīšanai un monitorēšanai decentralizētā automatizētās vadības sistēmā. Modulis izmanto mikrokontrolleri un dažādus sensorus, lai sistēmiski nolasītu, apstrādātu un nosūtītu datus par konkrētiem fiziskiem parametriem.

### Ko tas dara
Sensora modulis veic šādas galvenās funkcijas:
- Mēra fiziskos parametrus, piemēram:
  - temperatūru un mitrumu (TH)
  - gaisa CO₂ līmeni plus mitrumu un temperatūru (THCO₂)
  - elektrisko vadītspēju (EC)
  - pH līmeni šķīdumos
  - augsnes mitrumu (SH)
- Apstrādā sensora signālus un pārveido tos par digitāliem datiem.
- Veido regulārus datu ziņojumus ar konfigurējamu periodu, kas nosaka, cik bieži dati tiek nolasīti un nosūtīti tālāk.
- Optimizē enerģijas patēriņu tā, lai modulis varētu darboties no baterijas iespējami ilgi.

### Kāpēc tas ir nepieciešams
Sensora modulis ir sistēmas pamatkomponents, kas nodrošina centralizētai vadībai nepieciešamos mērījumu datus reālajā laikā. Tas ļauj:
- izkliedētu mērpunktu kontroli
- automatizētu lēmumu pieņemšanu vadības sistēmā (piemēram, ventilācijas vai laistīšanas aktivizēšana)
- modulāru paplašināmību, jo to var pielāgot dažādiem sensoru veidiem

### Kā tas darbojas
1. **Datu nolasīšana:**  
   Sensoru signāli tiek nolasīti mikrokontrollerī, izmantojot analogo vai digitālo ievadi, vai komunikācijas protokolu.
2. **Datu apstrāde:**  
   Mikrokontrolleris pārveido iegūtos mērījumus, pielieto nepieciešamās kalibrācijas un formatē datus.
3. **Datu periods:**  
   Lietotājs var konfigurēt periodu, cik bieži tiks nodoti mērījumi.
4. **Datu nosūtīšana:**  
   Pēc apstrādes dati tiek nosūtīti uz centrālo mezglu, kur tie tiek analizēti, vizualizēti un integrēti vadības procesos.

---

**Kopsavilkumā:** sensora modulis ir decentralizēts IoT elements, kas autonomi mēra, apstrādā un nosūta vidi raksturojošus datus, ļaujot realizēt automatizētās vadības un monitoringa funkcijas lauksaimniecības aplikācijās.

## 1. Sensora moduļa elektrisko un mehānisko komponenšu izvēles un iegādes komentāri

Veidojot bezvadu sensora moduli, pirmām kārtām nepieciešams iegādāties un sagatavot uzstādīšanai visas nepieciešamās elektriskās un mehāniskās sensora moduļa komponentes. Sensora moduļa komponenšu saraksts ir redzams zemāk redzamā tabulā.

### Komponenšu saraksts

| Komponente                               | Modelis/nomināls                                                                                        | Skaits |
| :--------------------------------------- | :------------------------------------------------------------------------------------------------------ | :----- |
| Kontrolleris                             | ATmega328 (Arduino PRO mini 3.3V 8MHz vai 5V 16MHz versija)                                             | 1      |
| Radio modulis                            | HC-12 SI4438/4463 433MHz                                                                                | 1      |
| Akumulatoru uzlādes/aizsardzības modulis | TC4056A Lithium Battery Charger Module Charging Board With Protection Functions                         | 1      |
| Akumulatoru baterijas                    | 18650 2600mAh+ 1-2 gab.                                                                                 | 1-2    |
| PCB plate                                | Elektriskā plate sensora moduļa komponenšu montāžai                                                     | 1      |
| Korpuss 118*78*24mm ABS                  | 118*78*24mm ABS vai 118*78*33mm ABS vai cits ar atbilstošiem izmēriem                                   | 1      |
| Vadi                                     | Silikona izolācijas montāžas vadi (ap 0.1mm² sensoram un ap 0.5mm² barošanai)                           | 1      |
| Skrūves                                  | M2.5 5mm plastmasai paredzēta pašvītņgriezes skrūve (Plastic thread-forming screw) PCB montāžai korpusā | 2      |
| Rezistors                                | 100KOm SMD1206                                                                                          | 2      |
| Rezistors                                | 200Om SMD1206                                                                                           | 2      |
| Rezistors                                | 10Kom SMD1206                                                                                          | 1      |
| Rezistors                                | 33Kom SMD1206                                                                                           | 1      |
| Tranzistors                              | SMD SOT23 BSS138                                                                                        | 2      |
| Sensors                                  | (atkarībā kurš – TH, THCO2, SH(augsnes mitruma), PH, EC)                                                | 1      |

> [!WARNING]  
> pērkot HC-12 jāpērk no vienas partijas, jaucot HC-12 no dažādiem pārdevējiem ir ievērotas problēmas (pērkot atšķirt ir ļoti grūti, pagaidām vienīgi ievērots uz oscilātora čipa R30 cmH2, otrs 30Mhz, trešais XDL 30.000M. strādā savstarpēji otrais un trešais variants, bet ļoti iespējams tas ir tikai tādēļ ka nāk no viena ražotāja.)

>[!NOTE]
>Papildus pie detaļu saraksta var tikt pieskaitīts ISP (In-System Programming) programmators (skat. att. zemāk), vai kāda no Arduino platformām (piemēram Arduino Nano), kura var tikt izmantota ISP programmatora lomā, lai ielādētu jaunu kodolu mikrokontrolelrī.

<img src="https://github.com/user-attachments/assets/4942ceda-4f2b-4ea9-a24f-691d6b04b540" />

*Att. 1.1. ISP programmators*

Līdzīgi, vēlākai mikrokontrollera programmēšanai, būs nepieciešams CP2102 USB/TTL adapteris vai cits saderīgs programmētājs.

<img src="https://github.com/user-attachments/assets/35c915e0-d8f0-40a1-b424-d4f1b8249a29" />

*Att. 1.2. CP2102 USB/TTL adapteris*

Radikomponentes ir iegādājamas Latvijas radiodetaļu veikalos kā arī ārzemju internet veikalos (Farnell, Mouser Electronics, Ebay, Aliexpress utml.)

***
### 1.1 PCB plate

Viens no sensoru moduļa elektriskās daļas pamat elementiem ir PCB (Printed Circuit Board) plate, kas tiek pasūtīta pie PCB ražotājiem. Labu cenu un piegādes termiņus piedāvā serviss jlcpcb.com (Ķīna), kur 5 sensora moduļa PCB plates ar piegādi var izmaksāt tikai dažus eur (piegādes laiks līdz dažām nedēļām).

Lai to paveiktu, ir jāizmanto instrukciju pielikumos atrodamais Gerber faila arhīvs[pcb.zip](), pēc kura ražotājs izgatavos nepieciešamo PCB plati.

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

>[!Important]
>**Ieteicams izmantot tieši šo oriģinālo platformas versiju**, jo tā ar vienu darbību ir viegli modificējama tās maksimāli energoefektīvam darba režīmam.[**Vairāk informācija nākamajā pamācībā**]()

<img src="https://github.com/user-attachments/assets/5739ad8b-c8c0-45a3-a4ca-945c2acda1a9" />

*Att. 1.5. Oriģinālā Arduino PRO mini mikrokontrollera platforma*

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

> [!IMPORTANT]
> **Pirms moduļa montāžas turpināšanas**, lūdzu, pārliecinieties, ka esat veikuši **programmas kodola augšupielādi mikrokontrollerī**.
>
> 🔗 [Kodola augšupielādes procedūra](#34-programmēšana-un-iestatījumi)


## 3.3.1. Arduino plates sagatavošana

Pirmais solis ir sagatavot Arduino plati uzstādīšanai sensora moduļa iespiedplatē (PCB).

### Montāžas instrukcija

1. **Kontaktu pielodēšana** Ja Arduino plate ir piegādāta bez pielodētiem kontaktiem (skat. attēlu), tie ir jāpielodē pašrocīgi.
   
   <img src="https://github.com/user-attachments/assets/d6251567-4bc6-4604-b133-e4eba7c9758e"  />

   Att. 1.1 Arduino PRO mini mikrokontrollera platforma bez pielodētiem kontaktiem

>[!WARNING] 
>**Neizmantojiet 90 grādu leņķa kontaktus!**
>Lai gan tie bieži ir komplektā, tie padara plati par garu un vēlāk **traucēs moduli ievietot korpusā**.

### 2. **Energoefektivitātes nodrošināšana**

 2.1 **Orģinālajai platformai**

Izmantojot ieteicamo oriģinālo platformas versiju (skat att. zemāk), tās maksimālai darbības energoefektivitātei ir nepieciešams pārliecināties, ka kontakts SJI ir brīvs (atlodēts).

<img src="https://github.com/user-attachments/assets/19c38e80-c281-40db-966c-ea867f7f93dc" width="400" />

*Att. 2.1 Oriģinālā Arduino PRO mini mikrokontrollera platforma*

Tas atslēdz barošanas shēmas daļu (skat. att. zemāk) un indikācijas gaismas diodi no mikrokontrollera, tādējādi barojot mikrokontrolleri caur Vcc kontaktu mikrokontrollera dziļā miega režīmā tiek iegūta maksimālā visas mikrokontrollera platformas shēmas darbības energoefektivitāte bez liekiem patērētājiem.

<img src="https://github.com/user-attachments/assets/ccde1c2e-08e3-4a77-988d-105d521d1141" width="800" /> 

2.2. **Modifikācijas neoriģinālajām platformām**

Izmantojot neoriģinālos Arduino moduļus (klonus), bieži vien nav paredzēts speciāls tiltslēgs enerģijas patēriņa samazināšanai. Šādā gadījumā, lai nodrošinātu ilgu akumulatora darbības laiku, ir veicamas divas modifikācijas (skat. attēlu zemāk):

### Veicamās darbības:

1. **Indikācijas diodes atslēgšana:** Jāatlodē barošanas indikācijas gaismas diode vai tās rezistors. Tas pārtrauks gaismas diodes barošanas ķēdi, kas citādi spīdētu visu laiku un lieki tērētu enerģiju.
2. **Sprieguma stabilizatora atslēgšana:** Jāatlodē visa sprieguma stabilizatora mikroshēma vai, kā minimums, tās izejas kontakts (VOUT). Tas ir nepieciešams, jo pat dīkstāvē regulators patērē strāvu, kas ir ievērojama attiecībā pret sensora miega režīmu.

<p align="center">
  <img width="500" alt="Arduino Pro Mini modifikācija" src="https://github.com/user-attachments/assets/520ceb10-3d27-47b8-9a51-c1836603cc23" />
  <br>
  <em>Att. 2.1. Gaismas diodes un sprieguma regulatora noņemšana no Arduino Pro Mini</em>
</p>



> [!CAUTION]
> Šīs darbības prasa precīzu lodēšanu. Uzmanieties, lai nesabojātu blakus esošos celiņus vai mikrokontrollera kājiņas. Ja neesat droši par savām lodēšanas prasmēm, ieteicams izmantot karstā gaisa lodēšanas staciju (Hot Air).


---

## 3.3.2. HC-12 radio moduļa sagatavošana

Līdzīgi kā Arduino plate, arī HC-12 modulis var tikt piegādāts bez uzstādītiem kontaktiem. Šādā gadījumā tie ir jāpielodē pašrocīgi.

### Antenas uzstādīšana
Ja neplānojat izmantot ārējo antenu ar IPEX savienotāju, modulim ir jāpielodē vai nu komplektā iekļautā "atsperveida" antena, vai **173 mm** garš tieva vada gabals (skat. Att. 1.9.).

**Svarīgi faktori maksimālai efektivitātei:**
* **Pozīcija:** Vislabākie rezultāti tiek sasniegti, ja vada antena ir pēc iespējas taisnāka.
* **Izvietojums:** Ja korpuss nav no metāla, antenu var mēģināt izvietot korpusa iekšienē. Ja korpuss ir metāla vai vietas nepietiek, antena jāizvada ārpus tā.
* **Ietekme uz signālu:** Ja antena ir saliekta vai uztīta, jārēķinās, ka maksimālais datu pārraides attālums ievērojami samazināsies.

<p align="center">
  <img src="https://github.com/user-attachments/assets/40bc118d-ea82-4053-a42c-af810d6218b5" width="400" />
  <br>
  <em>Att. 3.1. HC-12 radio modulis ar standarta spirālveida antenu</em>
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/6c044497-cff8-4d7d-a836-c79c5d81839c" width="400" />
  <br>
  <em>Att. 3.2. HC-12 modulis ar vada antenu, uzstādīts sensora PCB platē</em>
</p>

---

## 3.3.3. Barošanas elementu izvēle un uzstādīšana

Šajā sensora modulī kā galvenais barošanas avots ir paredzētas **Litija jonu (Li-ion)** akumulatoru baterijas ar nominālo spriegumu **3.7V** (darba diapazons: $3.0V$ – $4.2V$). Atkarībā no izvēlētā korpusa, tajā iespējams uzstādīt vienu vai divas populārā **18650** formfaktora baterijas.

### Akumulatoru pievienošanas metodes

Atkarībā no pieejamajiem instrumentiem un korpusa specifikas, var izmantot vienu no trim pieejām:

1. **Punktmetināšana (ieteicams):** Šī metode nodrošina vislabāko elektrisko kontaktu, nepārkarsējot pašu bateriju. Ja plānojat lodēt vadus tieši pie baterijas galiem bez speciāliem izvadiem, esiet īpaši uzmanīgi – ilgstošs karstums var neatgriezeniski sabojāt akumulatoru vai izraisīt bīstamu reakciju.
2. **Akumulatori ar rūpnieciski piemetinātiem izvadiem:** Ja punktmetināšana nav pieejama, drošākā alternatīva ir iegādāties baterijas ar jau gatavām metāla plāksnītēm (skat. Att. 1.13. b), pie kurām var viegli un droši pielodēt barošanas vadus.
3. **Bateriju turētāji:** Ja korpusa izmēri to atļauj, ieteicams izmantot speciālus 18650 turētājus (skat. Att. 1.13. c). Tas ir vispraktiskākais risinājums, jo ļauj operatīvi nomainīt akumulatorus bez lodēšanas.

<p align="center">
  <img src="https://github.com/user-attachments/assets/29a3346b-f724-4c5b-9268-43c97b331bcd" width="200" />
  <img src="https://github.com/user-attachments/assets/15abf37d-3f97-4eac-87eb-e8963bd41aa7" width="200" />
  <img src="https://github.com/user-attachments/assets/02457d5d-a8b2-4197-93b7-cd5109652530" width="200" />
  <br>
  <em>Att. 1.13. a) Standarta 18650 baterija; b) Baterija ar kontaktiem; c) 18650 bateriju turētājs</em>
</p>

> [!CAUTION]
> Batterijas ir strāvas avots kuru nevar izslēgt, tas nozīme ka jābūt ļoti uzmanīgam --> tās var izraisīt ugunsgrēku. Esiet ļoti uzmanīgi, kad nelietojat Sensoru korpusu turam Ciet! Kad programmē, lādē vai ieslēdzot lūgums darīt to uz plakanas virsmas, samazinot iespējas izveidot īzsavienojumu.
> Ievērojiet polaritāti! Litija jonu akumulatori ir jutīgi pret īssavienojumiem un nepareizu pieslēgšanu. Pirms akumulatora ievietošanas vai lodēšanas, vēlreiz pārliecinieties par PCB norādītajiem "+" un "-" izvadiem.

---

## 3.3.4. Sensora plates sagatavošana

Nākamais solis ir PCB (iespiedplates) sagatavošana komponentu montāžai.

<p align="center">
  <img src="https://github.com/user-attachments/assets/5e4fbe80-f104-4714-bc72-bf8bcbc9dc5f" width="300" />
  <br>
  <em>Att. 3.1. Jauna, neapstrādāta sensora moduļa PCB plate</em>
</p>

### 1. SMD komponentu pielodēšana

Pirms lielāko moduļu (Arduino, HC-12, utt) uzstādīšanas, obligāti jāsāk ar **SMD komponentu** pielodēšanu. Tās atrodas plates otrā pusē (skat. Att. 3.1).

**Komponentu apzīmējumi uz plates:**
* **Rezistori:** Apzīmēti ar burtu **R** un kārtas numuru (piemēram, *R5-33k* norāda uz 33 kΩ rezistoru).
* **Tranzistori:** Apzīmēti ar burtu **Q**.



Sekojot marķējumam uz plates, pielodējiet visas paredzētās SMD detaļas. Pēc šī soļa pabeigšanas platei jāizskatās tā, kā parādīts attēlā 3.2.

<p align="center">
  <img src="https://github.com/user-attachments/assets/dde8c19c-9dca-4dd9-a8b7-40177deb7884" width="300" />
  <br>
  <em>Att. 3.2. PCB plate ar veiksmīgi uzstādītām SMD komponentēm</em>
</p>

> [!TIP]
> SMD komponentu lodēšanai ieteicams izmantot smalku lodāmura uzgali un lodalvu ar kušņu (flux) pildījumu. Ja iespējams, izmantojiet pinceti detaļu fiksēšanai.

### 2. Kontaktligzdu un džemperu uzstādīšana

Nākamais solis ir pielodēt kontaktligzdas (female headers) Arduino modulim, kā arī barošanas tiltslēga (jumper) kontaktus.

**Uz plates tie ir apzīmēti šādi:**
* **JP7, JP6 un I2C1:** Arduino moduļa savienojuma vietas.
* **J5:** Barošanas izvēles kontakti.

> [!IMPORTANT]
> Uzmanību! Pieslēgvietai **J1** kontakti **NAV** jālodē. Tas ir paredzēts sensoru ievadiem.



#### Izvēle starp kontaktligzdām un tiešo lodēšanu:
Attiecībā uz **JP7, JP6** un **I2C1**, jums ir divas izvēles iespējas:

1. **Kontaktligzdu izmantošana (ieteicams):** Pielodējot kontaktligzdas, Arduino modulis būs viegli izņemams. Tas ir noderīgi, ja nākotnē moduli nepieciešams nomainīt vai pārprogrammēt ārpus plates.
2. **Tiešā lodēšana:** Ja esat pārliecināti par konstrukciju un vēlaties maksimāli zemu moduļa profilu, Arduino var lodēt pa tiešo pie PCB. 

*Ja izvēlēsieties Arduino lodēt pa tiešo, šo soli šobrīd izlaidiet – to aprakstīsim tālākajās instrukcijās.*

<p align="center">
  <img src="" width="400" />
  <br>
  <em>Att. 3.3. PCB plate ar pielodētām kontaktligzdām un J5 kontaktu rindu</em>
</p>
---

## 3.3.5. TP4056 lādēšanas moduļa uzstādīšana

TP4056 lādēšanas modulis ir jāuzstāda plates kreisajā pusē (tālākajā pozīcijā no Arduino). 

**Svarīgi:** Modulis jānovieto tā, lai tā korpuss pilnībā atrastos virs galvenās PCB plates un **B-** kontakts sakristu ar atzīmi **-1** uz pamatplates (skat. Att. 3.4).

<p align="center">
  <img src="" width="400" />
  <br>
  <em>Att. 3.4. Pareiza TP4056 moduļa pozicionēšana</em>
</p>

### Montāžas metodes

Lai nodrošinātu stabilu savienojumu starp lādēšanas moduli un pamatplati, var izmantot vienu no divām metodēm:

1. **Vada gabaliņi:** Izmantot maza šķērsgriezuma cietstieples vadus ar noņemtu izolāciju.
2. **Kontaktu adatas (Ieteicams):** Izmantot standarta kontaktu rindas (pin headers) adatas, kurām noņemtas plastmasas apmales. Šī metode nodrošina labāku mehānisko stabilitāti (skat. Att. 3.5–3.7).



<p align="center">
  <img src="https://github.com/user-attachments/assets/0cbe0f13-0816-43f2-b314-836a5e2209cb" width="200" />
  <img src="https://github.com/user-attachments/assets/0b0da1a3-5349-46aa-a45f-6c826f695b01" width="200" />
  <img src="https://github.com/user-attachments/assets/0d5491d9-4273-430b-82e5-437b3f99567d" width="200" />
  <br>
  <em>Att. 3.5. un 3.6. Moduļa fiksācija un lodēšana, izmantojot kontaktu adatas</em>
</p>

### Izolācija

Kad modulis ir pielodēts, tā virspusi obligāti nepieciešams pārklāt ar izolācijas lenti vai karstumizturīgo Kapton lenti. Tas ir kritiski svarīgi, lai novērstu īssavienojuma risku, kad virsū tiks montēti citi moduļi vai korpusa daļas.

<p align="center">
  <img src="https://github.com/user-attachments/assets/47b390b5-2921-4064-8821-879862756fcf" width="400" />
  <br>
  <em>Att. 3.8. Izolēts lādēšanas modulis</em>
</p>

> [!WARNING]
> Nepietiekama izolācija uz lādēšanas moduļa var izraisīt neatgriezeniskus bojājumus visai sistēmai, tiklīdz tiks pieslēgts akumulators.

### Akumulatora vadu pievienošana

> [!CAUTION]
> Batterijas ir strāvas avots kuru nevar izslēgt, tas nozīme ka jābūt ļoti uzmanīgam --> tās var izraisīt ugunsgrēku. Esiet ļoti uzmanīgi, kad nelietojat Sensoru korpusu turam Ciet! Kad programmē, lādē vai ieslēdzot lūgums darīt to uz plakanas virsmas, samazinot iespējas izveidot īzsavienojumu.
> Ievērojiet polaritāti! Litija jonu akumulatori ir jutīgi pret īssavienojumiem un nepareizu pieslēgšanu. Pirms akumulatora ievietošanas vai lodēšanas, vēlreiz pārliecinieties par PCB norādītajiem "+" un "-" izvadiem.

Pirms turpināt montāžu, pie lādēšanas moduļa izvadiem **B-** un **B+** ir jāpielodē vadi, kas savienosies ar akumulatoru. 

* **B+ (Sarkanais vads):** Pozitīvais pols.
* **B- (Melnais vads):** Negatīvais pols.

Pēc vadu pielodēšanas pārliecinieties, ka lodējuma vietas ir tīras un neizveido īssavienojumu ar blakus esošajiem komponentiem. Tikai pēc tam veiciet iepriekš minēto moduļa izolāciju ar lenti.

---

## 3.3.6. HC-12 radio moduļa uzstādīšana

Sagatavotais HC-12 modulis (skat. Att. 3.9) ir jāievieto un jāpielodē kontaktu rindā, kas atrodas zem Arduino moduļa vietas, tieši blakus **J5** kontaktu rindai (skat. Att. 3.10).

<p align="center">
  <img src="https://github.com/user-attachments/assets/d6885348-0ce7-4d58-8c51-757ec3535442" width="400" />
  <br>
  <em>Att. 3.9. HC-12 modulis pirms uzstādīšanas</em>
</p>

### Montāžas novietojums
HC-12 modulis ir jānovieto tā, lai tā korpuss atrastos virs iepriekš uzstādītā TP4056 lādēšanas moduļa (skat. Att. 3.11). 

<p align="center">
  <img src="https://github.com/user-attachments/assets/ab8adbaa-69f3-43e1-9a6c-b99c97ac8571" width="400" />
  <br>
  <em>Att. 3.10. HC-12 moduļa pieslēgvietas (atzīmētas ar sarkanu)</em>
</p>

> [!IMPORTANT]
> Pirms lodēšanas pārliecinieties, ka TP4056 modulis ir kārtīgi izolēts ar lenti, kā aprakstīts iepriekšējā solī. HC-12 modulis fiziski atradīsies tieši virs tā, tāpēc ciešs kontakts bez izolācijas var izraisīt īssavienojumu.

<p align="center">
  <img src="https://github.com/user-attachments/assets/fdf5f86a-19bf-42da-a91f-711042450277" width="400" />
  <br>
  <em>Att. 3.11. Pareizi ielodēts HC-12 modulis virs lādēšanas plates</em>
</p>

---

---

## 3.3.7. Arduino moduļa uzstādīšana

Atkarībā no iepriekš izvēlētās metodes (skat. sadaļu 3.3.4), Arduino modulis ir vai nu jāievieto ligzdās, vai jāpielodē tieši pie plates.

### Svarīga piezīme par I2C kontaktiem
Neatkarīgi no montāžas veida, īpašu uzmanību pievērsiet diviem atsevišķajiem kontaktiem (I2C rindai), kas atrodas moduļa iekšpusē. Tiem ir precīzi jāieiet tiem paredzētajās vietās uz sensora pamatplates.

#### A variants: Ievietošana kontaktligzdās
Ja izmantojat ligzdas, vienkārši ievietojiet moduli, pārliecinoties, ka visi kontakti (ieskaitot I2C) ir pilnībā nofiksēti.

<p align="center">
  <img src="https://github.com/user-attachments/assets/af85e634-fa5a-4234-b04b-c121139e3fdc" width="400" />
  <br>
  <em>Att. 3.12. Arduino modulis, kas ievietots kontaktligzdās</em>
</p>

#### B variants: Tiešā lodēšana
Ja izvēlējāties moduli lodēt, ievietojiet kontaktu rindas pamatplatē, uzlieciet virsū Arduino moduli un veiciet lodēšanu. Arī šajā gadījumā sekojiet, lai I2C rinda sakristu ar marķējumu uz plates.

<p align="center">
  <img src="https://github.com/user-attachments/assets/e5809b28-b7e1-4bb0-8cd0-eac1a0a90b4d" width="400" />
  <br>
  <em>Att. 3.13. Arduino modulis, kas ielodēts tieši pamatplatē</em>
</p>

---

## 3.3.8. Gatavs Arduino Modulis

<p align="center">
<img src="https://github.com/user-attachments/assets/c5f539fa-05b4-4b9d-af9f-b173b94c58eb" width="600" />
 <br>
  <em>Att. 3.14. Gatavs Arduino modulis, bez sensora</em>
</p>

Apsveicu! Jūs esat pabeiguši arduino moduļa izstrādi. turpinājuma tiek raksturots sensora ievietošana korpusā.

## 3.3.9. Sensora pievienošana un montāža korpusā

Galvenā moduļa plate tagad ir pabeigta. Atliek pievienot izvēlēto sensoru un ievietot visu konstrukciju korpusā.

### Sensora pieslēgšana
Pirms galīgās montāžas korpusā, pievienojiet nepieciešamo sensoru pamatplatei. Sīkāku informāciju par specifisku sensoru pieslēguma shēmām meklējiet šeit:
🔗[Sensoru pieslēgšanas pamācība](https://github.com/Iris-RTU/Iris-2/wiki#4-sensoru-izstr%C4%81de)

### Montāža korpusā
1. **Korpusa sagatavošana:** Noņemiet korpusa apakšējo vāku, viegli pavelkot to uz leju. Šī ir vieta, kur tiks novietots pats sensors.
2. **Baterijas novietojums:** Akumulatoru baterija ir jānovieto tieši virs sensora atvērtā nodalījuma (kompartimenta).
3. **PCB fiksācija:** Ievietojiet sagatavoto PCB plati korpusā un pieskrūvējiet to pie zemākajiem stiprinājuma punktiem.



<p align="center">
  <img src="https://github.com/user-attachments/assets/0d542448-2b30-4cb1-acaa-9b76125360e4" width="400" />
  <br>
  <em>Att. 3.15. Sensora moduļa izvietojums un fiksācija korpusā</em>
</p>

> [!TIP]
> Pirms korpusa vāka aizvēršanas pārliecinieties, ka neviens vads nav iespiests starp korpusa sienām un ka antena ir novietota tā, kā aprakstīts sadaļā 3.3.2.

## 3.4 Programmēšana un iestatījumi

### 3.4.1 Arduino IDE instalēšana

Arduino IDE ir Arduino mikrokontrollera platformu programmas kodu izstrādes un ielādes vide, tāpēc, ja šī programmatūra nav pieejama Jūsu datorā, to nepieciešams uzinstalēt. Lai to veiktu, izpildiet sekojošas darbības:

1. Atveriet pārlūku un dodieties uz: https://www.arduino.cc/en/software
2. Lejupielādējiet un instalējiet Arduino IDE (vēlams versiju 1.x.x, t.i. kādu no pēdējām pirmās paaudzes pēdējām versijām, jo uz tās pamata sagatavota turpmākā instrukcija).

>[!WARNING]
Ir pārbaudītas 1.8.19 un 2.3.8. arduinoIDE versijās, vēlākas versijas iespējams neatbalstīs bibliotēkas, kuras lietotas šajā projektā. 
 
3. Palaidiet Arduino IDE programmatūru pēc tās instalēšanas.

### 3.4.2 Programmas koda bibliotēku sagatavošana

Programmas koda izstrādes laikā tiek izmantotas vairākas ārējās programmas koda bibliotēkas, kuras jāpievieno kopējam bibliotēku sarakstam, lai piedāvātais programmas kods varētu veiksmīgi tikt kompilēts pirms tā ielādes mikrokontrollerī.

Lai to izpildītu, lejuplādējiet piedāvāto zip arhīvu ar sensora moduļa programmas nepieciešamajām [bibliotēkām](https://drive.google.com/drive/u/0/folders/1kyCUKs6VxvA-u88KvY4DDevjheKLM6fv), kā arī moduļa [programatūru](https://github.com/Iris-RTU/Iris-2/blob/main/IRIS2-SENSOR-CODE_2026_09_23.ino). Lai pievienotu augstāk minētās bibliotēkas sekojiet zemāk redzamajām norādēm:

1. Piedāvātajā arhīva .zip mapē atrodiet mapi “libraries”, izpakojiet to un kopējiet tās saturu (mapes ar bibliotēkām) uz:
   - Windows: `Documents\Arduino\libraries\`
   - Mac/Linux: `~/Arduino/libraries/`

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

3. Atvērt `Boards Manager`
   - caur meklētāju atrast `Minicore`
   - piespiest `Install`

<img src="https://github.com/user-attachments/assets/26f0fc69-c714-4541-b44d-4b3d618a2a36" />


*Att. 3.1. Minicore kodols `Boards Manager` iekš Arduino IDE 2.3.10*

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

<img width="800" height="250" alt="WhatsApp Image 2026-09-27 at 10 15 20" src="https://github.com/user-attachments/assets/273b4f2c-db3b-4f07-9b3f-d94a35655476" />

*Att. 3.4. Arduino pro mini programmēšana shēma*

<img width="769" height="572" alt="reala_ieladēšana" src="https://github.com/user-attachments/assets/55a815db-bf30-4bb2-acfe-b8204d51bfbc" />



*Att. 3.5. Arduino Nano mikrokontrollera platforma*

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

1.  Ja vēl nav lejuplādēts sensora moduļa unversālais kods, tad to var lejupielādēt šeit: [Sensoru kods](https://github.com/Iris-RTU/Iris-2/blob/main/IRIS2-SENSOR-CODE_2026_09_23.ino)
2.  Atveriet Arduino IDE programmēšanas vidi.
3.  Izvēlieties: `File` → `Open` un atveriet lejuplādēto `.ino` .

Pēc tam, kad programmas kods ir atvērts Arduino IDE vidē, nepieciešams veikt modifikācijas atbilstoši sensora veidam, kurš tiks izmantots konkrētajā sensora modulī (piedāvātais programmas kods ir universāls priekš visiem paredzētajiem sensoru moduļu veidiem, un prasa tikai atsevišķu iestatījumu izmaiņu veikšanu tajā).

Šim nolūkam koda sākumā ir jāatrod sadaļa ar sensoru iestatījumiem, kas redzama zemāk:

```cpp
// *********************** SENSOR SETTINGS **********************************
char groupID[] = "$aSH";  // $EC   $PH   $TH   $THCO2   $SH   $aSH   $CV   $TEST
char sensID[] = "36";     // 0  1  2  3 .... 59
String defaut_channel = "C100";  //Needs to have all three digits: example Channel 30 = "C030"
long sendPeriodMinutes = 1;
bool system_with_relay = 0;  //enables channel switching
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

>[!WARNING]  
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