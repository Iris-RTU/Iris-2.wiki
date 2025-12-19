## Raspberry PI vadības centra pamācība
### 1.1 Īss apraksts par Raspberry PI vadības centru
### 1.1.1 Kas ir vadības centrs?
IRIS-2 projektā Vadības centrs ir centrālais sistēmas mezgls (Gateway), kas realizēts uz **Raspberry Pi vienplates datora** bāzes. Tas apvieno bezvadu komunikācijas radio moduļus un datu apstrādes programmatūru. Vadības centrs darbojas kā serveris, kas nodrošina sensoru datu saņemšanu, apstrādi, glabāšanu un nodrošina lietotājam grafisko atgriezenisko saikni.

### 1.1.2 Kāpēc tas ir vajadzīgs?
Sistēmā, kurā sensoru moduļi ir izvietoti attālināti un darbojas autonomi, Vadības centrs pilda trīs pamatfunkcijas:
- **Datu apkopošana:** Sistēma automātiski vāc mērījumus no vairākiem neatkarīgiem sensoriem, novēršot nepieciešamību fiziski piekļūt katram sensoram, lai nolasītu datus.
- **Vēsturisko datu uzkrāšana:** Vadības centrs saglabā saņemtos mērījumus **InfluxDB** laika rindu datubāzē. Tas ļauj apskatīt datus ar precīzu laika zīmogu no jebkura laika un ļauj veikt parametru analīzi ilgtermiņā, identificējot izmaiņu tendences, ko nav iespējams izdarīt ar momentānajiem rādījumiem.
- **Attālināta uzraudzība:** Visai sistēmai iespējams piekļūt attālināti caur internetu, izmantojot **Tailscale** VPN risinājumu, kas ļauj operatoram uzraudzīt sistēmas stāvokli un sensoru rādījumus no jebkura datora vai telefona neatkarīgi no atrašanās vietas.

### 1.1.3 Darbības princips
Sistēmas arhitektūra nodrošina datu plūsmu trīs secīgos līmeņos:
1. **Datu uztveršana:** Notiek izmantojot **HC-12** radio moduli caur seriālo (UART) saskarni. Raspberry Pi uztver datus, ko 433.4—473.0MHz frekvencē pārraida sensoru moduļi.
2. **Datu apstrāde:** Pēc Raspberry-Pi datu uztveres, **Node-RED** programmatūra apstrādā ienākošos datus, veicot teksta virkņu sintaktisko analīzi (sadalīšanu strukturētos mainīgajos) un filtrē kļūdainos datus.
3. **Datu glabāšana un vizualizācija:** Validētie dati tiek nosūtīti uz **InfluxDB** datubāzi pastāvīgai glabāšanai. Vienlaikus šie dati ir uzreiz pieejami, lai tos apskatītu. **Grafana** vai **Node-RED Dashboard** attēlo tos grafiskā veidā (kā skaitliskas vērtības un laika grafikus) jebkurā pārlūkprogrammā.

[Detalizātāks vadības centra apraksts](Raspberry-PI-vadības-centra-apraksts)

### 1.2 Komponenšu saraksts

| Komponente | Daudzums | Apraksts un Piezīmes |
| :--- | :---: | :--- |
| **Raspberry Pi "Starter Kit"** | 1 | Ieteicams **Raspberry Pi 4 Model B (4GB)** vai **3B+** komplekts.<br>Komplektā parasti ietilpst: Dators, Korpuss, Dzesēšanas radiatori.<br>*(**Svarīgi:** Ja pērkat komponentes atsevišķi, nevis komplektā, obligāti jānopērk **Barošanas bloks ar vismaz 2.5A (3A priekš Pi 4)** un **MicroSD karte ar vismaz 32GB**)*. |
| **HC-12 Radio modulis** | 1 | 433MHz raiduztvērējs (SI4463) datu saņemšanai no sensoriem. |
| **Antena (433MHz)** | 1 | Lai nodrošinātu stabilu sakaru distanci. Var izmantot komplektā esošo atsperi vai ārējo SMA antenu. |
| **Savienojošie vadi**<br>*(Jumper wires)* | 1 kompl. | Tips: **Female-to-Female** (Mātīte-Mātīte)\.<br>Nepieciešami 5 vadi: VCC, GND, RX, TX un SET (GPIO 18) savienošanai. |

### 1.3 Vadības centra moduļa izstrāde

<img src="https://github.com/user-attachments/assets/7edb7b3a-a88d-4a90-b3c4-5e25cccd1980" />


### 1.4 Gatava Raspberry image faila uzstādīšana:
* 1.4.1 [Image faila uzprogrammēšana uz SD kartes](Image-faila-uzprogrammēšana)
* 1.4.2 [Kā uzstādīt Raspberry PI](Raspberry-PI-uzstādīšana)
* 1.4.3 [Īsa Node-RED pamācība](Node-RED-pamācība)

#### Kā nolādēt csv failu ar datiem
[Grafana pamācība](Grafana-pamācība)

### Advancētākas Raspberry PI pamācības
> **Nav paredzēts Lietotājam** 
> [Advancētākas Raspberry PI pamācības](Advancētākas-Raspberry-PI-pamācības)