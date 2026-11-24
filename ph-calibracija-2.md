

**0. solis** Uzlādēt batteriju
Var nepietikt spriegums USB programmētājam, lai saprastu ka MK atbild. Turklāt Sensori nevar strādāt, ja batterija ir izādējusies.

**0.5 solis** Savienot USB programmētāju **Nepievienojot VCC pie Strāvas, NEVAR Būt 2 Strāvas avoti, NODEDZINĀS MK un/vai SENSORU** 

<img src="https://github.com/user-attachments/assets/15576454-746b-4fec-a10d-05558d55a518" />

*20.att. Arduino Pro Mini un programmatora savstarpējais savienojums*

**1.solis** - iespraužam programmatoru datora USB portā

**2.solis** - 

**3.solis** -


**4.solis**

**19.solis** 

<img src="https://github.com/user-attachments/assets/90a9e887-d8f5-44f2-99cb-095da628b1aa" />

*24.att. Seriālā monitora atvēršana*

**20.solis** - Arduino datorprogrammā spiežam atvērt seriālo monitoru (24.att. 2.punkts)

<img width="960" height="240" alt="Screenshot_20261124_231348" src="https://github.com/user-attachments/assets/782cd19a-3b98-45b9-9cc9-50e851177c47" />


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

**24.solis** - Izņemam pH šķīdumu ar vērtību 7.00 (28.att. (a)) no komplekta ar kalibrācijas šķīdumiem (26.att.). Atveram to un iemērcam tajā pH probi līdz galam. Atstutējam šķīduma paciņu ar sensoru pret kaut ko un Serial monitorā nospiežam "ENTER" uzgaidām aptuveni 30-60 sekundes līdz redzamie mērījumi uz datora ir stabilizējušies.

<img width="777" height="302" alt="Screenshot_20261124_224502" src="https://github.com/user-attachments/assets/72d0e6ab-c017-4a42-96be-099673945bb6" />

<img width="777" height="348" alt="Screenshot_20261124_224758" src="https://github.com/user-attachments/assets/9c75dafc-6b20-410b-8480-d51b88c70f61" />

*29.att. Sensora kalibrēšana pie pH=7.00*
**25.solis** - Kolīdz ir pagājušas 30-60 sekundes pēc probes iemērkšanas šķīdumā un dati nostabilizējušies, seriālajā monitorā no sensora atnāks atbilde "MID CALIBRATED" (*29. att.*). pH vērtība pie 7pH ir kalibrēts.

**26.solis** - Izņemam probi no maisiņa ar šķīdumu, noskalojam ar tīru ūdeni un noslaukam ar tīru salveti.

<img src="https://github.com/user-attachments/assets/9d3e812d-0799-4901-a296-c7b653ba5d14" />
<img src="https://github.com/user-attachments/assets/4fe61485-1f33-4174-b84a-9f200abe73bb" />

*30.att. pH sensora kalibrēšana pie šķīduma ar pH vērtību 4.00*

**27.solis** - Izņemam pH šķīdumu ar vērtību 4.00 (30.att. (a)) no komplekta ar kalibrācijas šķīdumiem (26.att.). Atveram to un iemērcam tajā pH probi līdz galam. Atstutējam šķīduma paciņu ar sensoru pret kaut ko un Serial monitorā nospiežam "ENTER" uzgaidām aptuveni 30-60 sekundes līdz redzamie mērījumi uz datora ir stabilizējušies.

<img width="777" height="348" alt="Screenshot_20261124_225842" src="https://github.com/user-attachments/assets/f6fd8cf4-d699-4867-a0e1-035e2ece62a0" />
<img width="777" height="348" alt="image" src="https://github.com/user-attachments/assets/422a38da-90d9-40c6-a681-6aa48413e8aa" />

*31.att. Sensora kalibrēšana pie pH=4.00*

**28.solis** - Kolīdz ir pagājušas 30-60 sekundes pēc probes iemērkšanas šķīdumā un dati nostabilizējušies, seriālajā monitorā no sensora atnāks atbilde "LOW CALIBRATED" (*31. att.*). pH vērtība pie 4pH ir kalibrēts.

**29.solis** - Izņemam probi no maisiņa ar šķīdumu, noskalojam ar tīru ūdeni un noslaukam ar tīru salveti.

<img src="https://github.com/user-attachments/assets/44809a2e-fedc-4da9-ba3f-40aa8af25c0e" />
<img src="https://github.com/user-attachments/assets/cd5f7d2f-ba76-42f9-a0b1-7b1bd2a3b07d" />

*32.att. pH sensora kalibrēšana pie šķīduma ar pH vērtību 10.00*

**30.solis** - Izņemam pH šķīdumu ar vērtību 10.00 (32.att. (a)) no komplekta ar kalibrācijas šķīdumiem (26.att.). Atveram to un iemērcam tajā pH probi līdz galam. Atstutējam šķīduma paciņu ar sensoru pret kaut ko un Serial monitorā nospiežam "ENTER" uzgaidām aptuveni 30-60 sekundes līdz redzamie mērījumi uz datora ir stabilizējušies.

<img width="777" height="358" alt="image" src="https://github.com/user-attachments/assets/d5dcbba9-bb74-48c2-b0a5-f1dc0667825d" />
<img width="777" height="358" alt="Screenshot_20261124_230601" src="https://github.com/user-attachments/assets/49f0140b-c66e-4dd4-8285-40cc77163b61" />

*33.att. Sensora kalibrēšana pie pH=10.00*

**31.solis** - Kolīdz ir pagājušas 30-60 sekundes pēc probes iemērkšanas šķīdumā un dati nostabilizējušies, seriālajā monitorā no sensora atnāks atbilde "HIGH CALIBRATED" (*33. att.*). pH vērtība pie 10pH ir kalibrēts.

**32.solis** - Izņemam probi no maisiņa ar šķīdumu, noskalojam ar tīru ūdeni un noslaukam ar tīru salveti.

**33.solis** - Iemērcam probi atpakaļ tūbiņā ar šķīdumu, kurā probe tika atsūtīta un aizskrūvējam to.

>[!CAUTION] 
>pH probi nedrīkst atstāt sausumā uz ilgu laiku. Ja tā netiek izmantota mērījumiem, tad to ir jāiemērc atpakaļ tūbiņā ar šķīdumu,
kurā probe tika atsūtīta. Vai arī jebkādā citā šķīdumā, bet galvenais - lai probe ilgstoši neatrastos sausumā.