## 1 Pirmā posma darba uzdevumi

Projekta pirmā darba posma uzdevumi tika definēti pamatojoties uz iepriekš projekta pieteikuma izveides laikā izstrādāto IRIS II sistēmas funkcionālo blokshēmu (att. 1-1.).

<img alt="image" src="https://github.com/user-attachments/assets/b95ead43-82f9-4a4f-a661-b5e5162c0cc9" />

*Attēls 1 1. IRIS II sistēmas funkcionālā blokshēma.*

kur,
*   **CENTRĀLĀ IEKĀRTA** – ir uz vienplates datora bāzēta shēma, kura satur papildus radiomoduļus bezvadu sakariem ar sensoriem
*   **SENSORI** – bezvadu sakaru IoT sensoru sistēma, ieskaitot jaunus datorredzes (CV) sensorus, augsnes RH sensorus u.c.
*   **VADĪBA (RELEJU)** – slodzes vadības releju shēma.
*   **VADĪBA DIGITĀLĀ** – speciālās vadības un datu nolasīšanas shēmas, izmantojot opcionālu MK ar brīvi konfigurējamu programmnodrošinājumu ar jebkuru nepieciešamo interfeisu salāgošanu (Dry Contact, Extra I/O, dažādi industriālo PLC interfeisi utt)
*   **UI** – opcionāls lokālais lietotāja interfeiss, kas ir pieejams arī lietotājiem attālināti (ieskaitot lokāli uz jebkuriem datoriem, telefoniem utt.), pateicoties izmantotajam programmnodrošinājumam

Balstoties uz minēto blokshēmu pirmo iekārtu prototipu izstrādei pirmajam darba posmam tika izvirzīti sekojoši uzdevumi:
*   Centrālās iekārtas slēguma shēmas un programmas koda izstrāde;
*   Sensoru iekārtu slēguma shēmas un programmas koda izstrāde:
    *   Gaista temperatūras un mitruma sensors (TH);
    *   Gaisa temperatūras, mitruma un CO2 sensors (THCO2);
    *   Laistīšanas šķīduma PH sensors (PH);
    *   Laistīšanas šķīduma elektrovadītspējas sensors (EV);
    *   Kaitēkļu datorredzes sensora izstrāde (CV).
*   Releju moduļa shēmas izvēle un programnodrošinājuma izstrāde siltumnīcas elektrisko elementu vadībai;
*   Radiosakaru moduļu, elektriskās shēmas un datu pārsūtīšanas algoritma izstrāde;
*   Sistēmas pirmo iekārtu prototipu testēšana laboratorijas apstākļos;
*   Sistēmas pirmo iekārtu prototipu testēšana industriālās siltumnīcas apstākļos.

Zemāk atskaitē seko apskatāmā projekta darba posmā realizēto darbu apraksts pie minēto elementu izstrādes.

---

## 2 Centrālās iekārtas slēguma shēmas un programmas koda izstrāde

Atbilstoši minētajai IRIS II sistēmas funkcionālā blokshēmai, centrālā iekārta tiek veidota uz vienplates datora bāzes, kura lomu pilda iegādātie vienplates datori RPi-4 8Gb (turpmāk RPi).

**2.1. Tabula**
**Izvēlētā vienplates datora RPi-4 tehniskie parametri**

| Komponente | Specifikācija |
| :--- | :--- |
| Procesors | Broadcom BCM2711, Quad-Core Cortex-A72 (ARM v8) 64-bit SoC, 1.5GHz |
| Operatīvā atmiņa | 8GB LPDDR4-3200 SDRAM |
| GPU | VideoCore VI, atbalsta OpenGL ES 3.0 |
| USB porti | 2 × USB 3.0, 2 × USB 2.0 |
| Ethernet | Gigabit Ethernet |
| Wi-Fi | 802.11ac (2.4GHz un 5GHz) |
| Bluetooth | Bluetooth 5.0, BLE |
| Displeja pieslēgumi | 2 x micro-HDMI (atbalsta līdz 4K@60Hz) |
| Audio izvade | 3.5mm audio/video savienotājs, HDMI audio |
| GPIO | 40-pin GPIO savienotājs |
| Uzglabāšana | microSD karte (UHS-I atbalsts) |
| Barošana | USB-C, 5V/3A |
| Savienojamība | CSI (kamera), DSI (displejs) |
| Izmēri | 85.6 mm × 56.5 mm |
| Svars | ~46 g |

RPi-4 ir laba izvēle siltumnīcas sensoru monitoringa sistēmai, pateicoties tā veiktspējai, energoefektivitātei un plašajam atbalstam dažādiem datu apstrādes un vizualizācijas rīkiem. To raksturo sekojošas priekšrocības:

*   **Laba veiktspēja** - 8GB RAM un 4 kodolu Cortex-A72 procesors ļauj efektīvi darbināt nepieciešamo programmnodrošinājumu, tai skaitā InfluxDB, Node-RED un Grafana vienlaikus.
*   **Zems enerģijas patēriņš** - patērē tikai aptuveni 3-7 W, kas ir būtiski ilgtspējīgai siltumnīcas sistēmai.
*   **Pilnībā lokāla datu apstrāde** - var saglabāt un apstrādāt datus lokāli, samazinot atkarību no mākoņpakalpojumiem un nodrošinot lielāku datu drošību.
*   **Plašs savienojamības klāsts** - atbalsta Wi-Fi, Ethernet un Bluetooth, ļaujot pieslēgt sensorus dažādos veidos.
*   **InfluxDB datubāzes atbalsts** - šī datubāze ir optimizēta lielām datu plūsmām un nodrošina efektīvu glabāšanu un piekļuvi vēsturiskajiem datiem.
*   **Node-RED programmatūras atbalsts** - grafiskā programmēšanas vide ļauj viegli veidot loģiku, piemēram, iedarbināt ventilatorus vai apūdeņošanas sistēmu atkarībā no sensora rādījumiem.
*   **Grafana programmatūras atbalsts** - ļauj veidot interaktīvus grafikus, lai ērti sekotu temperatūras, mitruma un citu parametru izmaiņām laika gaitā.
*   **Modularitāte un paplašināšanas iespējas** - iespēja pieslēgt dažādus paplašinājuma moduļus (radiomoduļus, sensorus, videokameras utt. pateicoties plašam pieejamā sakaru interfeisu klāstam) un integrēt to ar citiem viedās lauksaimniecības risinājumiem.
*   **Uzticams 24/7 darbības režīmā** - var darboties kā serveris ilgstoši bez uzraudzības, ja nodrošināta stabila barošana un dzesēšana.

---

Centrālās iekārtas RPi-4 vienplates datoram tika pieslēgts izvēlētais radiomodulis HC-12.

HC-12 ir zemas jaudas, garas distances bezvadu radiosakaru modulis, kas darbojas 433 MHz frekvencē. Tas ir piemērots siltumnīcas sensoru tīklam, jo nodrošina stabilu datu pārraidi lielos attālumos pat caur šķēršļiem, piemēram, stikla, koka un plastmasas konstrukcijām. Spēj raidīt signālu arī retu metāla konstrukciju apstākļos, kas reizēm ir raksturīgi mazām un biežāk industriālu siltumnīcu konstrukcijām.

Radiomoduļa tehniskie parametri ir apkopoti zemāk redzamā tabulā.

**2.2. Tabula**
**HC-12 radiomoduļa tehniskie parametri**

| Parametrs | Specifikācija |
| :--- | :--- |
| Darbības frekvence | 433.4-473.0 MHz (var pielāgot) |
| Maksimālā jauda | 100 mW (20 dBm) |
| Darbības spriegums | 3.2V-5.5V |
| Maksimālā datu pārraides distance | Līdz 1.8 km atklātā laukā ar 5dBi antenu |
| Datu pārraides ātrums (UART) | 1200-115200 bps |
| Bezvadu pārraides ātrums | 500-250000 bps |
| Modulācija | GFSK (Gaussian Frequency Shift Keying) |
| Antenas savienojums | IPEX vai caur caurumu lodējamai antenai |
| Savienojamība ar MCU | UART (RX/TX) |
| Strāvas patēriņš | < 16 mA uztveršanas režīmā, < 100 mA pārraides režīmā (maks. jaudā) |
| Gaidīšanas režīma patēriņš | < 22 µA (ja tiek izmantots zema enerģijas patēriņa režīms) |
| Darba temperatūra | -40°C līdz +85°C |
| Izmēri | 27.8 x 14.4 mm |

Radiomoduļa izvēli stipri iespaido tas, ka šādam pašam radiomodulim ir jāatrodas arī uz sensoru iekārtām, kuras savukārt pēc projekta plāna ir energoneatkarīgas un darbojas uz akumulatoru baterijām, kas izvirza ievērojamas prasības visu sensora iekārtas elementu energoefektivitātes līmenim.

Vienplates datora un radiomoduļa slēguma shēma ir redzama 2-1. att.

<img width="650" height="360" alt="image" src="https://github.com/user-attachments/assets/3d904a37-37c3-4763-8002-afc28630cf06" />

*Attēls 2 1. PRI-4 un HC-12 slēguma shēma.*

RPi-4 elektrobarošanai tam tika pievienots komplekta tīkla sprieguma adapteris.

Pēc slēguma shēmas izstrādes tika uzsākts darbs ar nepieciešamā programmnodrošinājuma instalāciju un programmas kodu izstrādi, kas ir visdarbietilpīgākais posms šīs iekārtas izstrādē. Programmnodrošinājuma izvēle, ar nelielām korekcijām kas parādījās pirmo eksperimentu laikā, tika veikta pēc projekta pieteikuma izveides laikā izstrādātās IRIS II sistēmas datu plūsmas diagrammas (skat. att. 2-2.)

---

<img alt="image" src="https://github.com/user-attachments/assets/7086cdd8-ece9-4ea6-8bab-a335affcec84" />

*Attēls 2 2. IRIS II sistēmas datu plūsmas diagramma.*

Strādājot pie iepriekš minētā programnodrošinājuma instalacijas un nepieciešamo programmas kodu izstrādes, tikai veiktas sekojošas darbības, piezīmes un secinājumi.

**RPi-4 8 vienplates dators un tā izvēles specifiskie nosacījumi:**
No RPi-3 bija jāpāriet uz RPi-4, lai datu apstrādāšanas veiktspēja būtu lielāka un, lai nākotnē varētu pāriet no InfluxDB v1 uz InfluxDB v2, jo tā ir pieejama tikai RPi-4+ vienplates datoru saimei. Barošanas avota izejas strāvai ir jābūt vismaz 3 ampēru lielumā, pretējā gadījumā var tikt novērota nestabila darbība RPi-4 un HC-12 kopējā shēmā.