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
| Rezistors                                | 100Kom SMD1206                                                                                          | 1      |
| Rezistors                                | 33Kom SMD1206                                                                                           | 1      |
| Tranzistors                              | SMD SOT23 BSS138                                                                                        | 2      |
| Sensors                                  | (atkarībā kurš – TH, THCO2, SH(augsnes mitruma), PH, EC)                                                | 1      |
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

Lai to paveiktu, ir jāizmanto instrukciju pielikumos atrodamais Gerber faila arhīvs [pcb.zip](), pēc kura ražotājs izgatavos nepieciešamo PCB plati.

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
>**Ieteicams izmantot tieši šo oriģinālo platformas versiju**, jo tā ar vienu darbību ir viegli modificējama tās maksimāli energoefektīvam darba režīmam.

[**Vairāk informācija nākamajā pamācībā**]()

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