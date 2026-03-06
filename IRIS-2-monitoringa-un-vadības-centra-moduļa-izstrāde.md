## Raspberry PI vadības centra pamācība

![image](https://github.com/user-attachments/assets/5dff4326-c6cd-4c48-b412-888f6e753b42)

*1.1. att. IRIS-2 vadības centra mezgls.*

# 1.1 Īss apraksts par Raspberry PI vadības centru

## 1.1.1 Kas ir vadības centrs?
IRIS-2 projektā Vadības centrs ir centrālais sistēmas mezgls (Gateway), kas realizēts uz **Raspberry Pi vienplates datora** bāzes. Tas apvieno bezvadu komunikācijas radio moduļus un datu apstrādes programmatūru. Vadības centrs darbojas kā serveris, kas nodrošina sensoru datu saņemšanu, apstrādi, glabāšanu un nodrošina lietotājam grafisko atgriezenisko saikni.

## 1.1.2 Kāpēc tas ir vajadzīgs?
Sistēmā, kurā sensoru moduļi ir izvietoti attālināti un darbojas autonomi, Vadības centrs pilda trīs pamatfunkcijas:
- **Datu apkopošana:** Sistēma automātiski vāc mērījumus no vairākiem neatkarīgiem sensoriem, novēršot nepieciešamību fiziski piekļūt katram sensoram, lai nolasītu datus.
- **Vēsturisko datu uzkrāšana:** Vadības centrs saglabā saņemtos mērījumus **InfluxDB** laika rindu datubāzē. Tas ļauj apskatīt datus ar precīzu laika zīmogu no jebkura laika un ļauj veikt parametru analīzi ilgtermiņā, identificējot izmaiņu tendences.
- **Attālināta uzraudzība:** Visai sistēmai iespējams piekļūt attālināti caur internetu, izmantojot **Tailscale** VPN risinājumu, kas ļauj operatoram uzraudzīt sistēmas stāvokli un sensoru rādījumus no jebkura datora vai telefona neatkarīgi no atrašanās vietas.

## 1.1.3 Darbības princips
Sistēmas arhitektūra nodrošina datu plūsmu trīs secīgos līmeņos:
1. **Datu uztveršana:** Notiek izmantojot **HC-12** radio moduli caur seriālo (UART) saskarni. Raspberry Pi uztver datus, ko 433.4—473.0MHz frekvencē pārraida sensoru moduļi.
2. **Datu apstrāde:** Pēc datu uztveršanas **Node-RED** programmatūra veic teksta virkņu sintaktisko analīzi (sadalīšanu strukturētos mainīgajos) un filtrē kļūdainos datus.
3. **Datu glabāšana un vizualizācija:** Validētie dati tiek nosūtīti uz **InfluxDB** datubāzi. **Grafana** vai **Node-RED Dashboard** attēlo tos grafiskā veidā jebkurā pārlūkprogrammā.

[Detalizētāks vadības centra apraksts](Raspberry-PI-vadības-centra-apraksts)

# 1.2 Komponenšu saraksts

| Komponente | Daudzums | Apraksts un Piezīmes |
| :--- | :---: | :--- |
| **Raspberry Pi "Starter Kit"** | 1 | Ieteicams **Raspberry Pi 4 Model B (4GB)** vai **3B+** komplekts. Komplektā ietilpst: Dators, Korpuss, Dzesēšanas radiatori. *(**Svarīgi:** Ja pērk komponentes atsevišķi, jānopērk **Barošanas bloks vismaz 2.5A (3A priekš Pi 4)** un **MicroSD karte vismaz 32GB**)*. |
| **HC-12 Radio modulis** | 1 | 433MHz raiduztvērējs (SI4463) datu saņemšanai no sensoriem. |
| **Antena (433MHz)** | 1 | Stabilai sakaru distancei. Var izmantot komplektā esošo atsperi vai ārējo SMA antenu. |
| **Savienojošie vadi** | 1 kompl. | Tips: **Female-to-Female**. Nepieciešami 5 vadi: VCC, GND, RX, TX un SET (GPIO 18) savienošanai. |

# 1.3 Vadības centra moduļa izstrāde

<img src="https://github.com/user-attachments/assets/7edb7b3a-a88d-4a90-b3c4-5e25cccd1980" />

*1.3.1. att. HC-12 radio moduļa savienojuma shēma ar Raspberry Pi.*

# 1.4 Gatava Raspberry image faila uzstādīšana

## 1.4.1 Image faila uzprogrammēšana uz SD kartes

**1. solis: Programmatūras lejupielāde**
Tiek atvērta balenaEtcher mājaslapa: https://etcher.balena.io/

![image](https://github.com/user-attachments/assets/0edcd067-a09c-41c8-97c3-1c879a52835d)

*1.4.1. att. balenaEtcher mājaslapa.*

Jāklikšķina uz `Download Etcher` un jāizvēlas atbilstošā versija datoram:
- Windows lietotājiem jāklikšķina zilā `Download` poga pie `Etcher for Windows (x86|x64) (Installer)`.
- Apple datoriem, kas vecāki par 2020. gadu, jāklikšķina `Download` pie `Etcher for macOS`.
- Apple datoriem, kas jaunāki par 2020. gadu, jāklikšķina `Download` pie `Etcher for macOS (arm64)`.
- Ja nav zināms, kāds dators tiek izmantots, jāklikšķina uz `Etcher for Windows (x86|x64) (Installer)`.

<img src="https://github.com/user-attachments/assets/11f38fa9-a096-47ce-a44c-7476caa78725" />

*1.4.2. att. Operētājsistēmai atbilstošās versijas izvēle.*

**2. solis: Lejupielādes pabeigšana**
Jāuzgaida, līdz balenaEtcher uzstādīšanas fails tiek lejupielādēts.

<img src="https://github.com/user-attachments/assets/26499e69-2fc1-458e-b438-30adce90dfce" />

*1.4.3. att. Failu lejupielādes progress.*

<img alt="image" src="https://github.com/user-attachments/assets/e2171a4b-8d4e-4bdf-a5b8-99ffde69a7c8" />

*1.4.4. att. Pabeigta faila lejupielāde pārlūkprogrammā.*

Pēc ielādes beigām jānoklikšķina uz lejupielādētā faila, lai to palaistu.

**3. solis: Faila izvēle programmā**
Micro SD karte tiek ievietota datorā. Programmā jāizvēlas `Flash from file`.

![image](https://github.com/user-attachments/assets/9175e0ce-09c6-4278-a6ca-2a81c0849d75)

*1.4.5. att. Programmas sākuma logs un faila izvēles poga.*

Jāatrod lejupielādētais image fails, šajā gadījumā `Iris2.img`.

![image](https://github.com/user-attachments/assets/1cabf397-c28b-4c07-8a03-5243124da8b5)

*1.4.6. att. Sistēmas attēla faila atlase datorā.*

**4. solis: SD kartes izvēle**
Jāspiež uz `Select target` un jāizvēlas ievietotā SD karte.

![image](https://github.com/user-attachments/assets/da245cb7-3f3e-4af3-8f0f-b8c62d281a36)

*1.4.7. att. SD kartes (mērķa ierīces) atlases logs.*

**5. solis: Programmēšanas sākšana**
Jānospiež poga `Flash!` un jāgaida, līdz image fails tiek uzprogrammēts uz SD kartes.

![image](https://github.com/user-attachments/assets/79b016de-fbbc-4c2a-b2a4-a8f250bef4cb)

*1.4.8. att. Programmas darbības uzsākšana.*

Pēc procesa beigām SD karte tiek izņemta no datora un ievietota Raspberry PI.

## 1.4.2 Kā uzstādīt Raspberry PI

**1. solis: Fiziskais pieslēgums**
SD karte tiek ielikta Raspberry PI. Pirmreizējai pieslēgšanai nepieciešams pievienot ethernet vadu no Raspberry PI pie datora.

**2. solis: Termināļa atvēršana**
Uz datora jāatver terminālis:
- Windows: meklētājā ieraksta `Command Prompt`.
- MacOS: meklētājā ieraksta `Terminal`.

<img src="https://github.com/user-attachments/assets/70567d04-0865-4c01-a9ea-e27858f17b30" />

*1.4.9. att. Command Prompt atrašana Windows sistēmā.*

<img src="https://github.com/user-attachments/assets/eb40fb4a-e13d-40aa-b53d-3b6201a0b47b" />

*1.4.10. att. Terminal programmas atrašana MacOS sistēmā.*

**3. solis: SSH pieslēgšanās**
Terminālī tiek ievadīta sekojoša komanda:
```bash
ssh raspberry@iris
```

<img src="https://github.com/user-attachments/assets/f8ce9b38-4423-4448-bea5-623ab82e24d6" />

*1.4.11. att. Pieslēgšanās komandas ievade terminālī.*

**4. solis: Paroles ievade**
Tiek pieprasīta parole (jāievēro lielie burti):
```text
Iris2
```
Ievadot paroli, ekrānā nekas netiek attēlots (ne zvaigznītes, ne punkti) drošības nolūkos. Parole jāieraksta līdz galam un jānospiež Enter.

<img src="https://github.com/user-attachments/assets/6fd8523b-e88f-49a2-a2d7-66b7120dcf3e" />

*1.4.12. att. Veiksmīga autorizācija un piekļuve sistēmai.*

**5. solis: WIFI tīkla iestatīšana**
Jāatver konfigurācijas rīks ar komandu:
```bash
sudo raspi-config
```

<img src="https://github.com/user-attachments/assets/153c81fb-bea1-4374-b187-832fed0517bd" />

*1.4.13. att. Raspberry Pi konfigurācijas rīka palaišana.*

Navigācijai tiek izmantotas bultiņas un `enter`, lai izvēlētos, vai `esc`, lai dotos atpakaļ.
1. Jāizvēlas `System Options`.

<img width="1169" height="671" alt="image" src="https://github.com/user-attachments/assets/150f0ac7-3465-48d4-9de8-cc23584d9957" />

*1.4.14. att. Sistēmas iestatījumu izvēlne.*

2. Jāizvēlas `Wireless LAN`.

<img width="1102" height="656" alt="image" src="https://github.com/user-attachments/assets/22bc20aa-94fa-4390-a95d-74929f23bc40" />

*1.4.15. att. Bezvadu tīkla iestatījumu sadaļa.*

3. Jāievada WIFI tīkla nosaukums (SSID).

<img width="828" height="560" alt="image" src="https://github.com/user-attachments/assets/39b38567-46c9-4237-9541-5e5f4d7bf5d3" />

*1.4.16. att. Tīkla nosaukuma ievades logs.*

4. Jāievada WIFI tīkla parole.

<img width="1007" height="667" alt="image" src="https://github.com/user-attachments/assets/4efb17c3-ef5e-4cd7-923c-0c31d35416e4" />

*1.4.17. att. Tīkla paroles ievades logs.*

Pēc iestatīšanas jāiziet no konfigurācijas, izmantojot `back` vai `esc`. Node-RED dashboard piekļuve tagad ir iespējama caur pārlūku vietnē:
```text
http://iris:1880/ui
```

---

## Tailscale instalēšana (Neobligāts solis attālinātai piekļuvei)

**1. solis: Sagatavošanās**
Pirms Tailscale uzstādīšanas uz Raspberry PI, programmatūra jāinstalē uz sava datora vai telefona: https://tailscale.com/download

**2. solis: Instalācija uz Raspberry PI**
Pieslēdzoties Raspberry PI terminālī, tiek izpildīta instalācijas komanda:
```bash
curl -fsSL https://tailscale.com/install.sh | sh
```

**3. solis: Autorizācija**
Ierīce tiek pievienota Tailscale profilam ar komandu:
```bash
sudo tailscale login
```

<img width="561" height="232" alt="image" src="https://github.com/user-attachments/assets/96b0a6c9-7cba-4deb-9d03-33a35ea25605" />

*1.4.18. att. Autorizācijas saite terminālī ierīces reģistrēšanai.*

Jānoklikšķina uz norādītās saites un jāielogojas savā Tailscale profilā. Pēc veiksmīga ziņojuma `Success.` Tailscale tiek palaists:
```bash
sudo tailscale up
```

**4. solis: Restartēšana**
Pēc visiem soļiem Raspberry PI tiek restartēts un ethernet vads tiek atvienots:
```bash
sudo reboot
```

---

## 1.4.3 Node-RED un Datu lejupielāde

**Kā lejupielādēt CSV failu ar datiem**

**1. solis: Dashboards atvēršana**
Tiek atvērta Grafana vide: `http://iris:3000`. Kreisajā pusē tiek izvēlēta sadaļa `Dashboards`.

<img alt="image" src="https://github.com/user-attachments/assets/b2c5647e-7f06-4f04-b77c-6a154b96bcf5" />

*1.4.19. att. Grafana galvenā izvēlne.*

**2. solis: Paneļa izvēle**
Tiek atvērts informācijas panelis (noklusējumā `New dashboard`).

<img alt="image" src="https://github.com/user-attachments/assets/6377e775-97f2-4ad8-a9f5-d22a7886ce05" />

*1.4.20. att. Saglabāto informācijas paneļu saraksts.*

**3. solis: Mainīgo iestatīšana**
Augšpusē tiek izvēlēti interesējošie dati, mainot mainīgo vērtības.

<img alt="image" src="https://github.com/user-attachments/assets/0d216e52-c786-45a2-af9d-65656abd993d" />

*1.4.21. att. Datu atlases filtri Grafana vidē.*

**4. solis: Datu eksportēšana**
Jānospiež uz trim punktiņiem pie izvēlētā grafika un jāizvēlas `Inspect` -> `Data`.

<img alt="image" src="https://github.com/user-attachments/assets/fa8a07ad-d718-4225-a544-4e446adbe364" />

*1.4.22. att. Grafika papildu opciju izvēlne.*

Tālāk tiek izvēlēts datu formāts un nospiesta poga `Download CSV`.

<img alt="image" src="https://github.com/user-attachments/assets/ee574ef6-5479-4623-877d-4cde8f975461" />

*1.4.23. att. CSV datu lejupielādes logs.*

## 1.5 Node-RED pamācība
Node-RED vadības panelim var pieslēgties vietnē: `http://iris:1880/ui`

Lietotājvārds:
```text
admin
```
Parole:
```text
administrator
```

![image](https://github.com/user-attachments/assets/101d6437-d50b-4ddc-9477-42d30a90ec22)

*1.4.24. att. Node-RED autorizācijas logs.*

[Detalizētāks vadības centra apraksts](Raspberry-PI-vadības-centra-apraksts)

### Advancētākas Raspberry PI pamācības
> **Nav paredzēts Lietotājam**
> [Advancētākas Raspberry PI pamācības](Advancētākas-Raspberry-PI-pamācības)