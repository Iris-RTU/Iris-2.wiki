 # 4.3 - PH sensors 
[ātrā pieeja PH kalibrācijai](pH-Sensora-kalibracija)

PH sensors mēra zemes skābumu/sārmu. 



## Instrukcija kā izveidot pH sensoru

### BOMs

**Tabula**

**Komponenšu saraksts**

| Komponente | Modelis/nomināls | Skaits |
| :--- | :--- | :--- |
| Ph Sensors | Atlas Scientific ENV-30-pH Consumer Grade pH Probe | 1 |
| Sensoru bloks | iepriekš izveidots sensora bloks | 1 |
| Rezistors | 1460 kΩ (nevajag precīzu, lai abi ir proporcionāli) | 1 |
| Rezistors | 819 kΩ | 1 |
| Vadi | Datu vadi (22 gauge jeb 0.6mm^2) 1m | 3 |


# Sensora izveide, pirmā kalibrācija

pH sensora izveidei tiek izmantots Atlas Scientific ražotāja probes komplekts "Consumer Grade" (1.att.).

<img src="https://github.com/user-attachments/assets/4df1bd86-1371-4c75-8bfd-c10a628bc5ea" />

*1.att. Kaste, kurā nāk pH probe*

<img src="https://github.com/user-attachments/assets/653d5429-a14c-4b72-b8a0-4fcf46002fdd" />

*2.att. pH probes komplekta saturs*

**1.solis** - ņemam sarkano printēto plati, nolasa ķīmiski-elektriskos datus no pH probes (2.att. 4.detaļa).

<img src="https://github.com/user-attachments/assets/12ec6515-a50a-4bba-978a-71d8b7ed780c" />

*3.att. Atlas Scientific pH lasīšanas plate*

**2.solis** - ar rokām, vai knīpstangām novelkam melnās plastmasas uzmavas no plates kontaktiem

<img src="https://github.com/user-attachments/assets/d9d93ce8-d901-411f-ba97-f62c8de8cd68" />

*4.att. Atlas Scientific pH lasīšanas plate bez plastmasas uzmavām*

<img src="https://github.com/user-attachments/assets/9c8431e9-59b7-4a7d-ad7c-fc630fbd3b7a" />

*5.att. Kontaktu izlodēšanas veids*

**3.solis** - lodējam esošos kontaktus pa vienam ārā - sildot ar lodāmuru no vienas puses, ar knaiblītēm/pinceti viegli velkam kontaktus ārā (NEDRĪKST VILKT AR SPĒKU - kārtīgi uzsildot kontaktu, tas pats nokustās un ir viegli izvilkt ārā

<img src="https://github.com/user-attachments/assets/27edd0b6-642a-4d21-b0e7-f12ad290c0c9" />

*6.att. Atlas Scientific pH lasīšanas plate ar izlodētiem kontaktiem*

**4.solis** - ņemam komplektā ietilpstošos vadiņus (2.att. 2.detaļa), nokniebjam nost galus līdz ar melnajiem plastmasu uzgaļiem un notīrām katra vadiņa izolāciju no galiem aptuveni 0,5 cm

<img src="https://github.com/user-attachments/assets/02a9bf42-a804-4108-99e2-c3c89335dde8" />

*7.att. Komplektā ietilpstošie vadiņi pēc galu nokniebšanas un izolācijas attīrīšanas*

<img src="https://github.com/user-attachments/assets/a3829f73-2569-4e26-8cbe-710a641ac44b" />

*8.att. Pielodētie vadiņi pie Atlas Scientific pH lasīšanas plates*

**5.solis** - tikko lodēšanai sagatavotos vadiņus pielodējam pie Atlas Scientific pH lasīšanas plates tajās pašās vietās, no kurienes tika izlodēti metāliskie kontakti

<img src="https://github.com/user-attachments/assets/8e529851-3b11-4a36-8805-3fddab1bbf57" />

*9.att. Arduino Pro Mini mikrokontrolleris (MK)*

**6.solis** - ja Jūsu Arduino Pro Mini MK nav uzreiz uzlodēti tādi metāliski kontakti, ko Jūs tik tikko izlodējāt no Atlas Scientific pH lasīšanas plates, 9.att. norādītajā vietā, tad ņemiet pH probes komplektā esošos kontaktus (2.att. 3. detaļa) un pielodējiet tos pie Jūsu MK kā redzams 10. attēlā - uzlodējot 5 kontaktus, izlaižam "DTR" kontaktu uz MK plates

<img src="https://github.com/user-attachments/assets/3dabeaf8-fa62-41f8-9253-8e9613d27c5d" />

*10.att. Arduino Pro Mini mikrokontrolleris (MK)*

<img src="https://github.com/user-attachments/assets/39d83f56-6a80-46dc-b9bf-49d9fdf71d89" />

*11.att. pH sensoram nepieciešamie rezistori*

**7.solis** - tālāk mums ir nepieciešami 2 rezistori - viens ar 1460 kΩ un otrs ar 819 kΩ pretestību (11.att.). Drīkst izmantot arī cita nomināla rezistorus, bet galvenais ir, lai to savstarpējā attiecība būtu viena un tā pati! Un katrs rezistors būtu ar vismaz 10 kΩ pretestību.

<img src="https://github.com/user-attachments/assets/b42beb35-51d0-424a-8ba8-061107ad7303" />

*12.att. pH sensora rezistoru savstarpējā salodēšana*

**8.solis** - katra rezistora vienu galu savijam kopā un salodējam, lai starp tiem veidotos elektrisks kontakts (12.att.) un 12.att. ar sarkano kvadrātu atzīmētais gals būtu vismaz 0,5cm garš, jo mums to vajadzēs lodēt pie plates nākamajos soļos

<img src="https://github.com/user-attachments/assets/df080f73-881d-44c5-86f0-a8d6a7ff41ab" />

*13.att. pH sensora lodēšanas darbi*

<img src="https://github.com/user-attachments/assets/cf5ce9fd-4796-436e-b645-0064cef9b6a4" />

*14.att. Rezistoru pielodēšanas shēma pie pH nolasīšanas plates*

**9.solis** - ņemam iepriekš pielodēto pie pH nolasīšanas plates vadiņu otrus galus (8.att.) un lodējam tos klāt pie rezistoru otriem galiem (13.att.) tā, lai veidotos 14.att. redzamais savienojums

<img width="679" height="356" alt="image" src="https://github.com/user-attachments/assets/834f01b1-78a6-4bc8-a232-e9233c146e53" />

*15.att. pH plates pielodēšana pie vadības plates*

<img src="https://github.com/user-attachments/assets/30c690fb-3acb-47ab-99ff-505338a09f6f" />

*16.att. Elektriskais savienojums starp vadības plati un Atlas Scientific pH lasīšanas plati*

**10.solis** - pielodējam 13.attēla redzamos 3 galus pie vadības plates, lai atbilstoši starp vadības plati un Atlas Scientific pH lasīšanas plati veidotos tāds savienojums, kā norādīts 16.attēlā. (Rezultāts redzams 15.attēlā)

<img src="https://github.com/user-attachments/assets/51e8c1a1-4b8f-4fb7-8fa5-30a3fdb4b15f" />

*17.att. Pieskrūvējam pH probi*

**11.solis** - pie Atlas Scientific pH nolasīšanas plates pieskrūvējam pH probi (2.att. 1.detaļa) kā redzams 17.attēlā

<img src="https://github.com/user-attachments/assets/6927e94f-e43b-4ea8-8fa1-83122924f794" />

*18.att. Arduino Pro Mini programmators*

**12.solis** - ņemam Arduino Pro Mini programmatoru, savienotāj-vadiņus un uzspraužam tos uz kontaktiem RXD, TXD, GND (kontakts +5V nav nepieciešams)

<img src="https://github.com/user-attachments/assets/0396cc23-91d4-4b0d-b2fd-5695d619fca4" />

*19.att. Pieslēdzam programmatoru pie MK*

**13.solis** - ieliekam MK atpakaļ uz vadības plates un pieslēdzam barošanu vadības platei no baterijām (ja tas nav bijis izdarīts iepriekš) (19.att. sarkanais kvadrāts)

<img src="https://github.com/user-attachments/assets/15576454-746b-4fec-a10d-05558d55a518" />

*20.att. Arduino Pro Mini un programmatora savstarpējais savienojums*

**14.solis** - 12.soļa savienotāj-vadiņu otros galus piespraužam tā, lai veidotos 20.attēlā redzamais savienojums

<img src="https://github.com/user-attachments/assets/a1a8f642-d9b3-4c6d-b09f-bf1629baf3cb" />

*21.att. Iespraužam programmatoru datora USB portā*

**15.solis** - iespraužam programmatoru datora USB portā

**16.solis** - instalējam pH sensora bibliotēku. Atveram doto mapi ar nosaukumu "pH_analog", tālāk dubultklikšķis uz "libraries", un redzamo mapi ar nosaukumu "atlas_surveyor" ir nepieciešams iekopēt Arduino datorprogrammas mapē "libraries" (atrodam, kur ir instalēta Arduino datorprogramma - "Mans Dators / My PC" tālāk "Dokumenti / Documents" tālāk "Arduino" un tālāk ir jābūt redzamai "libraries" mapei, kurā nepieciešams iekopēt "atlas surveyor" mapi).

**17.solis** - Tālāk ar dubultklikšķi atveram "atlas_surveyor" mapi, tālāk "Examples", tālāk "pH_kalibracija", un visbeidzot atveram failu ar nosaukumu "pH_kalibracija.ino"

<img src="https://github.com/user-attachments/assets/620dda25-8b06-41c1-a89c-3cdc123564aa" />

*22.att. Arduino datorprogrammas iestatījumi*

**18.solis** - Arduino datorprogrammā pie "rīkiem", jeb angliski "tools" veicam sekojošus iestatījumus (22.att.)

<img src="https://github.com/user-attachments/assets/f37b7bc2-f426-416d-83d1-344e7ba892f7" />

*23.att. Ielādēt kodu mikrokontrollerī*

**19.solis** - Arduino datorprogrammā spiežam ielādēt kodu - kreisajā augšējā stūrī (23.att.) un turam pogu uz Arduino MK (10.att.), kolīdz Arduino datorprogrammā apakšējā labajā stūrī koda ielādes process sasniegs aptuveni 90% (24.att. 1.punkts) - atlaižam Arduino MK pogu

<img src="https://github.com/user-attachments/assets/90a9e887-d8f5-44f2-99cb-095da628b1aa" />

*24.att. Seriālā monitora atvēršana*

**20.solis** - Arduino datorprogrammā spiežam atvērt seriālo monitoru (24.att. 2.punkts)

<img src="https://github.com/user-attachments/assets/4f387be3-5928-4973-876e-61e10bbc7c08" />

*25.att. Seriālā monitora iestatījumi*

**21.solis** - Veicam seriālā monitora iestatījumus atbilstoši 25.attēlam

<img src="https://github.com/user-attachments/assets/5a006b96-e624-4e7d-99f2-0ad2a2d68234" />

*26.att. Komplekta kalibrācijas šķīdumi*

**22.solis** - Sagatavojam kalibrācijas šķīdumus, kas ir nākuši komplektā ar sensoru

<img src="https://github.com/user-attachments/assets/2f761123-c52d-408f-a8c7-a7c66620dc82" />

*27.att. Sagatavojam pH sensora probi kalibrēšanai*

**23.solis** - Izņemam pH sensora probi no tūbiņas ar šķīdumu, kurā ir nākusi probe. Noskalojam to ar tīru ūdeni, noslaukām ar tīru salveti.

<img src="https://github.com/user-attachments/assets/1b75f3ab-1055-4d86-836b-32ba59e90f01" />
<img src="https://github.com/user-attachments/assets/a44fd65a-2d06-4b93-aa50-4aaf4eb7b4ad" />

*28.att. pH sensora kalibrēšana pie šķīduma ar pH vērtību 7.00*

**24.solis** - Izņemam pH šķīdumu ar vērtību 7.00 (28.att. (a)) no komplekta ar kalibrācijas šķīdumiem (26.att.). Atveram to un iemērcam tajā pH probi līdz galam. Atstutējam šķīduma paciņu ar sensoru pret kaut ko un uzgaidām aptuveni 30-60 sekundes līdz redzamie mērījumi uz datora ir stabilizējušies.

<img src="https://github.com/user-attachments/assets/4ce0e353-06e9-44e5-83ed-7182976ea268" />

*29.att. Sensora kalibrēšana pie pH=7.00*

**25.solis** - Kolīdz ir pagājušas 30-60 sekundes pēc probes iemērkšanas šķīdumā un dati nostabilizējušies, seriālajā monitorā rakstam "CAL,7" un spiežam "Enter" (29.att.)

**26.solis** - Izņemam probi no maisiņa ar šķīdumu, noskalojam ar tīru ūdeni un noslaukam ar tīru salveti.

<img src="https://github.com/user-attachments/assets/9d3e812d-0799-4901-a296-c7b653ba5d14" />
<img src="https://github.com/user-attachments/assets/4fe61485-1f33-4174-b84a-9f200abe73bb" />

*30.att. pH sensora kalibrēšana pie šķīduma ar pH vērtību 4.00*

**27.solis** - Izņemam pH šķīdumu ar vērtību 4.00 (30.att. (a)) no komplekta ar kalibrācijas šķīdumiem (26.att.). Atveram to un iemērcam tajā pH probi līdz galam. Atstutējam šķīduma paciņu ar sensoru pret kaut ko un uzgaidām aptuveni 30-60 sekundes līdz redzamie mērījumi uz datora ir stabilizējušies.

<img src="https://github.com/user-attachments/assets/b1cabdf0-e48e-4dc8-938e-1b7c0723a1e0" />

*31.att. Sensora kalibrēšana pie pH=4.00*

**28.solis** - Kolīdz ir pagājušas 30-60 sekundes pēc probes iemērkšanas šķīdumā un dati nostabilizējušies, seriālajā monitorā rakstam "CAL,4" un spiežam "Enter" (31.att.)

**29.solis** - Izņemam probi no maisiņa ar šķīdumu, noskalojam ar tīru ūdeni un noslaukam ar tīru salveti.

<img src="https://github.com/user-attachments/assets/44809a2e-fedc-4da9-ba3f-40aa8af25c0e" />
<img src="https://github.com/user-attachments/assets/cd5f7d2f-ba76-42f9-a0b1-7b1bd2a3b07d" />

*32.att. pH sensora kalibrēšana pie šķīduma ar pH vērtību 10.00*

**30.solis** - Izņemam pH šķīdumu ar vērtību 10.00 (32.att. (a)) no komplekta ar kalibrācijas šķīdumiem (26.att.). Atveram to un iemērcam tajā pH probi līdz galam. Atstutējam šķīduma paciņu ar sensoru pret kaut ko un uzgaidām aptuveni 30-60 sekundes līdz redzamie mērījumi uz datora ir stabilizējušies.

<img src="https://github.com/user-attachments/assets/09a9ee72-ff95-49e0-a532-a8a92572c407" />

*33.att. Sensora kalibrēšana pie pH=10.00*

**31.solis** - Kolīdz ir pagājušas 30-60 sekundes pēc probes iemērkšanas šķīdumā un dati nostabilizējušies, seriālajā monitorā rakstam "CAL,10" un spiežam "Enter" (33.att.)

**32.solis** - Izņemam probi no maisiņa ar šķīdumu, noskalojam ar tīru ūdeni un noslaukam ar tīru salveti.

**33.solis** - Iemērcam probi atpakaļ tūbiņā ar šķīdumu, kurā probe tika atsūtīta un aizskrūvējam to.

**SVARĪGI!** pH probi nedrīkst atstāt sausumā uz ilgu laiku. Ja tā netiek izmantota mērījumiem, tad to ir jāiemērc atpakaļ tūbiņā ar šķīdumu, kurā probe tika atsūtīta. Vai arī jebkādā citā šķīdumā, bet galvenais - lai probe ilgstoši neatrastos sausumā.

<img src="https://github.com/user-attachments/assets/5ee86d83-c0ed-451a-a1dc-33fa7582d1a9" />

*34.att. Universālā koda iestatījumi*

**34.solis** - Kolīdz sensors ir nokalibrēts, atveram universālo kodu un koda 22. un 23. rindiņās mainām tā, lai tās atbilstu 34.attēlam. "groupID[]" mainīgais uzdot sensora veidu, tāpēc aiz vienādības zīmes rakstām "$PH", bet "sensID[]" mainīgais uzdot sensora kārtas skaitli, tāpēc aiz vienādības zīmes rakstām "10", jo tas ir mūsu pirmais sensors. Ja Jūs siltumnīcā veidosiet vairākus šādus sensorus, tad katram "sensID[]" ir jāuzdod sava vērtība - savs kārtais skaitlis, lai tie savstarpēji nesakristu.

**35.solis** - Veicam universālā koda ielādi tā pat, kā to darījām ar kalibrācijas kodu (18.-19. soļi).

**36.solis** - Kolīdz kods ir veiksmīgi ielādēts, atvienojam Arduino MK no programmatora

<img src="https://github.com/user-attachments/assets/7b59e579-7fbe-40dc-a651-2637c0b7d19c" />

*35.att. Korpusa sagatavošana*

**37.solis** - Tālāk ņemam korpusu un izurbjam caurumu korpusa apakšējā detaļā (35.att.) tādu, lai pa to varētu izvilkt sensora vadu (36.att.)

<img src="https://github.com/user-attachments/assets/76986e1a-9334-4851-a985-58016d7ef358" />

*36.att. Korpusa sagatavošana*

<img src="https://github.com/user-attachments/assets/9e5c7dfc-0ffb-43d0-b2b4-e37a0707df96" />

*37.att. Sensora plates nostiprināšana*

**38.solis** - Tālāk uz sensora plates otrās puses uzlīmējam divpusējo līmlentu (37.att.)

<img src="https://github.com/user-attachments/assets/328a0894-27fe-40be-ad8a-7bd789a9ea6c" />

*38.att. Sensora plates nostiprināšana*

**39.solis** - Tālāk nostiprinām sensora plati uz pretējās korpusa puses (attiecībā pret vadības plati) (38.att.)

**40.solis** - Kolīdz sensora plate nostiprināta, taisām korpusu ciet un aizskrūvējam ar tā komplektā esošajām skrūvēm.

**41.solis** - Sensors gatavs

# ekspluatācijas procesa apraksts
Sensoram nepieciešams sekot tām pašām instrukcijām kā Sensoru moduļu izveidē. Negremdēt ūdenī, turēt pieciešamā augstumā un orientācijā. Ik pa laikam ir nepieciešams veikt kalibrāciju, kur var sekot 14. līdz 33. solim.

# 4.4 EC sensors

[EC sensora kalibrācijas īsceļš ](EC-Kalibrēšana-rutīna)


## apraksts
EC Sensors Mēra jonu (sāls) apjomu zemē. Var noteikt nitrātu koncentrāciju zemē. Ar šo sensoru var noskaidrot vai ir jāmēslo zeme.
[Atlas scientific ir labs ziņojums par EC](https://atlas-scientific.com/blog/soil-electrical-conductivity/)

## BOM
| Komponente | Modelis/nomināls | Skaits |
| :--- | :--- | :--- |
| EC Sensors | Atlas Scientific ENV-40-EC-K0.1 komplekts| 1 |
| Sensoru bloks | iepriekš izveidots sensora bloks | 1 |
| Vadi | Datu vadi (22 gauge jeb 0.6mm^2) 5-10cm | 4 |

## Instrukcija kā izveidot elektriskās vadītspējas (EC) sensoru

## 1. EC - elektriskās vadītspējas sensorshttps://atlas-scientific.com/blog/soil-electrical-conductivity/

Elektriskās vadītspējas (EC) sensora izveidei tiek izmantots Atlas Scientific ražotāja probes komplekts K0.1.

<img src="https://github.com/user-attachments/assets/eafcbf29-a0cf-4a39-8eac-1e632a3bc681" />

*4.4.1.att. Kaste, kurā nāk EC probe*

<img src="https://github.com/user-attachments/assets/20cdbf7a-b6ea-4dad-b6bb-025fdf754c1e" />

*4.4.2.att. EC probes komplekta saturs*

**1.solis** - ņemam violeto printēto plati, kas elektriski izolē mērīšanas ķēdi no apkārtējiem traucējumiem (1.2.att. 4.detaļa).

<img src="https://github.com/user-attachments/assets/79585889-b09d-43e5-9b09-2bb04c8306c7" />

*4.4.3.att. Atlas Scientific elektriskās izolācijas plate*

**2.solis** - ar rokām, vai knīpstangām novelkam melnās plastmasas uzmavas no plates kontaktiem

<img src="https://github.com/user-attachments/assets/a767d3e2-8c67-4fa7-b6c2-717dd05fab93" />

*4.4.4.att. Atlas Scientific elektriskās izolācijas plate bez plastmasas uzmavām*

<img src="https://github.com/user-attachments/assets/12838488-649c-4176-94b6-ecddeb28da84" />

*4.4.5.att. Kontaktu izlodēšanas veids*

**3.solis** - lodējam esošos kontaktus pa vienam ārā - sildot ar lodāmuru no vienas puses, ar knaiblītēm/pinceti viegli velkam kontaktus ārā (NEDRĪKST VILKT AR SPĒKU - kārtīgi uzsildot kontaktu, tas pats nokustās un ir viegli izvilkt ārā

<img src="https://github.com/user-attachments/assets/ad7a2b17-fdd9-4a4c-ae7e-0d47dadf0c78" />

*4.4.6.att. Atlas Scientific elektriskās izolācijas plate ar izlodētiem kontaktiem*

<img src="https://github.com/user-attachments/assets/d49fb446-eb48-4555-903e-98f89bea9d00" />

*4.4.7.att. Komplektā ietilpstošie vadiņi*

**4.solis** - ņemam komplektā ietilpstošos vadiņus (1.2.att. 2.detaļa), nokniebjam nost galus līdz ar melnajiem plastmasu uzgaļiem un notīrām katra vadiņa izolāciju no galiem aptuveni 0,5 cm

<img src="https://github.com/user-attachments/assets/4ea137b3-5cc8-466b-8a15-21b05d167ff6" />

*4.4.8.att. Komplektā ietilpstošie vadiņi pēc galu nokniebšanas un izolācijas attīrīšanas*

<img src="https://github.com/user-attachments/assets/2008c717-2067-48f2-a2b2-bc472448a25b" />

*4.4.9.att. Pielodētie vadiņi pie Atlas Scientific elektriskās izolācijas plates*

**5.solis** - tikko lodēšanai sagatavotos vadiņu pielodējam pie Atlas Scientific elektriskās izolācijas plates tajās pašās vietās, no kurienes tika izlodēti metāliskie kontakti (OFF kontaktu izlaižam, jo tas mums nebūs nepieciešams)

<img src="https://github.com/user-attachments/assets/77e6c57c-fa32-413f-b42c-ee9a6c4bd4ab" />

*4.4.10.att. Arduino Pro Mini mikrokontrolleris (MK)*

**6.solis** - ja Jūsu Arduino Pro Mini MK nav uzreiz uzlodēti tādi metāliskie kontakti, ko Jūs tik tikko izlodējāt no Atlas Scientific elektriskās izolācijas plates, 4.4.10.att. norādītajā vietā, tad ņemiet EC sensora komplektā esošos kontaktus (4.4.2.att. 3. detaļa) un pielodējiet tos pie Jūsu MK kā redzams 4.4.11. attēlā - uzlodējot 5 kontaktus, izlaižam "DTR" kontaktu uz MK plates

<img src="https://github.com/user-attachments/assets/70a01cbe-8a3e-43cb-bc4c-c98aa0fb043b" />

*4.4.11.att. Arduino Pro Mini mikrokontrolleris (MK)*

<img src="https://github.com/user-attachments/assets/6ff2c2e5-4cec-41e8-b4da-b6bef58401df" />

*4.4.12.att. Elektriskais savienojums starp vadības plati un Atlas Scientific elektriskās izolācijas plati*

**7.solis** - pielodējam 4.4.8.attēla vadiņu otros galus pie vadības plates, lai atbilstoši starp vadības plati un Atlas Scientific elektriskās izolācijas plati veidotos tāds savienojums, kā norādīts 
4.4.12.attēlā

<img src="https://github.com/user-attachments/assets/1edee658-c84d-4fe6-8904-3e64dbe73b5b" />

*4.4.13.att. Vadiņu pielodēšanas pie vadības plates rezultāts*

<img src="https://github.com/user-attachments/assets/344fde38-76d8-438d-b5a4-b7860fff0b07" />

*4.4.14.att. Pieskrūvējam EC probi*

**8.solis** - pie Atlas Scientific elektriskās izolācijas plates pieskrūvējam EC probi (4.4.2.att. 1.detaļa)

<img src="https://github.com/user-attachments/assets/2aaf0ab4-d474-4b64-a32c-f5fd1af02dfe" />

*4.4.15.att. Uzliekam sensora plati*

**9.solis** - uz Atlas Scientific elektriskās izolācijas plates, atbilstoši 1.15.attēlam, uzliekam sensora plati (4.4.2.att. 5.detaļa)

<img src="https://github.com/user-attachments/assets/654df436-fd34-484d-b7f4-1044fd52da81" />

*4.4.16.att. Arduino Pro Mini programmators*

**10.solis** - ņemam Arduino Pro Mini programmatoru, savienotāj-vadiņus un uzspraužam tos uz kontaktiem RXD, TXD, GND (kontakts +5V nav nepieciešams)

<img src="https://github.com/user-attachments/assets/1974b798-c527-4448-a857-ca919cc4a0ce" />

*4.4.17.att. Pieslēdzam programmatoru pie MK*

**11.solis** - ieliekam MK atpakaļ uz vadības plates un pieslēdzam barošanu vadības platei no baterijām (ja tas nav bijis izdarīts iepriekš) (4.4.17.att. sarkanais kvadrāts)

<img src="https://github.com/user-attachments/assets/28dad9ea-13c5-4216-8889-981d3a7dfd1e" />

*4.4.18.att. Arduino Pro Mini un programmatora savstarpējais savienojums*

**12.solis** - 10.soļa savienotāj-vadiņu otros galus piespraužam tā, lai veidotos 4.4.18.attēlā redzamais savienojums

<img src="https://github.com/user-attachments/assets/e52bdb4f-76dd-4128-83cd-70b21f7aeffe" />

*4.4.19.att. Iespraužam programmatoru datora USB portā*

**13.solis** - iespraužam programmatoru datora USB portā

**14.solis** - ar Arduino datorprogrammu atveram EC sensora kalibrācijas kodu "EC_kalibr_kods.ino"

<img src="https://github.com/user-attachments/assets/5e5a966c-acb8-4b6d-b500-f0b9a77bc230" />

*4.4.20.att. Arduino datorprogrammas iestatījumi*

**15.solis** - Arduino datorprogrammā pie "rīkiem", jeb angliski "tools" veicam sekojošus iestatījumus (4.4.20.att.)

<img src="https://github.com/user-attachments/assets/0c5cc540-81ec-474e-b360-399d5d2a7737" />

*4.4.21.att. Ielādēt kodu mikrokontrollerī*

**16.solis** - Arduino datorprogrammā spiežam ielādēt kodu - kreisajā augšējā stūrī (4.4.21.att.) un turam pogu uz Arduino MK (4.4.11.att.), kolīdz Arduino datorprogrammā apakšējā labajā stūrī koda ielādes process sasniegs aptuveni 90% (4.4.22.att. 1.punkts) - atlaižam Arduino MK pogu

<img src="https://github.com/user-attachments/assets/18c56cc4-7c5d-40cd-b240-3b5c072d532d" />

*4.4.22.att. Seriālā monitora atvēršana*

**17.solis** - Arduino datorprogrammā spiežam atvērt seriālo monitoru (4.4.22.att. 2.punkts)

<img src="https://github.com/user-attachments/assets/98b9f745-7f2a-4d7e-9fb1-f7cab13b5194" />

*4.4.23.att. Seriālā monitora iestatījumi*

**18.solis** - Veicam seriālā monitora iestatījumus atbilstoši 4.4.23.att. 1.punktam

**19.solis** - Seriālā monitora augšā rakstam "C,0" un spiežam "Enter" 4.4.23.att. 2.punkts - tas apturēs sensora mērījumus

<img src="https://github.com/user-attachments/assets/af74f5cb-e2ce-4f08-9c43-bedb20d51346" />

*4.4.24.att. Sensora iestatījumi*

**20.solis** - Seriālā monitora augšā rakstam "K,0.1" un spiežam "Enter" 4.4.24.att. - tas iestatīs atbilstošo sensora probi

<img src="https://github.com/user-attachments/assets/20be3e69-d58c-483a-b0a7-438cb6ad0c06" />

*4.4.25.att. Sensora iestatījumi*

**21.solis** - Seriālā monitora augšā rakstam "O,TDS,0" un spiežam "Enter" 4.4.25.att. - tas apturēs vienu no liekajiem mērījumiem

<img src="https://github.com/user-attachments/assets/e89fd0ff-e80d-4427-9404-268f7b0f8a66" />

*4.4.26.att. Sensora iestatījumi*

**22.solis** - Seriālā monitora augšā rakstam "O,S,0" un spiežam "Enter" 4.4.26.att. - tas apturēs vienu no liekajiem mērījumiem

<img src="https://github.com/user-attachments/assets/927bf63d-eb36-4948-ab32-854ee1be550c" />

*4.4.27.att. Sensora iestatījumi*

**23.solis** - Seriālā monitora augšā rakstam "O,SG,0" un spiežam "Enter" 4.4.27.att. - tas apturēs vienu no liekajiem mērījumiem

<img src="https://github.com/user-attachments/assets/43f348ea-4772-4ac3-96cc-e38e274ccbac" />

*4.4.28.att. Sensora iestatījumi*

**24.solis** - Seriālā monitora augšā rakstam "C,1" un spiežam "Enter" 4.4.28.att. - tas atsāks sensora mērījumus ik pēc 1 sekundes

<img src="https://github.com/user-attachments/assets/8e814e20-30a0-45a6-9095-2ff2906c1c23" />

*4.4.29.att. Komplekta kalibrācijas šķīdumi*

**25.solis** - Sagatavojam kalibrācijas šķīdumus, kas ir nākuši komplektā ar sensoru

<img src="https://github.com/user-attachments/assets/6db63b7a-300b-4ba9-ae74-e58202f56916" />

*4.4.30.att. Sausa sensora probe*

<img src="https://github.com/user-attachments/assets/f1bb5081-712b-4bf5-a3c4-0b71d38233bd" />

*4.4.31.att. Sensora sausā kalibrēšana*

**26.solis** - Sensora probi pagaidām nekur nemērcam, bet atstājam uz galda (kā 4.4.30.att.), un seriālajā monitorā rakstam "Cal,dry" un spiežam "Enter" (4.4.31.att.)

<img src="https://github.com/user-attachments/assets/a6ad75db-5adf-4ddb-919f-7804df36fa07" />

*4.4.32.att. Sensora kalibrēšana pie 84 µS*

<img src="https://github.com/user-attachments/assets/4aba7079-6d7a-4d10-9a97-632594645eb6" />

*4.4.33.att. Sensora kalibrēšana*

**27.solis** - Kolīdz sensors ir nokalibrēts pie sausa režīma, iemērcam sensoru 84 µS šķīdumā (4.4.32.att.), uzgaidām kādas 20-30 sekundes līdz mērījumi nostabilizējas, un tad seriālajā monitorā rakstam "Cal,low,84" un spiežam "Enter" (1.33.att.)

<img src="https://github.com/user-attachments/assets/59dda6bd-0476-41ae-bf66-871bd04ea2aa" />

*4.4.34.att. Sensora kalibrēšana pie 1413 µS*

<img src="https://github.com/user-attachments/assets/40ddd517-511b-417f-84f0-98d42f8efe86" />

*4.4.35.att. Sensora kalibrēšana*

**28.solis** - Kolīdz sensors ir nokalibrēts pie 84 µS šķīduma, sensoru izņemam no šķīduma, noskalojam ar parastu ūdeni un noslaukam. Pēc tam iemērcam sensoru 1413 µS šķīdumā (4.4.34.att.), pagaidām 20-30 sekundes līdz mērījumi nostabilizējas, un tad seriālajā monitorā rakstam "Cal,high,1413" un spiežam "Enter" (4.4.35.att.)

<img src="https://github.com/user-attachments/assets/f5ea6d66-fb53-46c6-a913-dbf2d3b85982" />

*4.4.36.att. Sensora iestatījumi*

**29.solis** - Kolīdz sensors ir nokalibrēts pie 1413 µS šķīduma, sensoru izņemam no šķīduma, noskalojam ar parastu ūdeni un noslaukam. Pēc tam apturam sensora mērījumus - seriālajā monitorā rakstam "C,0" un spiežam "Enter" (4.4.36.att.)

<img src="https://github.com/user-attachments/assets/504b9758-6962-4f66-8a04-e535e7b66fca" />

*4.4.37.att. Sensora iestatījumi*

**30.solis** - Pēdējais sensora iestatījums - seriālajā monitorā rakstam "*OK,0" un spiežam "Enter" (4.4.37.att.), tas atspējos sensora atbildes ziņas

<img src="https://github.com/user-attachments/assets/b8838954-5fdc-4726-809c-3728d80d0117" />

*4.4.38.att. Universālā koda iestatījumi*

**31.solis** - Kolīdz sensors ir nokalibrēts un iestatījumi iestatīti, atveram universālo kodu un koda 22. un 23. rindiņās mainām tā, lai tās atbilstu 1.38.attēlam. "groupID[]" mainīgais uzdot sensora veidu, tāpēc aiz vienādības zīmes rakstām "$EC", bet "sensID[]" mainīgais uzdot sensora kārtas skaitli, tāpēc aiz vienādības zīmes rakstām "0", jo tas ir mūsu pirmais sensors. Ja Jūs siltumnīcā veidosiet vairākus šādus sensorus, tad katram "sensID[]" ir jāuzdod sava vērtība - savs kārtais skaitlis, lai tie savstarpēji nesakristu.

**32.solis** - Veicam universālā koda ielādi tā pat, kā to darījām ar kalibrācijas kodu (15.-16. soļi).

**33.solis** - Kolīdz kods ir veiksmīgi ielādēts, atvienojam Arduino MK no programmatora

<img src="https://github.com/user-attachments/assets/e7c05bac-5243-47bc-aa8a-8bf385910bb6" />

*4.4.39.att. Korpusa sagatavošana*

**34.solis** - Tālāk ņemam korpusu un izurbjam caurumu korpusa apakšējā detaļā (1.39.att.) tādu, lai pa to varētu izvilkt sensora vadu (4.4.40.att.)

<img src="https://github.com/user-attachments/assets/cd41d31f-f2f1-48f7-85bb-c03815d35235" />

*4.4.40.att. Korpusa sagatavošana*

<img src="https://github.com/user-attachments/assets/8989d135-e29a-4205-b804-44254b5e009f" />

*4.4.41.att. Sensora plates nostiprināšana*

**35.solis** - Tālāk uz sensora plates otrās puses uzlīmējam divpusējo līmlentu (1.41.att.)

<img src="https://github.com/user-attachments/assets/9566844a-412d-44b3-8499-570b4fddfcdd" />

*4.4.42.att. Sensora plates nostiprināšana*

**36.solis** - Tālāk nostiprinām sensora plati uz pretējās korpusa puses (attiecībā pret vadības plati) (4.4.42.att.)

**37.solis** - Kolīdz sensora plate nostiprināta, taisām korpusu ciet un aizskrūvējam ar tā komplektā esošajām skrūvēm.

**38.solis** - Sensors gatavs


[EC sensors](EC-sensora-moduļa-izstrāde)

# 4.5 Zemes mitruma sensors

## Apraksts

Zemes mitruma sensors, pašsaprotami, mēra zemes mitrumu. Tas ir analogs sensors, kurš mēra zemes kapacitāti. pagaidām tikai relatīvi no 0% līdz 100% (gaiss un ūdens). 

## BOM

| Komponente | Modelis/nomināls | Skaits |
| :--- | :--- | :--- |
| Analogais zemes mitruma sensors | lēts aliexpress sensors | 1 |
| Sensoru bloks | iepriekš izveidots sensora bloks | 1 |
| TL555 timeris | Nepieciešamais taimeris sensora modifikācijai | 1 |
| korpuss | 3d printēts korpuss (petg) | 1 |
| Vadi | Datu vadi (22 gauge jeb 0.6mm^2) 1m | 3 |


# Sensora konstruēšana.

# 1. Sensora sagatave mitrumam, zemam spriegumam
1. Nogriezt 3 maza izmēra vadus 1 metra garumā, lai izmantotu sensora kabelim (ieteicams dzeltens/oranžs, melns, sarkans, lai sakristu ar sensora izejām).

<img width="464" height="347" alt="sensora vads" src= "https://github.com/user-attachments/assets/acf3056e-4cf5-4dce-9063-495cc94525fb" />

*att. 4.5.1 ar sensoru komplektā iekļautais vads, nogriezts gals ar 3x 2.54mm pin savienojumu*

2. Pārgriezt sensoram esošo kabeli uz pusēm, notīrīt izolāciju no abiem vadiem un salodēt krāsu sakrītošos vadus.

<img width="347" height="464" alt="Analog sensor + MK" src="https://github.com/user-attachments/assets/4654354d-57e9-4023-a247-738a1ed01861"/>

*att. 4.5.2 sensors savienots ar bloku*

3. Noņemt sprieguma regulētāju – Var izmantot karsto gaisa staciju vai lodāmuru, precizitāte nav svarīga. 

4. Salodēt “augšējo” un “labo” savienojumu. “kreiso” atstāt nemodificētu.

5. Pievienot sensoram kabeli ar datoru.
# 2. Programmatūras ielāde izmantojot ArduinoIDE

1. savienot mikrokontroleri ar datoru, ar kuru veiksiet ielādi, un atvērt ArduinoIDE
2. izvēlēties “Arduino pro or pro mini” mikrokontrolera izvēlni
3. izvēlēties SensorID (40-49) un Sensor nosaukumu “$aSH” 

<img width="513" height="108" alt="kods" src="https://github.com/user-attachments/assets/169919b8-706d-4263-80aa-599d469cba6c"/>


[SH sensors](analog-SoilH-izveide-lietošana)
