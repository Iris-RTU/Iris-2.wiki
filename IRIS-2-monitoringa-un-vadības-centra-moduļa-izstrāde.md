## Raspberry PI vadības centra pamācība

![image](https://github.com/user-attachments/assets/5dff4326-c6cd-4c48-b412-888f6e753b42)

<p align="center"><b>1.1.1. att.</b> IRIS-2 vadības centra sistēmas mezgls.</p>

# 1.1 Īss apraksts par Raspberry PI vadības centru

## 1.1.1 Kas ir vadības centrs?
IRIS-2 projektā Vadības centrs ir centrālais sistēmas mezgls (Gateway), kas realizēts uz **Raspberry Pi vienplates datora** bāzes. Tas apvieno bezvadu komunikācijas radio moduļus un datu apstrādes programmatūru. Vadības centrs darbojas kā serveris, kas nodrošina sensoru datu saņemšanu, apstrādi, glabāšanu un nodrošina lietotājam grafisko atgriezenisko saikni.

## 1.1.2 Kāpēc tas ir vajadzīgs?
Sistēmā, kurā sensoru moduļi ir izvietoti attālināti un darbojas autonomi, Vadības centrs pilda trīs pamatfunkcijas:
- **Datu apkopošana:** Sistēma automātiski vāc mērījumus no vairākiem neatkarīgiem sensoriem, novēršot nepieciešamību fiziski piekļūt katram sensoram, lai nolasītu datus.
- **Vēsturisko datu uzkrāšana:** Vadības centrs saglabā saņemtos mērījumus **InfluxDB** datubāzē. Tas ļauj apskatīt datus ar precīzu laika zīmogu no jebkura laika un veikt parametru analīzi ilgtermiņā, identificējot izmaiņu tendences.
- **Attālināta uzraudzība:** Visai sistēmai iespējams piekļūt attālināti caur internetu, izmantojot **Tailscale** VPN risinājumu, kas ļauj operatoram uzraudzīt sistēmas stāvokli un sensoru rādījumus no jebkura datora vai telefona neatkarīgi no atrašanās vietas.

## 1.1.3 Darbības princips
Sistēmas arhitektūra nodrošina datu plūsmu trīs secīgos līmeņos:
1. **Datu uztveršana:** Notiek izmantojot **HC-12** radio moduli caur seriālo (UART) saskarni. Raspberry Pi uztver datus, ko 433.4—473.0MHz frekvencē pārraida sensoru moduļi.
2. **Datu apstrāde:** Pēc datu saņemšanas **Node-RED** programmatūra apstrādā ienākošos datus, veicot teksta virkņu sintaktisko analīzi un filtrējot kļūdainos datus.
3. **Datu glabāšana un vizualizācija:** Validētie dati tiek nosūtīti uz **InfluxDB** datubāzi pastāvīgai glabāšanai. **Grafana** vai **Node-RED Dashboard** attēlo tos grafiskā veidā jebkurā pārlūkprogrammā.

[Detalizētāks vadības centra apraksts](Raspberry-PI-vadības-centra-apraksts)

# 1.2 Komponenšu saraksts

| Komponente | Daudzums | Apraksts un Piezīmes |
| :--- | :---: | :--- |
| **Raspberry Pi "Starter Kit"** | 1 | Ieteicams **Raspberry Pi 4 Model B (4GB)** vai **3B+** komplekts. Komplektā parasti ietilpst: Dators, Korpuss, Dzesēšanas radiatori. *(**Svarīgi:** Ja pērk komponentes atsevišķi, obligāti jānopērk **Barošanas bloks ar vismaz 2.5A (3A priekš Pi 4)** un **MicroSD karte ar vismaz 32GB**)*. |
| **HC-12 Radio modulis** | 1 | 433MHz raiduztvērējs (SI4463) datu saņemšanai no sensoriem. |
| **Antena (433MHz)** | 1 | Stabilai sakaru distancei. Var izmantot komplektā esošo atsperi vai ārējo SMA antenu. |
| **Savienojošie vadi** | 1 kompl. | Tips: **Female-to-Female**. Nepieciešami 5 vadi: VCC, GND, RX, TX un SET (GPIO 18) savienošanai. |

# 1.3 Vadības centra moduļa izstrāde

<img src="https://github.com/user-attachments/assets/7edb7b3a-a88d-4a90-b3c4-5e25cccd1980" />

**1.3.1. att.** HC-12 radio moduļa savienojuma shēma ar Raspberry Pi.

# 1.4 Gatava Raspberry image faila uzstādīšana

## 1.4.1 Image faila uzprogrammēšana uz SD kartes

**1. solis: Programmatūras lejupielāde**
Tiek atvērta balenaEtcher mājaslapa: https://etcher.balena.io/

![image](https://github.com/user-attachments/assets/0edcd067-a09c-41c8-97c3-1c879a52835d)

**1.4.1.1. att.** balenaEtcher mājaslapa.

Jāklikšķina uz `Download Etcher` un jāizvēlas atbilstošā versija datoram:
- Ja izmantotais dators izmanto Windows, jāklikšķina poga pie `Etcher for Windows (x86|x64) (Installer)`.
- Ja Apple dators ir vecāks par 2020. gadu, jāizvēlas `Etcher for macOS`.
- Ja Apple dators ir jaunāks par 2020. gadu, jāizvēlas `Etcher for macOS (arm64)`.
- Ja nav zināms, kāds dators tiek izmantots, ieteicams izvēlēties `Etcher for Windows (x86|x64) (Installer)`.

<img src="https://github.com/user-attachments/assets/11f38fa9-a096-47ce-a44c-7476caa78725" />

**1.4.1.2. att.** Programmatūras versijas izvēles saraksts.

**2. solis: Lejupielādes pabeigšana**
Jāgaida, līdz balenaEtcher uzstādīšanas programmatūra lejupielādējas datorā.

<img src="https://github.com/user-attachments/assets/26499e69-2fc1-458e-b438-30adce90dfce" />

**1.4.1.3. att.** Lejupielādes progress pārlūkprogrammā.

<img alt="image" src="https://github.com/user-attachments/assets/e2171a4b-8d4e-4bdf-a5b8-99ffde69a7c8" />

**1.4.1.4. att.** Pabeigta faila lejupielāde.

Kad ielāde ir pabeigta, jānoklikšķina uz tikko ielādētā faila, lai to instalētu.

**3. solis: Image faila izvēle**
Micro SD karte jāievieto datorā. Programmas logā jāizvēlas `Flash from file`.

![image](https://github.com/user-attachments/assets/9175e0ce-09c6-4278-a6ca-2a81c0849d75)

**1.4.1.5. att.** balenaEtcher sākuma logs.

Jāatrod lejupielādētais fails ar nosaukumu `Iris2.img`.

![image](https://github.com/user-attachments/assets/1cabf397-c28b-4c07-8a03-5243124da8b5)

**1.4.1.6. att.** Sistēmas attēla faila izvēle datora mapēs.

**4. solis: Atmiņas kartes izvēle**
Jānospiež poga `Select target` un jāatzīmē ievietotā SD karte.

![image](https://github.com/user-attachments/assets/da245cb7-3f3e-4af3-8f0f-b8c62d281a36)

**1.4.1.7. att.** SD kartes (mērķa ierīces) izvēle.

**5. solis: Programmēšanas sākšana**
Jānospiež poga `Flash!` un jāuzgaida, līdz image fails tiek uzprogrammēts uz SD kartes.

![image](https://github.com/user-attachments/assets/79b016de-fbbc-4c2a-b2a4-a8f250bef4cb)

**1.4.1.8. att.** Datu rakstīšanas procesa uzsākšana.

Pēc pabeigšanas SD karte jāizņem no datora un jāievieto Raspberry PI datorā.

## 1.4.2 Kā uzstādīt Raspberry PI

**1. solis: Fiziskā savienošana**
SD karte tiek ievietota Raspberry PI. Lai pieslēgtos pirmo reizi, nepieciešams savienot Raspberry PI ar datoru, izmantojot ethernet vadu.

**2. solis: Termināļa atvēršana**
Datorā jāatver terminālis:
- Windows meklētājā ieraksta `Command Prompt`.
- MacOS meklētājā ieraksta `Terminal`.

<img src="https://github.com/user-attachments/assets/70567d04-0865-4c01-a9ea-e27858f17b30" />

**1.4.2.1. att.** Command Prompt atrašana Windows vidē.

<img src="https://github.com/user-attachments/assets/eb40fb4a-e13d-40aa-b53d-3b6201a0b47b" />

**1.4.2.2. att.** Terminal programmas palaišana MacOS vidē.

**3. solis: SSH savienojums**
Terminālī jāievada sekojoša komanda:
```bash
ssh raspberry@iris
```

<img src="https://github.com/user-attachments/assets/f8ce9b38-4423-4448-bea5-623ab82e24d6" />

**1.4.2.3. att.** SSH komandas ievadīšana terminālī.

**4. solis: Paroles ievadīšana**
Tiek pieprasīta parole (jāievēro lielie burti):
```text
Iris2
```
Svarīgi ņemt vērā, ka paroles rakstīšanas laikā termināļa logā netiek attēlots neviens simbols (ne punktiņi, ne zvaigznītes). Pēc paroles ierakstīšanas jānospiež Enter.

<img src="https://github.com/user-attachments/assets/6fd8523b-e88f-49a2-a2d7-66b7120dcf3e" />

**1.4.2.4. att.** Veiksmīgs pieslēgums Raspberry PI sistēmai.

**5. solis: WIFI uzstādīšana**
Jāievada komanda konfigurācijas rīka palaišanai:
```bash
sudo raspi-config
```

<img src="https://github.com/user-attachments/assets/153c81fb-bea1-4374-b187-832fed0517bd" />

**1.4.2.5. att.** Konfigurācijas izvēlnes atvēršana.

Izmantojot tastatūras bultiņas un Enter taustiņu:
1. Jāizvēlas `System Options`.

<img width="1169" height="671" alt="image" src="https://github.com/user-attachments/assets/150f0ac7-3465-48d4-9de8-cc23584d9957" />

**1.4.2.6. att.** Sistēmas iestatījumu sadaļa.

2. Jāizvēlas `Wireless LAN`.

<img width="1102" height="656" alt="image" src="https://github.com/user-attachments/assets/22bc20aa-94fa-4390-a95d-74929f23bc40" />

**1.4.2.7. att.** Bezvadu tīkla izvēle.

3. Jāievada WIFI tīkla nosaukums (SSID).

<img width="828" height="560" alt="image" src="https://github.com/user-attachments/assets/39b38567-46c9-4237-9541-5e5f4d7bf5d3" />

**1.4.2.8. att.** Tīkla nosaukuma ievades logs.

4. Jāievada WIFI tīkla parole.

<img width="1007" height="667" alt="image" src="https://github.com/user-attachments/assets/4efb17c3-ef5e-4cd7-923c-0c31d35416e4" />

**1.4.2.9. att.** WIFI paroles ievades logs.

Pēc iestatīšanas jāiziet no izvēlnes, izmantojot pogu `back` vai `esc`. Tagad Raspberry PI ir pieslēgts tīklam un Node-RED dashboard ir pieejams vietnē:
```text
http://iris:1880/ui
```

---

## Tailscale instalēšana (Neobligāts solis attālinātai piekļuvei)

Šis solis nepieciešams tikai tad, ja vēlas pieslēgties vadības centram attālināti no citas vietas.

**1. solis: Tailscale uz datora**
Pirms instalēšanas uz Raspberry PI, Tailscale jāuzstāda uz sava datora vai telefona vietnē https://tailscale.com/download.

**2. solis: Instalācija uz Raspberry PI**
Esošajā terminālī jāievada šāda komanda:
```bash
curl -fsSL https://tailscale.com/install.sh | sh
```

**3. solis: Autorizācija**
Ierīce jāpievieno savam profilam ar komandu:
```bash
sudo tailscale login
```

<img width="561" height="232" alt="image" src="https://github.com/user-attachments/assets/96b0a6c9-7cba-4deb-9d03-33a35ea25605" />

**1.4.2.10. att.** Autorizācijas saite ierīces reģistrēšanai.

Jānoklikšķina uz saites un jāielogojas profilā. Pēc veiksmīga ziņojuma Tailscale tiek aktivizēts:
```bash
sudo tailscale up
```

**4. solis: Sistēmas restartēšana**
Jāveic Raspberry PI restarts un pēc tam ethernet vads var tikt atvienots:
```bash
sudo reboot
```

---

## 1.4.3 Datu apskate un lejupielāde

**Kā lejupielādēt CSV failu ar datiem**

**1. solis: Grafana atvēršana**
Pārlūkā tiek atvērta vietne `http://iris:3000`. Kreisajā pusē jānospiež uz `Dashboards`.

<img alt="image" src="https://github.com/user-attachments/assets/b2c5647e-7f06-4f04-b77c-6a154b96bcf5" />

**1.4.3.1. att.** Grafana galvenā izvēlne.

**2. solis: Paneļa izvēle**
Jāatver vēlamais informācijas panelis (piemēram, `New dashboard`).

<img alt="image" src="https://github.com/user-attachments/assets/6377e775-97f2-4ad8-a9f5-d22a7886ce05" />

**1.4.3.2. att.** Dashboards saraksts.

**3. solis: Datu atlase**
Augšpusē var pamainīt mainīgos, lai atlasītu konkrētus datus.

<img alt="image" src="https://github.com/user-attachments/assets/0d216e52-c786-45a2-af9d-65656abd993d" />

**1.4.3.3. att.** Mainīgo filtri datu atlasei.

**4. solis: Datu pārbaude**
Pie izvēlētā grafika jānospiež uz trim punktiņiem, pēc tam jāizvēlas `Inspect` un tad `Data`.

<img alt="image" src="https://github.com/user-attachments/assets/fa8a07ad-d718-4225-a544-4e446adbe364" />

**1.4.3.4. att.** Grafika opciju izvēlne.

**5. solis: Lejupielāde**
Tiek iestatīts vēlamais datu formāts un nospiesta poga `Download CSV`.

<img alt="image" src="https://github.com/user-attachments/assets/ee574ef6-5479-4623-877d-4cde8f975461" />

**1.4.3.5. att.** CSV faila lejupielādes logs.

# 1.5 Node-RED pamācība

Node-RED vadības panelim var pieslēgties vietnē `http://iris:1880/ui`.

Noklusējuma lietotājvārds:
```text
admin
```
Noklusējuma parole:
```text
administrator
```

![image](https://github.com/user-attachments/assets/101d6437-d50b-4ddc-9477-42d30a90ec22)

**1.5.1. att.** Node-RED autorizācijas logs.

[Detalizētāks vadības centra apraksts](Raspberry-PI-vadības-centra-apraksts)

### Advancētākas Raspberry PI pamācības
> **Nav paredzēts Lietotājam**
> [Advancētākas Raspberry PI pamācības](Advancētākas-Raspberry-PI-pamācības)