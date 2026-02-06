> [!IMPORTANT]
> **Pirms moduļa montāžas turpināšanas**, lūdzu, pārliecinieties, ka esat veikuši **programmas kodola augšupielādi mikrokontrollerī**.
>
> 🔗 [Kodola augšupielādes procedūra](Programmēšana-un-iestatījumi)

---

## 3.3.1. Arduino plates sagatavošana

Pirmais solis ir sagatavot Arduino plati uzstādīšanai sensora moduļa iespiedplatē (PCB).

### Montāžas instrukcija

1. **Kontaktu pielodēšana** Ja Arduino plate ir piegādāta bez pielodētiem kontaktiem (skat. attēlu), tie ir jāpielodē pašrocīgi.
   
   <img src="https://github.com/user-attachments/assets/d6251567-4bc6-4604-b133-e4eba7c9758e" width="400" />

   Att. 1.1 Arduino PRO mini mikrokontrollera platforma bez pielodētiem kontaktiem

>[!WARNING] 
>**Neizmantojiet 90 grādu leņķa kontaktus!**
>Lai gan tie bieži ir komplektā, tie padara plati par garu un vēlāk **traucēs moduli ievietot korpusā**.

2. **Energoefektivitātes nodrošināšana**

2.1 **Orģinālajai platformai**

Izmantojot ieteicamo oriģinālo platformas versiju (skat att. zemāk), tās maksimālai darbības energoefektivitātei ir nepieciešams pārliecināties, ka kontakts SJI ir brīvs (atlodēts).

<img src="https://github.com/user-attachments/assets/5739ad8b-c8c0-45a3-a4ca-945c2acda1a9" />

*Att. 2.1 Oriģinālā Arduino PRO mini mikrokontrollera platforma*

Tas atslēdz barošanas shēmas daļu (skat. att. zemāk) un indikācijas gaismas diodi no mikrokontrollera, tādējādi barojot mikrokontrolleri caur Vcc kontaktu mikrokontrollera dziļā miega režīmā tiek iegūta maksimālā visas mikrokontrollera platformas shēmas darbības energoefektivitāte bez liekiem patērētājiem.

<img src="https://github.com/user-attachments/assets/be8cf183-ab86-45d1-a80c-436fd7b4b1f5" /> 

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

