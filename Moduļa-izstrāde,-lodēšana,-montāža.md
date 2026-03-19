> [!IMPORTANT]
> **Pirms moduļa montāžas turpināšanas**, lūdzu, pārliecinieties, ka esat veikuši **programmas kodola augšupielādi mikrokontrollerī**.
>
> 🔗 [Kodola augšupielādes procedūra](Programmēšana-un-iestatījumi)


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
🔗 [Sensoru pieslēgšanas pamācība](https://github.com/Iris-RTU/Iris-2/wiki#4-sensoru-izstr%C4%81de)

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

---