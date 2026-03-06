## Raspberry PI vadības centra pamācība
![image](https://github.com/user-attachments/assets/5dff4326-c6cd-4c48-b412-888f6e753b42)

# 1.1 Īss apraksts par Raspberry PI vadības centru
## 1.1.1 Kas ir vadības centrs?
IRIS-2 projektā Vadības centrs ir centrālais sistēmas mezgls (Gateway), kas realizēts uz **Raspberry Pi vienplates datora** bāzes. Tas apvieno bezvadu komunikācijas radio moduļus un datu apstrādes programmatūru. Vadības centrs darbojas kā serveris, kas nodrošina sensoru datu saņemšanu, apstrādi, glabāšanu un nodrošina lietotājam grafisko atgriezenisko saikni.

## 1.1.2 Kāpēc tas ir vajadzīgs?
Sistēmā, kurā sensoru moduļi ir izvietoti attālināti un darbojas autonomi, Vadības centrs pilda trīs pamatfunkcijas:
- **Datu apkopošana:** Sistēma automātiski vāc mērījumus no vairākiem neatkarīgiem sensoriem, novēršot nepieciešamību fiziski piekļūt katram sensoram, lai nolasītu datus.
- **Vēsturisko datu uzkrāšana:** Vadības centrs saglabā saņemtos mērījumus **InfluxDB** laika rindu datubāzē. Tas ļauj apskatīt datus ar precīzu laika zīmogu no jebkura laika un ļauj veikt parametru analīzi ilgtermiņā, identificējot izmaiņu tendences, ko nav iespējams izdarīt ar momentānajiem rādījumiem.
- **Attālināta uzraudzība:** Visai sistēmai iespējams piekļūt attālināti caur internetu, izmantojot **Tailscale** VPN risinājumu, kas ļauj operatoram uzraudzīt sistēmas stāvokli un sensoru rādījumus no jebkura datora vai telefona neatkarīgi no atrašanās vietas.

## 1.1.3 Darbības princips
Sistēmas arhitektūra nodrošina datu plūsmu trīs secīgos līmeņos:
1. **Datu uztveršana:** Notiek izmantojot **HC-12** radio moduli caur seriālo (UART) saskarni. Raspberry Pi uztver datus, ko 433.4—473.0MHz frekvencē pārraida sensoru moduļi.
2. **Datu apstrāde:** Pēc Raspberry-Pi datu uztveres, **Node-RED** programmatūra apstrādā ienākošos datus, veicot teksta virkņu sintaktisko analīzi (sadalīšanu strukturētos mainīgajos) un filtrē kļūdainos datus.
3. **Datu glabāšana un vizualizācija:** Validētie dati tiek nosūtīti uz **InfluxDB** datubāzi pastāvīgai glabāšanai. Vienlaikus šie dati ir uzreiz pieejami, lai tos apskatītu. **Grafana** vai **Node-RED Dashboard** attēlo tos grafiskā veidā (kā skaitliskas vērtības un laika grafikus) jebkurā pārlūkprogrammā.

[Detalizētāks vadības centra apraksts](Raspberry-PI-vadības-centra-apraksts)

# 1.2 Komponenšu saraksts

| Komponente | Daudzums | Apraksts un Piezīmes |
| :--- | :---: | :--- |
| **Raspberry Pi "Starter Kit"** | 1 | Ieteicams **Raspberry Pi 4 Model B (4GB)** vai **3B+** komplekts.<br>Komplektā parasti ietilpst: Dators, Korpuss, Dzesēšanas radiatori.<br>*(**Svarīgi:** Ja pērkat komponentes atsevišķi, nevis komplektā, obligāti jānopērk **Barošanas bloks ar vismaz 2.5A (3A priekš Pi 4)** un **MicroSD karte ar vismaz 32GB**)*. |
| **HC-12 Radio modulis** | 1 | 433MHz raiduztvērējs (SI4463) datu saņemšanai no sensoriem. |
| **Antena (433MHz)** | 1 | Lai nodrošinātu stabilu sakaru distanci. Var izmantot komplektā esošo atsperi vai ārējo SMA antenu. |
| **Savienojošie vadi**<br>*(Jumper wires)* | 1 kompl. | Tips: **Female-to-Female** \.<br>Nepieciešami 5 vadi: VCC, GND, RX, TX un SET (GPIO 18) savienošanai. |

# 1.3 Vadības centra moduļa izstrāde

<img src="https://github.com/user-attachments/assets/7edb7b3a-a88d-4a90-b3c4-5e25cccd1980" />


# 1.4 Gatava Raspberry image faila uzstādīšana

Šajā sadaļā mēs sagatavosim Raspberry Pi datoru darbam, ierakstot tajā sistēmas failu (image) un veicot pirmreizējo konfigurāciju.

## 1.4.1 Image faila ierakstīšana SD kartē

Lai dators varētu darboties, tam ir nepieciešama MicroSD karte ar uzstādītu programmatūru.

**1. solis: Programmas "balenaEtcher" lejupielāde**
Dodies uz vietni [https://etcher.balena.io/](https://etcher.balena.io/). Tā ir programma, kas droši pārkopēs nepieciešamos failus uz SD karti.

![image](https://github.com/user-attachments/assets/0edcd067-a09c-41c8-97c3-1c879a52835d)

*1.4.1. att. balenaEtcher mājaslapas sākums.*

**2. solis: Atbilstošās versijas izvēle**
Noklikšķini uz pogas `Download Etcher`. Tev jāizvēlas versija, kas atbilst tavam datoram:
*   Ja tev ir **Windows** dators: Izvēlies `Etcher for Windows (x86|x64) (Installer)`.
*   Ja tev ir **Apple (Mac)** dators (pirkts pēc 2020. gada): Izvēlies `Etcher for macOS (arm64)`.
*   Ja tev ir vecāks **Apple (Mac)**: Izvēlies `Etcher for macOS`.

<img src="https://github.com/user-attachments/assets/11f38fa9-a096-47ce-a44c-7476caa78725" />

*1.4.2. att. Lejupielādes versiju saraksts.*

**3. solis: Programmas instalēšana**
Kad fails ir lejupielādēts, atver to un seko norādēm, lai uzstādītu programmu savā datorā.

<img src="https://github.com/user-attachments/assets/26499e69-2fc1-458e-b438-30adce90dfce" />

*1.4.3. att. Lejupielādes progress pārlūkprogrammā.*

**4. solis: SD kartes sagatavošana**
Ievieto MicroSD karti sava datora karšu lasītājā. Ja tavam datoram nav tādas atveres, izmanto USB pāreju (adapteri).

**5. solis: Image faila izvēle**
Atver programmu balenaEtcher un nospied pogu `Flash from file`. Atrod datorā lejupielādēto failu ar nosaukumu `Iris2.img`.

![image](https://github.com/user-attachments/assets/9175e0ce-09c6-4278-a6ca-2a81c0849d75)

*1.4.4. att. Pirmā darbība – faila izvēle.*

![image](https://github.com/user-attachments/assets/1cabf397-c28b-4c07-8a03-5243124da8b5)

*1.4.5. att. Iris2.img faila meklēšana datorā.*

**6. solis: SD kartes (mērķa) izvēle**
Nospied pogu `Select target`. Izvēlnē atzīmē savu SD karti. **Uzmanību:** Pārliecinies, ka izvēlies pareizo disku, jo visi dati tajā tiks izdzēsti.

![image](https://github.com/user-attachments/assets/da245cb7-3f3e-4af3-8f0f-b8c62d281a36)

*1.4.6. att. SD kartes izvēles logs.*

**7. solis: Ierakstīšanas sākšana**
Nospied pogu `Flash!`. Programma sāks rakstīt datus uz karti. Tas var aizņemt dažas minūtes. Kad process beidzas, izņem karti no datora.

![image](https://github.com/user-attachments/assets/79b016de-fbbc-4c2a-b2a4-a8f250bef4cb)

*1.4.7. att. Rakstīšanas procesa pabeigšana.*

---

## 1.4.2 Kā uzstādīt Raspberry Pi

Tagad mēs pieslēgsim Raspberry Pi datoru tīklam un iestatīsim WIFI.

**1. solis: Fiziska sagatavošana**
Ievieto sagatavoto MicroSD karti Raspberry Pi speciālajā ligzdā. Ar Ethernet (tīkla) vadu savieno Raspberry Pi tieši ar savu datoru. Pievieno barošanas bloku (elektrību).

**2. solis: Termināļa atvēršana datorā**
Lai dotu komandas Raspberry Pi, tev datorā jāatver īpašs logs:
*   **Windows:** Meklētājā ieraksti `Command Prompt` (vai `cmd`) un nospied Enter.
*   **Mac:** Meklētājā ieraksti `Terminal` un nospied Enter.

<img src="https://github.com/user-attachments/assets/70567d04-0865-4c01-a9ea-e27858f17b30" />

*1.4.8. att. Programmas "Command Prompt" atrašana Windows datorā.*

**3. solis: Pieslēgšanās ierīcei**
Melnajā logā ieraksti sekojošu komandu un nospied Enter:
`ssh raspberry@iris`

<img src="https://github.com/user-attachments/assets/f8ce9b38-4423-4448-bea5-623ab82e24d6" />

*1.4.9. att. SSH komandas ievadīšana.*

**4. solis: Paroles ievadīšana**
Tev prasīs paroli. Ieraksti: `Iris2`.
**Svarīgi:** Rakstot paroli, tu ekrānā neredzēsi nekādas zīmes (ne punktus, ne zvaigznītes). Tas ir drošības standarts. Vienkārši ieraksti paroli un nospied Enter.

<img src="https://github.com/user-attachments/assets/6fd8523b-e88f-49a2-a2d7-66b7120dcf3e" />

*1.4.10. att. Veiksmīga pieslēgšanās Raspberry Pi sistēmai.*

**5. solis: WIFI tīkla iestatīšana**
Lai Raspberry Pi darbotos bez vada, mums jāsavieno tas ar tavu WIFI. Ieraksti komandu:
`sudo raspi-config`

<img src="https://github.com/user-attachments/assets/153c81fb-bea1-4374-b187-832fed0517bd" />

*1.4.11. att. Konfigurācijas izvēlnes atvēršana.*

**6. solis: Navigācija izvēlnē**
Izmanto bultiņas uz tastatūras, lai pārvietotos, un pogu `Enter`, lai apstiprinātu:
1. Izvēlies `1 System Options`.
2. Izvēlies `S1 Wireless LAN`.
3. Ievadi sava WIFI tīkla nosaukumu (SSID) un nospied Enter.
4. Ievadi WIFI paroli un nospied Enter.
5. Kad pabeigts, izvēlies `Finish` vai spied `Esc` taustiņu, lai izietu.

<img width="1169" height="671" src="https://github.com/user-attachments/assets/150f0ac7-3465-48d4-9de8-cc23584d9957" />

*1.4.12. att. Sistēmas iestatījumu izvēle.*

**7. solis: Pārbaude**
Tagad vari atvienot Ethernet vadu. Raspberry Pi ir pieslēdzies bezvadu tīklam. Atver interneta pārlūku (piemēram, Google Chrome) un ieraksti adresi: `http://iris:1880/ui`. Ja redzi vadības paneli, viss ir izdarīts pareizi.

---

## 1.4.3 Datu apskate un lejupielāde

Šeit aprakstīts, kā iegūt sensoru mērījumus savā datorā tabulas veidā.

**1. solis: Grafana atvēršana**
Interneta pārlūkā dodies uz adresi `http://iris:3000`. Kreisajā pusē nospied uz ikonas `Dashboards`.

**2. solis: Paneļa izvēle**
Atrod un nospied uz `New dashboard` (vai sava izveidotā paneļa nosaukuma).

<img alt="image" src="https://github.com/user-attachments/assets/6377e775-97f2-4ad8-a9f5-d22a7886ce05" />

*1.4.13. att. Dashboards saraksts.*

**3. solis: Datu eksportēšana (CSV)**
1. Izvēlies grafiku, kura datus vēlies lejupielādēt.
2. Nospied uz trīs punktiņiem grafika augšējā labajā stūrī.
3. Izvēlies `Inspect` -> `Data`.
4. Atvērtajā logā nospied zilo pogu `Download CSV`.

<img alt="image" src="https://github.com/user-attachments/assets/fa8a07ad-d718-4225-a544-4e446adbe364" />

*1.4.14. att. Ceļš līdz datu lejupielādei.*

**4. solis: Node-RED lietošana**
Datu plūsmu vadībai izmanto adresi `http://iris:1880/ui`.
*   Lietotājvārds: `admin`
*   Parole: `administrator`

![image](https://github.com/user-attachments/assets/101d6437-d50b-4ddc-9477-42d30a90ec22)

*1.4.15. att. Node-RED pieslēgšanās logs.*


[Detalizētāks vadības centra apraksts](Raspberry-PI-vadības-centra-apraksts)




### Advancētākas Raspberry PI pamācības
> **Nav paredzēts Lietotājam** 
> [Advancētākas Raspberry PI pamācības](Advancētākas-Raspberry-PI-pamācības)