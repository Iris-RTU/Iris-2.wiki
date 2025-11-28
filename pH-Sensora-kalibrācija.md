_******Instruktāža paredz, ka ir veikta installācija uz datora, kas tika lietots sensora izveidošanas gadijumā, Ja nav atlas_surveyor bibliotēka uztādīta, tad kalibrācijas kods nebūs pieejams/nestrādās. Lūgums instalēt atlas_surveyor bibliotēku sekojot. [PH sensora moduļa izstrāde](PH-sensora-moduļa-izstrāde)******_





**0. solis** Uzlādēt batteriju
Var nepietikt spriegums USB programmētājam, lai saprastu ka MK atbild. Turklāt Sensori nevar strādāt, ja batterija ir izādējusies.

** 0.5 solis** Savienot USB programmētāju **Nepievienojot VCC pie Strāvas, NEVAR Būt 2 Strāvas avoti, NODEDZINĀS MK un/vai SENSORU** 

<img src="https://github.com/user-attachments/assets/15576454-746b-4fec-a10d-05558d55a518" />

*20.att. Arduino Pro Mini un programmatora savstarpējais savienojums*

**1.solis** - iespraužam programmatoru datora USB portā

**2.solis** - instalējam pH sensora bibliotēku. Atveram doto mapi ar nosaukumu "pH_analog", tālāk dubultklikšķis uz "libraries", un redzamo mapi ar nosaukumu "atlas_surveyor" ir nepieciešams iekopēt Arduino datorprogrammas mapē "libraries" (atrodam, kur ir instalēta Arduino datorprogramma - "Mans Dators / My PC" tālāk "Dokumenti / Documents" tālāk "Arduino" un tālāk ir jābūt redzamai "libraries" mapei, kurā nepieciešams iekopēt "atlas surveyor" mapi).

**3.solis** - Tālāk ar dubultklikšķi atveram "atlas_surveyor" mapi, tālāk "Examples", tālāk "pH_kalibracija", un visbeidzot atveram failu ar nosaukumu "pH_kalibracija.ino"

<img src="https://github.com/user-attachments/assets/620dda25-8b06-41c1-a89c-3cdc123564aa" />

*22.att. Arduino datorprogrammas iestatījumi*

**4.solis** - Arduino datorprogrammā pie "rīkiem", jeb angliski "tools" veicam sekojošus iestatījumus (22.att.)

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
