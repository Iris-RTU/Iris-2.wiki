# Instrukcija kā izveidot augsnes mitruma (SoilH) sensoru

Augsnes mitruma sensora izveidei nepieciešamās komponentes:

![1.att. Augsnes mitruma sensora nepieciešamās komponentes](https://github.com/user-attachments/assets/9e920ccf-0186-4f8f-8d5f-2b2ddb91aa4f)

*1.att. Augsnes mitruma sensora nepieciešamās komponentes*

1.  - Augsnes mitruma sensora plate;
2.  - Augsnes mitruma sensora korpuss;
3.  - nerūsējošā tērauda probes;
4.  - RJ45 konektora uzgalis;
5.  - termocaurule ar līmi iekšā (6mm -> 2mm);
6.  - termocaurule ar līmi iekšā (9mm -> 3mm);
7.  - interneta kabelis 1 - 1.5m (pēc Jūsu izvēles).

## 1. Augsnes mitruma sensora plates izgatavošana

**1.solis** - visi mapes "PCB izgatavošana" faili ir jānosūta uzņēmumam, kas spēs izprintēt šādu elektrisko plati

**2.solis** - kolīdz PCB plate ir gatava, ir nepieciešams iegādāties visas sīkās elektronikas komponentes, kas ir ieliktas "Sensor BOM" mapē

**3.solis** - tālāk PCB plate un visas komponentes no "Sensor BOM" faila ir jāatdod lodēšanas uzņēmumam, kas spēj pielodēt tik sīkas komponentes, un klāt jānosūta fails, kas ir dots mapē "PickAndPlace"

**4.solis** - saņemt gatavu augsnes mitruma sensora plati no lodēšanas uzņēmuma.

## 2. Augsnes mitruma sensora korpusa izgatavošana

**1.solis** - 3D printēšanas uzņēmumam ir jānosūta visi faili, kas atrodas mapē "Korpuss" un jāpasaka, lai izprintē ar 101,5% palielinājumu

**2.solis** - saņemt gatavu augsnes mitruma korpusu

## 3. Nerūsējošā tērauda probju izgatavošana

**1.solis** - Iegādājoties nerūsējošā tērauda stieni (4mm), tas tiek sagriezts nepieciešamajā garumā un tam tiek uzgriezta metriskā vītne, galus vēlams nospicēt, vieglākai lietošanai zemē.

## 4. Kopā sensora likšana

![2.att. Termocaurules nomērīšana](https://github.com/user-attachments/assets/38731983-f0b1-41da-84e9-d9c0e566159e)

*2.att. Termocaurules nomērīšana*

**1.solis** - nomērām nepieciešamo termocaurules (6mm -> 2mm) garumu. Liekam to blakus probei un izmēram tā, lai termocaurule būtu no vītnes apakšas līdz probes pašam galam (ar nelielu rezervi) (2.att.)

**2.solis** - nogriežam termocauruli atbilstošī izmērītajam garumam

![3.att. Termocauruļu uzlīmēšana uz probēm](https://github.com/user-attachments/assets/21d04af1-b519-40ca-8f8a-1575b44835ff)

*3.att. Termocauruļu uzlīmēšana uz probēm*

**3.solis** - uzmaucam termocaurules uz probēm un ar karstu fēnu / šķiltavām uzmanīgi karsējam termocaurules līdz tās saraujas un aptver probes, kā 3.attēlā. Liekos galus nogriežam un aizspiežam, kamēr līme karsta

![4.att. Ievietojam sensoru korpusā](https://github.com/user-attachments/assets/f175dd02-7c6f-49bf-9642-7bf678fccca8)

*4.att. Ievietojam sensoru korpusā*

**4.solis** - ievietojam sensora plati korpusā tā, lai probēm paredzētie caurumi sakristu ar korpusa caurumiem (4.att.)

![image31](https://github.com/user-attachments/assets/f284bc5c-a247-4a93-9012-9cf3298e9908)

*5.att. Ieskrūvējam probes*

**5.solis** - no otras korpusa puses ieskrūvējam probes (5.att.) sensora paredzētajās vietās (4.att.)

*6.att. Sagatavojam interneta kabeli*

**6.solis** - interneta kabelim nokniebjam nost tā konektorus abos galos

**7.solis** - vienam interneta kabeļa galam nedaudz (aptuveni 0,5cm) notīrām izolāciju šīm dzīslām - zaļai, zaļi-baltai, zilai un zili-baltai, pārējās dzīslas varam kniebt nost (6.att 1.punkts)

**8.solis** - savukārt otram kabeļa galam notīrām tikai paša kabeļa izolāciju, NEVIS dzīslu, tik daudz, lai dzīslu garums būtu pietiekošs līdz RJ45 konektora uzgaļa galam, bet kabeļa izolācija (pēlēkā) jau sāktos pašā konektora uzgalī, nevis ārpus tā (kā 6.att. 2.punktā)

<img src="https://github.com/user-attachments/assets/d9f20f8a-845b-4abf-9931-29fe61806dba" />

*7.att. RJ45 konektora dzīslu izvietojums*

**9.solis** - otrā interneta kabeļa gala dzīslas (kur ir visas astoņas) ievietojam RJ45 konektora uzgalī atbilstoši 7.attēla shēmai, un iestumjam kabeli ar dzīslām līdz pašam galam

<img src="https://github.com/user-attachments/assets/05a90ac1-266b-4f94-9b73-78b458017956" />

*8.att. Uzlikts RJ45 konektora uzgalis*

**10.solis** - pārliecināmies vai visas dzīslas ir pareizi ievietotas konektora uzgalī, un tad ar speciālām knaiblēm - RJ45 konektora presēšanas knaiblēm - uzspiežam šo konektoru virsū uz interneta kabeļa dzīslām. Rezultāts 8.attēlā

<img src="https://github.com/user-attachments/assets/ecde5f27-7d2e-4324-895a-fdbe13ee8e87" />

*9.att. Iespraužam interneta kabeli sensora platē*

**11.solis** - iespraužam tikko izveidoto kabeli sensora platē (9.att.)

<img src="https://github.com/user-attachments/assets/879ca999-702b-464f-a22e-17c309c88e36" />
<img src="https://github.com/user-attachments/assets/cd73efd6-89b0-46ab-bf34-edc804a4c178" />

*10.att. Korpusa montāža*

**12.solis** - pa virsu savienojumam liekam korpusa saspiedes atbilstoši 10.attēlam

<img src="https://github.com/user-attachments/assets/bc8cfa8e-1d68-423b-9183-4b69c8b11dfd" />

*11.att. Korpusa montāža*

**13.solis** - kolīdz saspiedes ir uzliktas, uzskrūvējam virsū korpusa vāciņu un no kabeļa otra gala uzmaucam virsū aptuveni 2cm garu termocauruli (9mm -> 3mm) atbilstoši 11.attēlam

<img src="https://github.com/user-attachments/assets/d0ad5253-e93e-4b8f-8da6-e2375985214c" />

*12.att. Arduino Pro Mini mikrokontrolleris (MK)*

**14.solis** - ja Jūsu Arduino Pro Mini MK nav uzreiz uzlodēti metāliski kontakti 12.att. norādītajā vietā, tad ir nepieciešams iegādāties tādu konektoru, kas redzams 13.att. un pielodējiet tos pie Jūsu MK kā redzams 10. attēlā - uzlodējot 4 kontaktus - GND, VCC, TX0, RX0

<img src="https://github.com/user-attachments/assets/bac67c7f-77b6-45e2-ab95-0ba3160ad5fc" />

*13.att. 4 kontaktu "2.54mm pitch pin header"*

<img src="https://github.com/user-attachments/assets/d2ee0e98-067a-4f95-90d6-a82791f03893" />

*10.att. Arduino Pro Mini mikrokontrolleris (MK)*

<img src="https://github.com/user-attachments/assets/b797ea0a-1b78-4859-9840-45d8198791ea" />

*11.att. Sensora pielodēšana pie vadības plates*

<img src="https://github.com/user-attachments/assets/9f855dc8-6501-4a9d-9c92-339339cedc55" />

*12.att. Vadiņu lodēšanas shēma pie vadības plates*

**15.solis** - pielodējam interneta kabeļa otrā gala četras dzīslas atbilstoši 12.attēla shēmai (zaļi-baltā dzīsla pie "3.3" kontakta, zaļā dzīsla pie "gnd" kontakta, zilā dzīsla pie "sda" kontakta, zili-baltā dzīsla pie "scl" kontakta). Rezultāts redzams 11.attēlā

<img src="https://github.com/user-attachments/assets/75375072-2ba7-4d22-8400-849fd664289a" />

*13.att. Arduino Pro Mini programmators*

**16.solis** - ņemam Arduino Pro Mini programmatoru, savienotāj-vadiņus un uzspraužam tos uz kontaktiem RXD, TXD, GND (kontakts +5V nav nepieciešams)

<img src="https://github.com/user-attachments/assets/41db8b57-76e8-42e1-9d57-8219aeb343f9" />

*14.att. Pieslēdzam programmatoru pie MK*

**17.solis** - ieliekam MK atpakaļ uz vadības plates un pieslēdzam barošanu vadības platei no baterijām (ja tas nav bijis izdarīts iepriekš) (14.att. sarkanais kvadrāts)

<img src="https://github.com/user-attachments/assets/1059bedf-2dc9-42fe-ae84-983a39e5e872" />

*15.att. Arduino Pro Mini un programmatora savstarpējais savienojums*

**18.solis** - 16.soļa savienotāj-vadiņu otros galus piespraužam tā, lai veidotos 15.attēlā redzamais savienojums

<img src="https://github.com/user-attachments/assets/57dff1c5-78e1-4dd3-823a-787e3506737d" />

*16.att. Iespraužam programmatoru datora USB portā*

**19.solis** - iespraužam programmatoru datora USB portā

**20.solis** - instalējam augsnes mitruma sensora bibliotēku. Atveram doto mapi ar nosaukumu "Bibliotēka" un redzamo mapi ar nosaukumu "FDC2214" ir nepieciešams iekopēt Arduino datorprogrammas mapē "libraries" (atrodam, kur ir instalēta Arduino datorprogramma - "Mans Dators / My PC" tālāk "Dokumenti / Documents" tālāk "Arduino" un tālāk ir jābūt redzamai "libraries" mapei, kurā nepieciešams iekopēt "FDC2214" mapi).

**21.solis** - Tālāk atveram universālo kodu

<img src="https://github.com/user-attachments/assets/ef2663dc-44fd-485e-8ceb-2d72f66d5fe7" />

*17.att. Arduino datorprogrammas iestatījumi*

**22.solis** - Arduino datorprogrammā pie "rīkiem", jeb angliski "tools" veicam sekojošus iestatījumus (17.att.)

<img src="https://github.com/user-attachments/assets/7e1ef50e-7a46-46d7-91bc-8a083560f893" />

*18.att. Universālā koda iestatījumi*

**23.solis** - universālā koda 22. un 23. rindiņās mainām tā, lai tās atbilstu 18.attēlam. "groupID[]" mainīgais uzdot sensora veidu, tāpēc aiz vienādības zīmes rakstām "$SH", bet "sensID[]" mainīgais uzdot sensora kārtas skaitli, tāpēc aiz vienādības zīmes rakstām "40", jo tas ir mūsu pirmais sensors. Ja Jūs siltumnīcā veidosiet vairākus šādus sensorus, tad katram "sensID[]" ir jāuzdod sava vērtība - savs kārtais skaitlis, lai tie savstarpēji nesakristu.

<img src="https://github.com/user-attachments/assets/685b5698-9188-48e2-82e5-863ddf6e7ef0" />

*19.att. Ielādēt kodu mikrokontrollerī*

**24.solis** - Arduino datorprogrammā spiežam ielādēt kodu - kreisajā augšējā stūrī (19.att.) un turam pogu uz Arduino MK (10.att.), kolīdz Arduino datorprogrammā apakšējā labajā stūrī koda ielādes process sasniegs aptuveni 90% (20.att.) - atlaižam Arduino MK pogu

<img src="https://github.com/user-attachments/assets/255eb5b8-a53b-4698-a0dc-6c4818f1d23e" />

*20.att. Koda ielādes process*

**25.solis** - Kolīdz kods ir veiksmīgi ielādēts, atvienojam Arduino MK no programmatora

<img src="https://github.com/user-attachments/assets/1009e2f4-403d-434e-8645-c46451b36209" />

*21.att. Korpusa sagatavošana*

**26.solis** - Tālāk ņemam korpusu un izurbjam caurumu korpusa apakšējā detaļā (21.att.) tādu, lai pa to varētu izvilkt sensora vadu (22.att.)

<img src="https://github.com/user-attachments/assets/0de8d629-6c99-460c-8e6d-1db37a56737c" />

*22.att. Korpusa sagatavošana*

**27.solis** - Kolīdz sensora plate nostiprināta, taisām korpusu ciet un aizskrūvējam ar tā komplektā esošajām skrūvēm.

<img src="https://github.com/user-attachments/assets/9c35bae9-8435-4bcd-b190-6362ccddbd6b" />

*23.att. Korpusa sagatavošana*

**28.solis** - kolīdz sensora korpuss ir ciet, uzmanīgi pasildām termocauruli līdz tā saraujas kuru bijām uzmaukuši uz vada 11.attēlā, lai noizolētu sensora korpusu no augšas un tajā netecētu ūdens (23.att.)

**29.solis** - Sensors gatavs