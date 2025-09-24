# Instrukcija kā izveidot elektriskās vadītspējas (EC) sensoru

## 1. EC - elektriskās vadītspējas sensors

Elektriskās vadītspējas (EC) sensora izveidei tiek izmantots Atlas Scientific ražotāja probes komplekts K0.1.

*1.1.att. Kaste, kurā nāk EC probe*

*1.2.att. EC probes komplekta saturs*

**1.solis** - ņemam violeto printēto plati, kas elektriski izolē mērīšanas ķēdi no apkārtējiem traucējumiem (1.2.att. 4.detaļa).

*1.3.att. Atlas Scientific elektriskās izolācijas plate*

**2.solis** - ar rokām, vai knīpstangām novelkam melnās plastmasas uzmavas no plates kontaktiem

*1.4.att. Atlas Scientific elektriskās izolācijas plate bez plastmasas uzmavām*

*1.5.att. Kontaktu izlodēšanas veids*

**3.solis** - lodējam esošos kontaktus pa vienam ārā - sildot ar lodāmuru no vienas puses, ar knaiblītēm/pinceti viegli velkam kontaktus ārā (NEDRĪKST VILKT AR SPĒKU - kārtīgi uzsildot kontaktu, tas pats nokustās un ir viegli izvilkt ārā

*1.6.att. Atlas Scientific elektriskās izolācijas plate ar izlodētiem kontaktiem*

*1.7.att. Komplektā ietilpstošie vadiņi*

**4.solis** - ņemam komplektā ietilpstošos vadiņus (1.2.att. 2.detaļa), nokniebjam nost galus līdz ar melnajiem plastmasu uzgaļiem un notīrām katra vadiņa izolāciju no galiem aptuveni 0,5 cm

*1.8.att. Komplektā ietilpstošie vadiņi pēc galu nokniebšanas un izolācijas attīrīšanas*

*1.9.att. Pielodētie vadiņi pie Atlas Scientific elektriskās izolācijas plates*

**5.solis** - tikko lodēšanai sagatavotos vadiņu pielodējam pie Atlas Scientific elektriskās izolācijas plates tajās pašās vietās, no kurienes tika izlodēti metāliskie kontakti (OFF kontaktu izlaižam, jo tas mums nebūs nepieciešams)

*1.10.att. Arduino Pro Mini mikrokontrolleris (MK)*

**6.solis** - ja Jūsu Arduino Pro Mini MK nav uzreiz uzlodēti tādi metāliskie kontakti, ko Jūs tik tikko izlodējāt no Atlas Scientific elektriskās izolācijas plates, 1.10.att. norādītajā vietā, tad ņemiet EC sensora komplektā esošos kontaktus (1.2.att. 3. detaļa) un pielodējiet tos pie Jūsu MK kā redzams 1.11. attēlā - uzlodējot 5 kontaktus, izlaižam "DTR" kontaktu uz MK plates

*1.11.att. Arduino Pro Mini mikrokontrolleris (MK)*

*1.12.att. Elektriskais savienojums starp vadības plati un Atlas Scientific elektriskās izolācijas plati*

**7.solis** - pielodējam 1.8.attēla vadiņu otros galus pie vadības plates, lai atbilstoši starp vadības plati un Atlas Scientific elektriskās izolācijas plati veidotos tāds savienojums, kā norādīts 1.12.attēlā

*1.13.att. Vadiņu pielodēšanas pie vadības plates rezultāts*

*1.14.att. Pieskrūvējam EC probi*

**8.solis** - pie Atlas Scientific elektriskās izolācijas plates pieskrūvējam EC probi (1.2.att. 1.detaļa)

*1.15.att. Uzliekam sensora plati*

**9.solis** - uz Atlas Scientific elektriskās izolācijas plates, atbilstoši 1.15.attēlam, uzliekam sensora plati (1.2.att. 5.detaļa)

*1.16.att. Arduino Pro Mini programmators*

**10.solis** - ņemam Arduino Pro Mini programmatoru, savienotāj-vadiņus un uzspraužam tos uz kontaktiem RXD, TXD, GND (kontakts +5V nav nepieciešams)

*1.17.att. Pieslēdzam programmatoru pie MK*

**11.solis** - ieliekam MK atpakaļ uz vadības plates un pieslēdzam barošanu vadības platei no baterijām (ja tas nav bijis izdarīts iepriekš) (1.17.att. sarkanais kvadrāts)

*1.18.att. Arduino Pro Mini un programmatora savstarpējais savienojums*

**12.solis** - 10.soļa savienotāj-vadiņu otros galus piespraužam tā, lai veidotos 1.18.attēlā redzamais savienojums

*1.19.att. Iespraužam programmatoru datora USB portā*

**13.solis** - iespraužam programmatoru datora USB portā

**14.solis** - ar Arduino datorprogrammu atveram EC sensora kalibrācijas kodu "EC_kalibr_kods.ino"

*1.20.att. Arduino datorprogrammas iestatījumi*

**15.solis** - Arduino datorprogrammā pie "rīkiem", jeb angliski "tools" veicam sekojošus iestatījumus (1.20.att.)

*1.21.att. Ielādēt kodu mikrokontrollerī*

**16.solis** - Arduino datorprogrammā spiežam ielādēt kodu - kreisajā augšējā stūrī (1.21.att.) un turam pogu uz Arduino MK (1.11.att.), kolīdz Arduino datorprogrammā apakšējā labajā stūrī koda ielādes process sasniegs aptuveni 90% (1.22.att. 1.punkts) - atlaižam Arduino MK pogu

*1.22.att. Seriālā monitora atvēršana*

**17.solis** - Arduino datorprogrammā spiežam atvērt seriālo monitoru (1.22.att. 2.punkts)

*1.23.att. Seriālā monitora iestatījumi*

**18.solis** - Veicam seriālā monitora iestatījumus atbilstoši 1.23.att. 1.punktam

**19.solis** - Seriālā monitora augšā rakstam "C,0" un spiežam "Enter" 1.23.att. 2.punkts - tas apturēs sensora mērījumus

*1.24.att. Sensora iestatījumi*

**20.solis** - Seriālā monitora augšā rakstam "K,0.1" un spiežam "Enter" 1.24.att. - tas iestatīs atbilstošo sensora probi

*1.25.att. Sensora iestatījumi*

**21.solis** - Seriālā monitora augšā rakstam "O,TDS,0" un spiežam "Enter" 1.25.att. - tas apturēs vienu no liekajiem mērījumiem

*1.26.att. Sensora iestatījumi*

**22.solis** - Seriālā monitora augšā rakstam "O,S,0" un spiežam "Enter" 1.26.att. - tas apturēs vienu no liekajiem mērījumiem

*1.27.att. Sensora iestatījumi*

**23.solis** - Seriālā monitora augšā rakstam "O,SG,0" un spiežam "Enter" 1.27.att. - tas apturēs vienu no liekajiem mērījumiem

*1.28.att. Sensora iestatījumi*

**24.solis** - Seriālā monitora augšā rakstam "C,1" un spiežam "Enter" 1.28.att. - tas atsāks sensora mērījumus ik pēc 1 sekundes

*1.29.att. Komplekta kalibrācijas šķīdumi*

**25.solis** - Sagatavojam kalibrācijas šķīdumus, kas ir nākuši komplektā ar sensoru

*1.30.att. Sausa sensora probe*

*1.31.att. Sensora sausā kalibrēšana*

**26.solis** - Sensora probi pagaidām nekur nemērcam, bet atstājam uz galda (kā 1.30.att.), un seriālajā monitorā rakstam "Cal,dry" un spiežam "Enter" (1.31.att.)

*1.32.att. Sensora kalibrēšana pie 84 µS*

*1.33.att. Sensora kalibrēšana*

**27.solis** - Kolīdz sensors ir nokalibrēts pie sausa režīma, iemērcam sensoru 84 µS šķīdumā (1.32.att.), uzgaidām kādas 20-30 sekundes līdz mērījumi nostabilizējas, un tad seriālajā monitorā rakstam "Cal,low,84" un spiežam "Enter" (1.33.att.)

*1.34.att. Sensora kalibrēšana pie 1413 µS*

*1.35.att. Sensora kalibrēšana*

**28.solis** - Kolīdz sensors ir nokalibrēts pie 84 µS šķīduma, sensoru izņemam no šķīduma, noskalojam ar parastu ūdeni un noslaukam. Pēc tam iemērcam sensoru 1413 µS šķīdumā (1.34.att.), pagaidām 20-30 sekundes līdz mērījumi nostabilizējas, un tad seriālajā monitorā rakstam "Cal,high,1413" un spiežam "Enter" (1.35.att.)

*1.36.att. Sensora iestatījumi*

**29.solis** - Kolīdz sensors ir nokalibrēts pie 1413 µS šķīduma, sensoru izņemam no šķīduma, noskalojam ar parastu ūdeni un noslaukam. Pēc tam apturam sensora mērījumus - seriālajā monitorā rakstam "C,0" un spiežam "Enter" (1.36.att.)

*1.37.att. Sensora iestatījumi*

**30.solis** - Pēdējais sensora iestatījums - seriālajā monitorā rakstam "*OK,0" un spiežam "Enter" (1.37.att.), tas atspējos sensora atbildes ziņas

*1.38.att. Universālā koda iestatījumi*

**31.solis** - Kolīdz sensors ir nokalibrēts un iestatījumi iestatīti, atveram universālo kodu un koda 22. un 23. rindiņās mainām tā, lai tās atbilstu 1.38.attēlam. "groupID[]" mainīgais uzdot sensora veidu, tāpēc aiz vienādības zīmes rakstām "$EC", bet "sensID[]" mainīgais uzdot sensora kārtas skaitli, tāpēc aiz vienādības zīmes rakstām "0", jo tas ir mūsu pirmais sensors. Ja Jūs siltumnīcā veidosiet vairākus šādus sensorus, tad katram "sensID[]" ir jāuzdod sava vērtība - savs kārtais skaitlis, lai tie savstarpēji nesakristu.

**32.solis** - Veicam universālā koda ielādi tā pat, kā to darījām ar kalibrācijas kodu (15.-16. soļi).

**33.solis** - Kolīdz kods ir veiksmīgi ielādēts, atvienojam Arduino MK no programmatora

*1.39.att. Korpusa sagatavošana*

**34.solis** - Tālāk ņemam korpusu un izurbjam caurumu korpusa apakšējā detaļā (1.39.att.) tādu, lai pa to varētu izvilkt sensora vadu (1.40.att.)

*1.40.att. Korpusa sagatavošana*

*1.41.att. Sensora plates nostiprināšana*

**35.solis** - Tālāk uz sensora plates otrās puses uzlīmējam divpusējo līmlentu (1.41.att.)

*1.42.att. Sensora plates nostiprināšana*

**36.solis** - Tālāk nostiprinām sensora plati uz pretējās korpusa puses (attiecībā pret vadības plati) (1.42.att.)

**37.solis** - Kolīdz sensora plate nostiprināta, taisām korpusu ciet un aizskrūvējam ar tā komplektā esošajām skrūvēm.

**38.solis** - Sensors gatavs