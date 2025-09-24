# Instrukcija kā izveidot pH sensoru

pH sensora izveidei tiek izmantots Atlas Scientific ražotāja probes komplekts "Consumer Grade" (1.att.).

*1.att. Kaste, kurā nāk pH probe*

*2.att. pH probes komplekta saturs*

**1.solis** - ņemam sarkano printēto plati, nolasa ķīmiski-elektriskos datus no pH probes (2.att. 4.detaļa).

*3.att. Atlas Scientific pH lasīšanas plate*

**2.solis** - ar rokām, vai knīpstangām novelkam melnās plastmasas uzmavas no plates kontaktiem

*4.att. Atlas Scientific pH lasīšanas plate bez plastmasas uzmavām*

*5.att. Kontaktu izlodēšanas veids*

**3.solis** - lodējam esošos kontaktus pa vienam ārā - sildot ar lodāmuru no vienas puses, ar knaiblītēm/pinceti viegli velkam kontaktus ārā (NEDRĪKST VILKT AR SPĒKU - kārtīgi uzsildot kontaktu, tas pats nokustās un ir viegli izvilkt ārā

*6.att. Atlas Scientific pH lasīšanas plate ar izlodētiem kontaktiem*

**4.solis** - ņemam komplektā ietilpstošos vadiņus (2.att. 2.detaļa), nokniebjam nost galus līdz ar melnajiem plastmasu uzgaļiem un notīrām katra vadiņa izolāciju no galiem aptuveni 0,5 cm

*7.att. Komplektā ietilpstošie vadiņi pēc galu nokniebšanas un izolācijas attīrīšanas*

*8.att. Pielodētie vadiņi pie Atlas Scientific pH lasīšanas plates*

**5.solis** - tikko lodēšanai sagatavotos vadiņus pielodējam pie Atlas Scientific pH lasīšanas plates tajās pašās vietās, no kurienes tika izlodēti metāliskie kontakti

*9.att. Arduino Pro Mini mikrokontrolleris (MK)*

**6.solis** - ja Jūsu Arduino Pro Mini MK nav uzreiz uzlodēti tādi metāliski kontakti, ko Jūs tik tikko izlodējāt no Atlas Scientific pH lasīšanas plates, 9.att. norādītajā vietā, tad ņemiet pH probes komplektā esošos kontaktus (2.att. 3. detaļa) un pielodējiet tos pie Jūsu MK kā redzams 10. attēlā - uzlodējot 5 kontaktus, izlaižam "DTR" kontaktu uz MK plates

*10.att. Arduino Pro Mini mikrokontrolleris (MK)*

*11.att. pH sensoram nepieciešamie rezistori*

**7.solis** - tālāk mums ir nepieciešami 2 rezistori - viens ar 1460 kΩ un otrs ar 819 kΩ pretestību (11.att.). Drīkst izmantot arī cita nomināla rezistorus, bet galvenais ir, lai to savstarpējā attiecība būtu viena un tā pati! Un katrs rezistors būtu ar vismaz 10 kΩ pretestību.

*12.att. pH sensora rezistoru savstarpējā salodēšana*

**8.solis** - katra rezistora vienu galu savijam kopā un salodējam, lai starp tiem veidotos elektrisks kontakts (12.att.) un 12.att. ar sarkano kvadrātu atzīmētais gals būtu vismaz 0,5cm garš, jo mums to vajadzēs lodēt pie plates nākamajos soļos

*13.att. pH sensora lodēšanas darbi*

*14.att. Rezistoru pielodēšanas shēma pie pH nolasīšanas plates*

**9.solis** - ņemam iepriekš pielodēto pie pH nolasīšanas plates vadiņu otrus galus (8.att.) un lodējam tos klāt pie rezistoru otriem galiem (13.att.) tā, lai veidotos 14.att. redzamais savienojums

*15.att. pH plates pielodēšana pie vadības plates*

*16.att. Elektriskais savienojums starp vadības plati un Atlas Scientific pH lasīšanas plati*

**10.solis** - pielodējam 13.attēla redzamos 3 galus pie vadības plates, lai atbilstoši starp vadības plati un Atlas Scientific pH lasīšanas plati veidotos tāds savienojums, kā norādīts 16.attēlā. (Rezultāts redzams 15.attēlā)

*17.att. Pieskrūvējam pH probi*

**11.solis** - pie Atlas Scientific pH nolasīšanas plates pieskrūvējam pH probi (2.att. 1.detaļa) kā redzams 17.attēlā

*18.att. Arduino Pro Mini programmators*

**12.solis** - ņemam Arduino Pro Mini programmatoru, savienotāj-vadiņus un uzspraužam tos uz kontaktiem RXD, TXD, GND (kontakts +5V nav nepieciešams)

*19.att. Pieslēdzam programmatoru pie MK*

**13.solis** - ieliekam MK atpakaļ uz vadības plates un pieslēdzam barošanu vadības platei no baterijām (ja tas nav bijis izdarīts iepriekš) (19.att. sarkanais kvadrāts)

*20.att. Arduino Pro Mini un programmatora savstarpējais savienojums*

**14.solis** - 12.soļa savienotāj-vadiņu otros galus piespraužam tā, lai veidotos 20.attēlā redzamais savienojums

*21.att. Iespraužam programmatoru datora USB portā*

**15.solis** - iespraužam programmatoru datora USB portā

**16.solis** - instalējam pH sensora bibliotēku. Atveram doto mapi ar nosaukumu "pH_analog", tālāk dubultklikšķis uz "libraries", un redzamo mapi ar nosaukumu "atlas_surveyor" ir nepieciešams iekopēt Arduino datorprogrammas mapē "libraries" (atrodam, kur ir instalēta Arduino datorprogramma - "Mans Dators / My PC" tālāk "Dokumenti / Documents" tālāk "Arduino" un tālāk ir jābūt redzamai "libraries" mapei, kurā nepieciešams iekopēt "atlas surveyor" mapi).

**17.solis** - Tālāk ar dubultklikšķi atveram "atlas_surveyor" mapi, tālāk "Examples", tālāk "pH_kalibracija", un visbeidzot atveram failu ar nosaukumu "pH_kalibracija.ino"

*22.att. Arduino datorprogrammas iestatījumi*

**18.solis** - Arduino datorprogrammā pie "rīkiem", jeb angliski "tools" veicam sekojošus iestatījumus (22.att.)

*23.att. Ielādēt kodu mikrokontrollerī*

**19.solis** - Arduino datorprogrammā spiežam ielādēt kodu - kreisajā augšējā stūrī (23.att.) un turam pogu uz Arduino MK (10.att.), kolīdz Arduino datorprogrammā apakšējā labajā stūrī koda ielādes process sasniegs aptuveni 90% (24.att. 1.punkts) - atlaižam Arduino MK pogu

*24.att. Seriālā monitora atvēršana*

**20.solis** - Arduino datorprogrammā spiežam atvērt seriālo monitoru (24.att. 2.punkts)

*25.att. Seriālā monitora iestatījumi*

**21.solis** - Veicam seriālā monitora iestatījumus atbilstoši 25.attēlam

*26.att. Komplekta kalibrācijas šķīdumi*

**22.solis** - Sagatavojam kalibrācijas šķīdumus, kas ir nākuši komplektā ar sensoru

*27.att. Sagatavojam pH sensora probi kalibrēšanai*

**23.solis** - Izņemam pH sensora probi no tūbiņas ar šķīdumu, kurā ir nākusi probe. Noskalojam to ar tīru ūdeni, noslaukām ar tīru salveti.

*28.att. pH sensora kalibrēšana pie šķīduma ar pH vērtību 7.00*

**24.solis** - Izņemam pH šķīdumu ar vērtību 7.00 (28.att. (a)) no komplekta ar kalibrācijas šķīdumiem (26.att.). Atveram to un iemērcam tajā pH probi līdz galam. Atstutējam šķīduma paciņu ar sensoru pret kaut ko un uzgaidām aptuveni 30-60 sekundes līdz redzamie mērījumi uz datora ir stabilizējušies.

*29.att. Sensora kalibrēšana pie pH=7.00*

**25.solis** - Kolīdz ir pagājušas 30-60 sekundes pēc probes iemērkšanas šķīdumā un dati nostabilizējušies, seriālajā monitorā rakstam "CAL,7" un spiežam "Enter" (29.att.)

**26.solis** - Izņemam probi no maisiņa ar šķīdumu, noskalojam ar tīru ūdeni un noslaukam ar tīru salveti.

*30.att. pH sensora kalibrēšana pie šķīduma ar pH vērtību 4.00*

**27.solis** - Izņemam pH šķīdumu ar vērtību 4.00 (30.att. (a)) no komplekta ar kalibrācijas šķīdumiem (26.att.). Atveram to un iemērcam tajā pH probi līdz galam. Atstutējam šķīduma paciņu ar sensoru pret kaut ko un uzgaidām aptuveni 30-60 sekundes līdz redzamie mērījumi uz datora ir stabilizējušies.

*31.att. Sensora kalibrēšana pie pH=4.00*

**28.solis** - Kolīdz ir pagājušas 30-60 sekundes pēc probes iemērkšanas šķīdumā un dati nostabilizējušies, seriālajā monitorā rakstam "CAL,4" un spiežam "Enter" (31.att.)

**29.solis** - Izņemam probi no maisiņa ar šķīdumu, noskalojam ar tīru ūdeni un noslaukam ar tīru salveti.

*32.att. pH sensora kalibrēšana pie šķīduma ar pH vērtību 10.00*

**30.solis** - Izņemam pH šķīdumu ar vērtību 10.00 (32.att. (a)) no komplekta ar kalibrācijas šķīdumiem (26.att.). Atveram to un iemērcam tajā pH probi līdz galam. Atstutējam šķīduma paciņu ar sensoru pret kaut ko un uzgaidām aptuveni 30-60 sekundes līdz redzamie mērījumi uz datora ir stabilizējušies.

*33.att. Sensora kalibrēšana pie pH=10.00*

**31.solis** - Kolīdz ir pagājušas 30-60 sekundes pēc probes iemērkšanas šķīdumā un dati nostabilizējušies, seriālajā monitorā rakstam "CAL,10" un spiežam "Enter" (33.att.)

**32.solis** - Izņemam probi no maisiņa ar šķīdumu, noskalojam ar tīru ūdeni un noslaukam ar tīru salveti.

**33.solis** - Iemērcam probi atpakaļ tūbiņā ar šķīdumu, kurā probe tika atsūtīta un aizskrūvējam to.

**SVARĪGI!** pH probi nedrīkst atstāt sausumā uz ilgu laiku. Ja tā netiek izmantota mērījumiem, tad to ir jāiemērc atpakaļ tūbiņā ar šķīdumu, kurā probe tika atsūtīta. Vai arī jebkādā citā šķīdumā, bet galvenais - lai probe ilgstoši neatrastos sausumā.

*34.att. Universālā koda iestatījumi*

**34.solis** - Kolīdz sensors ir nokalibrēts, atveram universālo kodu un koda 22. un 23. rindiņās mainām tā, lai tās atbilstu 34.attēlam. "groupID[]" mainīgais uzdot sensora veidu, tāpēc aiz vienādības zīmes rakstām "$PH", bet "sensID[]" mainīgais uzdot sensora kārtas skaitli, tāpēc aiz vienādības zīmes rakstām "10", jo tas ir mūsu pirmais sensors. Ja Jūs siltumnīcā veidosiet vairākus šādus sensorus, tad katram "sensID[]" ir jāuzdod sava vērtība - savs kārtais skaitlis, lai tie savstarpēji nesakristu.

**35.solis** - Veicam universālā koda ielādi tā pat, kā to darījām ar kalibrācijas kodu (18.-19. soļi).

**36.solis** - Kolīdz kods ir veiksmīgi ielādēts, atvienojam Arduino MK no programmatora

*35.att. Korpusa sagatavošana*

**37.solis** - Tālāk ņemam korpusu un izurbjam caurumu korpusa apakšējā detaļā (35.att.) tādu, lai pa to varētu izvilkt sensora vadu (36.att.)

*36.att. Korpusa sagatavošana*

*37.att. Sensora plates nostiprināšana*

**38.solis** - Tālāk uz sensora plates otrās puses uzlīmējam divpusējo līmlentu (37.att.)

*38.att. Sensora plates nostiprināšana*

**39.solis** - Tālāk nostiprinām sensora plati uz pretējās korpusa puses (attiecībā pret vadības plati) (38.att.)

**40.solis** - Kolīdz sensora plate nostiprināta, taisām korpusu ciet un aizskrūvējam ar tā komplektā esošajām skrūvēm.

**41.solis** - Sensors gatavs