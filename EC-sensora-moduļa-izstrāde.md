# Instrukcija kā izveidot elektriskās vadītspējas (EC) sensoru

## 1. EC - elektriskās vadītspējas sensors

Elektriskās vadītspējas (EC) sensora izveidei tiek izmantots Atlas Scientific ražotāja probes komplekts K0.1.

<img src="https://github.com/user-attachments/assets/eafcbf29-a0cf-4a39-8eac-1e632a3bc681" />

*1.1.att. Kaste, kurā nāk EC probe*

<img src="https://github.com/user-attachments/assets/20cdbf7a-b6ea-4dad-b6bb-025fdf754c1e" />

*1.2.att. EC probes komplekta saturs*

**1.solis** - ņemam violeto printēto plati, kas elektriski izolē mērīšanas ķēdi no apkārtējiem traucējumiem (1.2.att. 4.detaļa).

<img src="https://github.com/user-attachments/assets/79585889-b09d-43e5-9b09-2bb04c8306c7" />

*1.3.att. Atlas Scientific elektriskās izolācijas plate*

**2.solis** - ar rokām, vai knīpstangām novelkam melnās plastmasas uzmavas no plates kontaktiem

<img src="https://github.com/user-attachments/assets/a767d3e2-8c67-4fa7-b6c2-717dd05fab93" />

*1.4.att. Atlas Scientific elektriskās izolācijas plate bez plastmasas uzmavām*

<img src="https://github.com/user-attachments/assets/12838488-649c-4176-94b6-ecddeb28da84" />

*1.5.att. Kontaktu izlodēšanas veids*

**3.solis** - lodējam esošos kontaktus pa vienam ārā - sildot ar lodāmuru no vienas puses, ar knaiblītēm/pinceti viegli velkam kontaktus ārā (NEDRĪKST VILKT AR SPĒKU - kārtīgi uzsildot kontaktu, tas pats nokustās un ir viegli izvilkt ārā

<img src="https://github.com/user-attachments/assets/ad7a2b17-fdd9-4a4c-ae7e-0d47dadf0c78" />

*1.6.att. Atlas Scientific elektriskās izolācijas plate ar izlodētiem kontaktiem*

<img src="https://github.com/user-attachments/assets/d49fb446-eb48-4555-903e-98f89bea9d00" />

*1.7.att. Komplektā ietilpstošie vadiņi*

**4.solis** - ņemam komplektā ietilpstošos vadiņus (1.2.att. 2.detaļa), nokniebjam nost galus līdz ar melnajiem plastmasu uzgaļiem un notīrām katra vadiņa izolāciju no galiem aptuveni 0,5 cm

<img src="https://github.com/user-attachments/assets/4ea137b3-5cc8-466b-8a15-21b05d167ff6" />

*1.8.att. Komplektā ietilpstošie vadiņi pēc galu nokniebšanas un izolācijas attīrīšanas*

<img src="https://github.com/user-attachments/assets/2008c717-2067-48f2-a2b2-bc472448a25b" />

*1.9.att. Pielodētie vadiņi pie Atlas Scientific elektriskās izolācijas plates*

**5.solis** - tikko lodēšanai sagatavotos vadiņu pielodējam pie Atlas Scientific elektriskās izolācijas plates tajās pašās vietās, no kurienes tika izlodēti metāliskie kontakti (OFF kontaktu izlaižam, jo tas mums nebūs nepieciešams)

<img src="https://github.com/user-attachments/assets/77e6c57c-fa32-413f-b42c-ee9a6c4bd4ab" />

*1.10.att. Arduino Pro Mini mikrokontrolleris (MK)*

**6.solis** - ja Jūsu Arduino Pro Mini MK nav uzreiz uzlodēti tādi metāliskie kontakti, ko Jūs tik tikko izlodējāt no Atlas Scientific elektriskās izolācijas plates, 1.10.att. norādītajā vietā, tad ņemiet EC sensora komplektā esošos kontaktus (1.2.att. 3. detaļa) un pielodējiet tos pie Jūsu MK kā redzams 1.11. attēlā - uzlodējot 5 kontaktus, izlaižam "DTR" kontaktu uz MK plates

<img src="https://github.com/user-attachments/assets/70a01cbe-8a3e-43cb-bc4c-c98aa0fb043b" />

*1.11.att. Arduino Pro Mini mikrokontrolleris (MK)*

<img src="https://github.com/user-attachments/assets/6ff2c2e5-4cec-41e8-b4da-b6bef58401df" />

*1.12.att. Elektriskais savienojums starp vadības plati un Atlas Scientific elektriskās izolācijas plati*

**7.solis** - pielodējam 1.8.attēla vadiņu otros galus pie vadības plates, lai atbilstoši starp vadības plati un Atlas Scientific elektriskās izolācijas plati veidotos tāds savienojums, kā norādīts 1.12.attēlā

<img src="https://github.com/user-attachments/assets/1edee658-c84d-4fe6-8904-3e64dbe73b5b" />

*1.13.att. Vadiņu pielodēšanas pie vadības plates rezultāts*

<img src="https://github.com/user-attachments/assets/344fde38-76d8-438d-b5a4-b7860fff0b07" />

*1.14.att. Pieskrūvējam EC probi*

**8.solis** - pie Atlas Scientific elektriskās izolācijas plates pieskrūvējam EC probi (1.2.att. 1.detaļa)

<img src="https://github.com/user-attachments/assets/2aaf0ab4-d474-4b64-a32c-f5fd1af02dfe" />

*1.15.att. Uzliekam sensora plati*

**9.solis** - uz Atlas Scientific elektriskās izolācijas plates, atbilstoši 1.15.attēlam, uzliekam sensora plati (1.2.att. 5.detaļa)

<img src="https://github.com/user-attachments/assets/654df436-fd34-484d-b7f4-1044fd52da81" />

*1.16.att. Arduino Pro Mini programmators*

**10.solis** - ņemam Arduino Pro Mini programmatoru, savienotāj-vadiņus un uzspraužam tos uz kontaktiem RXD, TXD, GND (kontakts +5V nav nepieciešams)

<img src="https://github.com/user-attachments/assets/1974b798-c527-4448-a857-ca919cc4a0ce" />

*1.17.att. Pieslēdzam programmatoru pie MK*

**11.solis** - ieliekam MK atpakaļ uz vadības plates un pieslēdzam barošanu vadības platei no baterijām (ja tas nav bijis izdarīts iepriekš) (1.17.att. sarkanais kvadrāts)

<img src="https://github.com/user-attachments/assets/28dad9ea-13c5-4216-8889-981d3a7dfd1e" />

*1.18.att. Arduino Pro Mini un programmatora savstarpējais savienojums*

**12.solis** - 10.soļa savienotāj-vadiņu otros galus piespraužam tā, lai veidotos 1.18.attēlā redzamais savienojums

<img src="https://github.com/user-attachments/assets/e52bdb4f-76dd-4128-83cd-70b21f7aeffe" />

*1.19.att. Iespraužam programmatoru datora USB portā*

**13.solis** - iespraužam programmatoru datora USB portā

**14.solis** - ar Arduino datorprogrammu atveram EC sensora kalibrācijas kodu "EC_kalibr_kods.ino"

<img src="https://github.com/user-attachments/assets/5e5a966c-acb8-4b6d-b500-f0b9a77bc230" />

*1.20.att. Arduino datorprogrammas iestatījumi*

**15.solis** - Arduino datorprogrammā pie "rīkiem", jeb angliski "tools" veicam sekojošus iestatījumus (1.20.att.)

<img src="https://github.com/user-attachments/assets/0c5cc540-81ec-474e-b360-399d5d2a7737" />

*1.21.att. Ielādēt kodu mikrokontrollerī*

**16.solis** - Arduino datorprogrammā spiežam ielādēt kodu - kreisajā augšējā stūrī (1.21.att.) un turam pogu uz Arduino MK (1.11.att.), kolīdz Arduino datorprogrammā apakšējā labajā stūrī koda ielādes process sasniegs aptuveni 90% (1.22.att. 1.punkts) - atlaižam Arduino MK pogu

<img src="https://github.com/user-attachments/assets/18c56cc4-7c5d-40cd-b240-3b5c072d532d" />

*1.22.att. Seriālā monitora atvēršana*

**17.solis** - Arduino datorprogrammā spiežam atvērt seriālo monitoru (1.22.att. 2.punkts)

<img src="https://github.com/user-attachments/assets/98b9f745-7f2a-4d7e-9fb1-f7cab13b5194" />

*1.23.att. Seriālā monitora iestatījumi*

**18.solis** - Veicam seriālā monitora iestatījumus atbilstoši 1.23.att. 1.punktam

**19.solis** - Seriālā monitora augšā rakstam "C,0" un spiežam "Enter" 1.23.att. 2.punkts - tas apturēs sensora mērījumus

<img src="https://github.com/user-attachments/assets/af74f5cb-e2ce-4f08-9c43-bedb20d51346" />

*1.24.att. Sensora iestatījumi*

**20.solis** - Seriālā monitora augšā rakstam "K,0.1" un spiežam "Enter" 1.24.att. - tas iestatīs atbilstošo sensora probi

<img src="https://github.com/user-attachments/assets/20be3e69-d58c-483a-b0a7-438cb6ad0c06" />

*1.25.att. Sensora iestatījumi*

**21.solis** - Seriālā monitora augšā rakstam "O,TDS,0" un spiežam "Enter" 1.25.att. - tas apturēs vienu no liekajiem mērījumiem

<img src="https://github.com/user-attachments/assets/e89fd0ff-e80d-4427-9404-268f7b0f8a66" />

*1.26.att. Sensora iestatījumi*

**22.solis** - Seriālā monitora augšā rakstam "O,S,0" un spiežam "Enter" 1.26.att. - tas apturēs vienu no liekajiem mērījumiem

<img src="https://github.com/user-attachments/assets/927bf63d-eb36-4948-ab32-854ee1be550c" />

*1.27.att. Sensora iestatījumi*

**23.solis** - Seriālā monitora augšā rakstam "O,SG,0" un spiežam "Enter" 1.27.att. - tas apturēs vienu no liekajiem mērījumiem

<img src="https://github.com/user-attachments/assets/43f348ea-4772-4ac3-96cc-e38e274ccbac" />

*1.28.att. Sensora iestatījumi*

**24.solis** - Seriālā monitora augšā rakstam "C,1" un spiežam "Enter" 1.28.att. - tas atsāks sensora mērījumus ik pēc 1 sekundes

<img src="https://github.com/user-attachments/assets/8e814e20-30a0-45a6-9095-2ff2906c1c23" />

*1.29.att. Komplekta kalibrācijas šķīdumi*

**25.solis** - Sagatavojam kalibrācijas šķīdumus, kas ir nākuši komplektā ar sensoru

<img src="https://github.com/user-attachments/assets/6db63b7a-300b-4ba9-ae74-e58202f56916" />

*1.30.att. Sausa sensora probe*

<img src="https://github.com/user-attachments/assets/f1bb5081-712b-4bf5-a3c4-0b71d38233bd" />

*1.31.att. Sensora sausā kalibrēšana*

**26.solis** - Sensora probi pagaidām nekur nemērcam, bet atstājam uz galda (kā 1.30.att.), un seriālajā monitorā rakstam "Cal,dry" un spiežam "Enter" (1.31.att.)

<img src="https://github.com/user-attachments/assets/a6ad75db-5adf-4ddb-919f-7804df36fa07" />

*1.32.att. Sensora kalibrēšana pie 84 µS*

<img src="https://github.com/user-attachments/assets/4aba7079-6d7a-4d10-9a97-632594645eb6" />

*1.33.att. Sensora kalibrēšana*

**27.solis** - Kolīdz sensors ir nokalibrēts pie sausa režīma, iemērcam sensoru 84 µS šķīdumā (1.32.att.), uzgaidām kādas 20-30 sekundes līdz mērījumi nostabilizējas, un tad seriālajā monitorā rakstam "Cal,low,84" un spiežam "Enter" (1.33.att.)

<img src="https://github.com/user-attachments/assets/59dda6bd-0476-41ae-bf66-871bd04ea2aa" />

*1.34.att. Sensora kalibrēšana pie 1413 µS*

<img src="https://github.com/user-attachments/assets/40ddd517-511b-417f-84f0-98d42f8efe86" />

*1.35.att. Sensora kalibrēšana*

**28.solis** - Kolīdz sensors ir nokalibrēts pie 84 µS šķīduma, sensoru izņemam no šķīduma, noskalojam ar parastu ūdeni un noslaukam. Pēc tam iemērcam sensoru 1413 µS šķīdumā (1.34.att.), pagaidām 20-30 sekundes līdz mērījumi nostabilizējas, un tad seriālajā monitorā rakstam "Cal,high,1413" un spiežam "Enter" (1.35.att.)

<img src="https://github.com/user-attachments/assets/f5ea6d66-fb53-46c6-a913-dbf2d3b85982" />

*1.36.att. Sensora iestatījumi*

**29.solis** - Kolīdz sensors ir nokalibrēts pie 1413 µS šķīduma, sensoru izņemam no šķīduma, noskalojam ar parastu ūdeni un noslaukam. Pēc tam apturam sensora mērījumus - seriālajā monitorā rakstam "C,0" un spiežam "Enter" (1.36.att.)

<img src="https://github.com/user-attachments/assets/504b9758-6962-4f66-8a04-e535e7b66fca" />

*1.37.att. Sensora iestatījumi*

**30.solis** - Pēdējais sensora iestatījums - seriālajā monitorā rakstam "*OK,0" un spiežam "Enter" (1.37.att.), tas atspējos sensora atbildes ziņas

<img src="https://github.com/user-attachments/assets/b8838954-5fdc-4726-809c-3728d80d0117" />

*1.38.att. Universālā koda iestatījumi*

**31.solis** - Kolīdz sensors ir nokalibrēts un iestatījumi iestatīti, atveram universālo kodu un koda 22. un 23. rindiņās mainām tā, lai tās atbilstu 1.38.attēlam. "groupID[]" mainīgais uzdot sensora veidu, tāpēc aiz vienādības zīmes rakstām "$EC", bet "sensID[]" mainīgais uzdot sensora kārtas skaitli, tāpēc aiz vienādības zīmes rakstām "0", jo tas ir mūsu pirmais sensors. Ja Jūs siltumnīcā veidosiet vairākus šādus sensorus, tad katram "sensID[]" ir jāuzdod sava vērtība - savs kārtais skaitlis, lai tie savstarpēji nesakristu.

**32.solis** - Veicam universālā koda ielādi tā pat, kā to darījām ar kalibrācijas kodu (15.-16. soļi).

**33.solis** - Kolīdz kods ir veiksmīgi ielādēts, atvienojam Arduino MK no programmatora

<img src="https://github.com/user-attachments/assets/e7c05bac-5243-47bc-aa8a-8bf385910bb6" />

*1.39.att. Korpusa sagatavošana*

**34.solis** - Tālāk ņemam korpusu un izurbjam caurumu korpusa apakšējā detaļā (1.39.att.) tādu, lai pa to varētu izvilkt sensora vadu (1.40.att.)

<img src="https://github.com/user-attachments/assets/cd41d31f-f2f1-48f7-85bb-c03815d35235" />

*1.40.att. Korpusa sagatavošana*

<img src="https://github.com/user-attachments/assets/8989d135-e29a-4205-b804-44254b5e009f" />

*1.41.att. Sensora plates nostiprināšana*

**35.solis** - Tālāk uz sensora plates otrās puses uzlīmējam divpusējo līmlentu (1.41.att.)

<img src="https://github.com/user-attachments/assets/9566844a-412d-44b3-8499-570b4fddfcdd" />

*1.42.att. Sensora plates nostiprināšana*

**36.solis** - Tālāk nostiprinām sensora plati uz pretējās korpusa puses (attiecībā pret vadības plati) (1.42.att.)

**37.solis** - Kolīdz sensora plate nostiprināta, taisām korpusu ciet un aizskrūvējam ar tā komplektā esošajām skrūvēm.

**38.solis** - Sensors gatavs