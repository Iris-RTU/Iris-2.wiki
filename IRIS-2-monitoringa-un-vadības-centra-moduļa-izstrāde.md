## Raspberry PI vadības centra pamācība

<p align="center">
  <img src="https://github.com/user-attachments/assets/5dff4326-c6cd-4c48-b412-888f6e753b42" />
</p>
<p align="center"><b>2.1.1. att.</b> IRIS-2 vadības centra sistēmas mezgls.</p>

# 2.1 Īss apraksts par Raspberry PI vadības centru

## 2.1.1 Kas ir vadības centrs?
IRIS-2 projektā Vadības centrs ir centrālais sistēmas mezgls (Gateway), kas realizēts uz **Raspberry Pi vienplates datora** bāzes. Tas apvieno bezvadu komunikācijas radio moduļus un datu apstrādes programmatūru. Vadības centrs darbojas kā serveris, kas nodrošina sensoru datu saņemšanu, apstrādi, glabāšanu un nodrošina lietotājam grafisko atgriezenisko saikni.

## 2.1.2 Kāpēc tas ir vajadzīgs?
Sistēmā, kurā sensoru moduļi ir izvietoti attālināti un darbojas autonomi, Vadības centrs pilda trīs pamatfunkcijas:
- **Datu apkopošana:** Sistēma automātiski vāc mērījumus no vairākiem neatkarīgiem sensoriem, novēršot nepieciešamību fiziski piekļūt katram sensoram.
- **Vēsturisko datu uzkrāšana:** Vadības centrs saglabā mērījumus **InfluxDB** datubāzē. Tas ļauj apskatīt datus ar precīzu laika zīmogu un veikt analīzi ilgtermiņā.
- **Attālināta uzraudzība:** Sistēmai iespējams piekļūt caur internetu, izmantojot **Tailscale** VPN risinājumu, kas ļauj uzraudzīt sensorus no jebkuras vietas pasaulē.

# 2.2 Komponenšu saraksts

| Komponente | Daudzums | Apraksts un Piezīmes |
| :--- | :---: | :--- |
| **Raspberry Pi "Starter Kit"** | 1 | Ieteicams **Raspberry Pi 4 Model B (4GB)** vai **3B+** komplekts. Tajā ietilpst: Dators, Korpuss, Dzesēšana. *(**Svarīgi:** Ja pērk atsevišķi, nepieciešams **Barošanas bloks vismaz 2.5A (3A priekš Pi 4)** un **MicroSD karte vismaz 32GB**)*. |
| **HC-12 Radio modulis** | 1 | 433MHz raiduztvērējs datu saņemšanai no sensoriem. |
| **Antena (433MHz)** | 1 | Stabilai sakaru distancei. Var izmantot atsperi vai ārējo SMA antenu. |
| **Savienojošie vadi** | 1 kompl. | Tips: **Female-to-Female**. Nepieciešami 5 vadi: VCC, GND, RX, TX un SET savienošanai. |


> [!WARNING]  
> pērkot HC-12 jāpērk no vienas partijas, jaucot HC-12 no dažādiem pārdevējiem ir ievērotas problēmas (pērkot atšķirt ir ļoti grūti, pagaidām vienīgi ievērots uz oscilātora čipa R30 cmH2, otrs 30Mhz, trešais XDL 30.000M. strādā savstarpēji otrais un trešais variants, bet ļoti iespējams tas ir tikai tādēļ ka nāk no viena ražotāja.)

# 2.3 Vadības centra moduļa izstrāde

<p align="center">
  <img src="https://github.com/user-attachments/assets/2f5897b9-399a-4e3e-b177-1e2829a09fb5" />
</p>
<p align="center"><b>2.3.1.1. att.</b> HC-12 radio moduļa un Raspberry Pi savienojuma shēma.</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/6f18476e-ba18-4a79-a520-da80eda325eb" />
</p>
<p align="center"><b>2.3.1.2. att.</b> Raspberry Pi pinu izkārtojums (Pinout).</p>

**1. solis: Raspberry Pi sagatavošana**
Sagatavojiet Raspberry Pi vienplates datoru, ievietojot to iekšējā metāla korpusā un pievienojot dzesēšanas ventilatoru pie atbilstošajiem barošanas piniem.
<p align="center">
  <img src="https://github.com/user-attachments/assets/aa97d951-6b05-4c22-94fa-961cbeac4395" />
</p>
<p align="center"><b>2.3.1.3. att.</b> Raspberry Pi sagatavošana.</p>

**2. solis: HC-12 radio moduļa sagatavošana**
Sagatavojiet radio moduli, nepieciešamības gadījumā pielodējot vai pieskrūvējot tam 433MHz antenu (attēlā - sarkanais vads pilda antenas funkciju).
<p align="center">
  <img src="https://github.com/user-attachments/assets/c110a731-a99c-4aec-9d50-396a06d017e3" />
</p>
<p align="center"><b>2.3.1.4. att.</b> HC-12 radio moduļa sagatavošana.</p>

**3. solis: Savienotājvadu sagatavošana**
Sagatavojiet piecus *Female-to-Female* savienotājvadus moduļa pieslēgšanai pie Pi datora. Ērtībai izmantojiet dažādas krāsas.
<p align="center">
  <img src="https://github.com/user-attachments/assets/9808f4b8-d3b6-4cd2-bb16-f14f9eefaf58" />
</p>
<p align="center"><b>2.3.1.5. att.</b> Savienotājvadu sagatavošana.</p>

**4. solis: Barošanas vadu pievienošana**
Savienojiet HC-12 barošanu ar Raspberry Pi (skatīt iepriekšējo tapu/pinu shēmu):
*   **VCC** tapu uz radio moduļa pievienojiet pie **3V3 (Pin 1)**, izmantojot sarkano vadu. *Svarīgi: VCC jāvieno tieši pie 3.3V izejas, jo Raspberry Pi GPIO tapiņas strādā un komunicē uz 3 voltiem.*
*   **GND** tapu uz radio moduļa pievienojiet pie **GND (Pin 6)**, izmantojot melno vadu.
<p align="center">
  <img src="https://github.com/user-attachments/assets/6b41e7ff-7ccd-41ab-894b-69265ed3b6ae" />
</p>
<p align="center"><b>2.3.1.6. att.</b> Barošanas vadu pievienošana.</p>

**5. solis: Datu un vadības vadu pievienošana**
Turpiniet ar datu komunikācijas vadu saslēgšanu:
*   **RXD** uz radio moduļa iet uz **UART TX (Pin 8 / GPIO14)**, izmantojot brūno vadu.
*   **TXD** uz radio moduļa iet uz **UART RX (Pin 10 / GPIO15)**, izmantojot balto vadu.
*   **SET** tapu uz radio moduļa pievienojiet pie **GPIO18 (Pin 12)**, izmantojot otru balto vadu.
<p align="center">
  <img src="https://github.com/user-attachments/assets/5bc772a2-bbc6-413b-83ce-38881a3b2c99" />
</p>
<p align="center"><b>2.3.1.7. att.</b> Datu un vadības vadu pievienošana.</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/fb856e4c-bb8f-4e34-96b0-ac789ea9456b" />
</p>
<p align="center"><b>2.3.1.8. att.</b> Pilnībā pievienoti moduļa vadi.</p>

**6. solis: Ārējā korpusa sagatavošana**
Sagatavojiet ārējo aizsargkorpusu, kurā visa aparatūra tiks ievietota drošai glabāšanai, izurbjot tajā vismaz 5x15mm caurumu, lai varētu izbāzt cauri tam barošanas vadu.
<p align="center">
  <img src="https://github.com/user-attachments/assets/1bf63e69-b45b-44c1-a2ba-63cd73476aac" />
</p>
<p align="center"><b>2.3.1.9. att.</b> Aizsargkorpuss ar izurbtu caurumu.</p>

**7. solis: Ierīces ievietošana korpusā**
Ievietojiet Raspberry Pi vienplates datoru un pievienoto HC-12 radio moduli korpusā. Izvadiet barošanas kabeli caur iepriekš izveidoto atveri.
<p align="center">
  <img src="https://github.com/user-attachments/assets/e1449224-5625-4f71-bc71-ebc97d437389" />
</p>
<p align="center"><b>2.3.1.10. att.</b> Ierīces ievietošana korpusā.</p>

**8. solis: Korpusa aizvēršana un montāža**
Aizveriet un aizskrūvējiet korpusu. Pārliecinieties, ka radio moduļa antena (sarkanais vads) ir izvadīta ārpus korpusa labākai signāla uztveramībai.
<p align="center">
  <img src="https://github.com/user-attachments/assets/6b8073b8-267b-451f-bee1-1d691740947b" />
</p>
<p align="center"><b>2.3.1.11. att.</b> Korpusa aizvēršana un montāža.</p>


# 2.4 Gatava Raspberry image faila uzstādīšana

Šajā sadaļā tiek veikta sistēmas failu ierakstīšana un Raspberry Pi pirmreizējā konfigurācija.

## 2.4.1 Image faila uzprogrammēšana uz SD kartes

**9. solis: Programmatūras mājaslapas atvēršana**
Tiek atvērta vietne https://etcher.balena.io/, kurā pieejama programma datu ierakstīšanai SD kartē.

<p align="center">
  <img src="https://github.com/user-attachments/assets/0edcd067-a09c-41c8-97c3-1c879a52835d" />
</p>
<p align="center"><b>2.4.1.1. att.</b> balenaEtcher lejupielādes lapa.</p>

**10. solis: Atbilstošās versijas izvēle**
Jānospiež poga `Download Etcher` un jāizvēlas versija, kas atbilst datoram:
- Windows lietotājiem: `Etcher for Windows (x86|x64) (Installer)`.
- Apple datoriem (pēc 2020. gada): `Etcher for macOS (arm64)`.
- Apple datoriem (pirms 2020. gada): `Etcher for macOS`.
- Ja datora tips nav zināms, jāizvēlas `Etcher for Windows (x86|x64) (Installer)`.

<p align="center">
  <img src="https://github.com/user-attachments/assets/11f38fa9-a096-47ce-a44c-7476caa78725" />
</p>
<p align="center"><b>2.4.1.2. att.</b> Operētājsistēmu izvēles saraksts.</p>

**11. solis: Lejupielādes procesa novērošana**
Jāuzgaida, līdz instalācijas fails pilnībā lejupielādējas datorā.

<p align="center">
  <img src="https://github.com/user-attachments/assets/26499e69-2fc1-458e-b438-30adce90dfce" />
</p>
<p align="center"><b>2.4.1.3. att.</b> Lejupielādes progress pārlūkprogrammā.</p>

**12. solis: lejuplādēt Iris2 diska failu.**]

> [!CAUTION]
Diska image fails ir Liels (30GB). pārliecinaties, pirms lejuplādes, lai datorā pietiktu vietas.

<p align="center">
Iris2 image faila piekļuves links: https://failiem.lv/f/2dfbrzrfhnekbs9j/

Image fails atradīsies jūsu lejuplādes mapē, kuru jūsa varēsiet dzēst pēc ielādes raspberry.

**13. solis: Programmas palaišana**
Pēc lejupielādes pabeigšanas jānoklikšķina uz faila, lai uzstādītu un atvērtu programmu.

<p align="center">
  <img src="https://github.com/user-attachments/assets/e2171a4b-8d4e-4bdf-a5b8-99ffde69a7c8" />
</p>
<p align="center"><b>2.4.1.4. att.</b> Pabeigta faila ielāde.</p>

**14. solis: Ierakstāmā faila izvēles uzsākšana**
Micro SD karte tiek ievietota datorā un programmā jānospiež poga `Flash from file`.

<p align="center">
  <img src="https://github.com/user-attachments/assets/9175e0ce-09c6-4278-a6ca-2a81c0849d75" />
</p>
<p align="center"><b>2.4.1.5. att.</b> balenaEtcher sākuma izvēlne.</p>

**15. solis: Sistēmas attēla atlase**
Datora mapēs jāatrod lejupielādētais fails `Iris2.img` un jāapstiprina tā izvēle.

<p align="center">
  <img src="https://github.com/user-attachments/assets/1cabf397-c28b-4c07-8a03-5243124da8b5" />
</p>
<p align="center"><b>2.4.1.6. att.</b> Faila Iris2.img atlase datorā.</p>

**16. solis: Atmiņas kartes atlase**
Jānospiež `Select target` un jāatzīmē ievietotā SD karte kā mērķis informācijas ierakstīšanai.

<p align="center">
  <img src="https://github.com/user-attachments/assets/da245cb7-3f3e-4af3-8f0f-b8c62d281a36" />
</p>
<p align="center"><b>2.4.1.7. att.</b> SD kartes izvēles logs.</p>

**17. solis: Ierakstīšanas sākšana**
Jānospiež poga `Flash!`. Jāuzgaida, līdz process beidzas, pēc tam SD karte jāizņem un jāieliek Raspberry PI.

<p align="center">
  <img src="https://github.com/user-attachments/assets/79b016de-fbbc-4c2a-b2a4-a8f250bef4cb" />
</p>
<p align="center"><b>2.4.1.8. att.</b> Ierakstīšanas procesa pabeigšana.</p>

## 2.4.2 Kā uzstādīt Raspberry PI

**18. solis: Ierīces sagatavošana**
Ierakstītā SD karte tiek ievietota Raspberry PI. Lai veiktu pirmo pieslēgšanos, ar ethernet vadu jāsavieno Raspberry PI tieši ar datoru.

**19. solis: Termināļa programmas atvēršana**
Datorā jāatver komandrindas logs:
- Windows: meklētājā ieraksta `Command Prompt`.
- MacOS: meklētājā ieraksta `Terminal`.

<p align="center">
  <img src="https://github.com/user-attachments/assets/70567d04-0865-4c01-a9ea-e27858f17b30" />
</p>
<p align="center"><b>2.4.2.1. att.</b> Command Prompt atrašana Windows datorā.</p>

**20. solis: SSH komandas ievadīšana**
Melnajā logā jāieraksta sekojoša komanda un jānospiež Enter:
```bash
ssh raspberry@iris
```

<p align="center">
  <img src="https://github.com/user-attachments/assets/f8ce9b38-4423-4448-bea5-623ab82e24d6" />
</p>
<p align="center"><b>2.4.2.2. att.</b> SSH savienojuma izveide.</p>

**21. solis: Sistēmas paroles ievade**
Tiek pieprasīta parole: `Iris2`. Jāņem vērā, ka rakstīšanas laikā ekrānā nekas neparādīsies (drošības nolūkos). Jānospiež Enter pēc paroles ievades.

<p align="center">
  <img src="https://github.com/user-attachments/assets/6fd8523b-e88f-49a2-a2d7-66b7120dcf3e" />
</p>
<p align="center"><b>2.4.2.3. att.</b> Veiksmīga pieslēgšanās Raspberry PI.</p>

**22. solis: Konfigurācijas rīka palaišana**
Lai iestatītu WIFI, jāievada komanda:
```bash
sudo raspi-config
```

<p align="center">
  <img src="https://github.com/user-attachments/assets/153c81fb-bea1-4374-b187-832fed0517bd" />
</p>
<p align="center"><b>2.4.2.4. att.</b> Konfigurācijas rīka sākuma skats.</p>

**23. solis: Sistēmas opciju izvēle**
Izmantojot tastatūras bultiņas, jāizvēlas pirmais punkts `1 System Options` un jānospiež Enter.

<p align="center">
  <img width="1169" height="671" src="https://github.com/user-attachments/assets/150f0ac7-3465-48d4-9de8-cc23584d9957" />
</p>
<p align="center"><b>2.4.2.5. att.</b> Pāreja uz sistēmas iestatījumiem.</p>

**24. solis: Bezvadu tīkla iestatījumu atvēršana**
Sarakstā jāizvēlas punkts `S1 Wireless LAN`.

<p align="center">
  <img width="1102" height="656" src="https://github.com/user-attachments/assets/22bc20aa-94fa-4390-a95d-74929f23bc40" />
</p>
<p align="center"><b>2.4.2.6. att.</b> Wireless LAN sadaļas izvēle.</p>

**25. solis: WIFI tīkla nosaukuma ievade**
Jāievada precīzs mājas WIFI tīkla nosaukums (SSID) un jānospiež Enter.

<p align="center">
  <img width="828" height="560" src="https://github.com/user-attachments/assets/39b38567-46c9-4237-9541-5e5f4d7bf5d3" />
</p>
<p align="center"><b>2.4.2.7. att.</b> WIFI nosaukuma (SSID) ierakstīšana.</p>

**26. solis: WIFI paroles ievade**
Jāievada WIFI tīkla parole un jānospiež Enter.

<p align="center">
  <img width="1007" height="667" src="https://github.com/user-attachments/assets/4efb17c3-ef5e-4cd7-923c-0c31d35416e4" />
</p>
<p align="center"><b>2.4.2.8. att.</b> WIFI paroles ierakstīšana.</p>

**27. solis: Iestatījumu pabeigšana**
Jānospiež taustiņš `Esc` vai jāizvēlas `Finish`, lai aizvērtu konfigurācijas rīku.

## Tailscale instalēšana (Attālinātai piekļuvei)

**28. solis: Tailscale sagatavošana uz datora**
Tailscale programmatūra jāuzstāda uz sava datora vai telefona: https://tailscale.com/download.

**29. solis: Instalācijas palaišana uz Raspberry PI**
Esošajā terminālī jāievada komanda:
```bash
curl -fsSL https://tailscale.com/install.sh | sh
```

**30. solis: Autorizācijas uzsākšana**
Jāievada komanda ierīces pievienošanai profilam:
```bash
sudo tailscale login
```

**31. solis: Ierīces reģistrēšana**
Jānoklikšķina uz terminālī parādītās saites, jāielogojas savā Tailscale profilā un jāapstiprina ierīces pievienošana. Pēc tam terminālī jāpalaiž:
```bash
sudo tailscale up
```

<p align="center">
  <img width="561" height="232" src="https://github.com/user-attachments/assets/96b0a6c9-7cba-4deb-9d03-33a35ea25605" />
</p>
<p align="center"><b>2.4.2.9. att.</b> Tailscale autorizācijas ziņojums.</p>

**32. solis: Sistēmas restarts**
Jāveic restarts ar komandu `sudo reboot`. Pēc tam ethernet vads var tikt atvienots.

# 2.5 Node-RED un datu apskate

Node-RED panelim var pieslēgties vietnē: `http://iris:1880/ui`
- Lietotājvārds: `admin`
- Parole: `administrator`

<p align="center">
  <img src="https://github.com/user-attachments/assets/101d6437-d50b-4ddc-9477-42d30a90ec22" />
</p>
<p align="center"><b>2.5.1.1. att.</b> Node-RED pieslēgšanās logs.</p>

## Kā lejupielādēt CSV failu ar mērījumiem

**33. solis: Grafana sistēmas atvēršana**
Interneta pārlūkā jādodas uz adresi `http://iris:3000`. Kreisajā rīkjoslā jānospiež uz `Dashboards`.

<p align="center">
  <img src="https://github.com/user-attachments/assets/b2c5647e-7f06-4f04-b77c-6a154b96bcf5" />
</p>
<p align="center"><b>2.5.1.2. att.</b> Pāreja uz datu paneļiem Grafana vidē.</p>

**34. solis: Informācijas paneļa izvēle**
Sarakstā jānoklikšķina uz vēlamā paneļa (piemēram, `New dashboard`).

<p align="center">
  <img src="https://github.com/user-attachments/assets/6377e775-97f2-4ad8-a9f5-d22a7886ce05" />
</p>
<p align="center"><b>2.5.1.3. att.</b> Dashboards izvēles saraksts.</p>

**35. solis: Datu filtrēšana**
Augšējā rīkjoslā jāizvēlas parametri (sensors, datu tips), kurus nepieciešams eksportēt.

<p align="center">
  <img src="https://github.com/user-attachments/assets/0d216e52-c786-45a2-af9d-65656abd993d" />
</p>
<p align="center"><b>2.5.1.4. att.</b> Grafana filtru izmantošana.</p>

**36. solis: Datu pārbaudes opcijas atvēršana**
Pie konkrētā grafika jānospiež uz trim punktiņiem, jāizvēlas `Inspect` un tad `Data`.

<p align="center">
  <img src="https://github.com/user-attachments/assets/fa8a07ad-d718-4225-a544-4e446adbe364" />
</p>
<p align="center"><b>2.5.1.5. att.</b> Funkcijas Inspect Data atrašana.</p>

**37. solis: CSV faila lejupielāde**
Atvērtajā logā jānospiež poga `Download CSV`. Dati tiks saglabāti datorā tabulas formātā.

<p align="center">
  <img src="https://github.com/user-attachments/assets/ee574ef6-5479-4623-877d-4cde8f975461" />
</p>
<p align="center"><b>2.5.1.6. att.</b> Lejupielādes poga Grafana vidē.</p>

---

### Advancētākas Raspberry PI pamācības
> **Nav paredzēts Lietotājam**
>[Advancētākas Raspberry PI pamācības](Advancētākas-Raspberry-PI-pamācības)