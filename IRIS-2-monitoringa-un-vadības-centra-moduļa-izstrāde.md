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


# 1.4 Gatava Raspberry image faila uzstādīšana:








## 1.4.1 Image faila uzprogrammēšana uz SD kartes

### SD kartes uzprogrammēšana izmantojot gatavu image failu

## Vajadzīgā programmatūra
Noklikšķinot uz zilās saites atvērsies balenaEtcher mājaslapa.
https://etcher.balena.io/

![image](https://github.com/user-attachments/assets/0edcd067-a09c-41c8-97c3-1c879a52835d)

Tālāk jāklikšķina uz `Download Etcher` un jāizvēlās atbilstošā versija datoram.
- Ja izmantotais dators izmanto Windows operētājsistēmu tad jāklikšķina zilā `Download` poga pie `Etcher for Windows (x86|x64) (Installer)`, kas ir domāta Windows versijai.
- Ja izmantotais dators ir Apple firmas dators un tas ir **vecāks** par 2020. gadu tad jāklikšķina `Download` pie `Etcher for macOS` versijas.
- Ja izmantotais dators ir Aplle firmas dators un tas ir **jaunāks** par 2020. gadu tad jāklikšķina `Download` pie `Etcher for macOS **(arm64)**` versijas.
- Ja nav zināms, kas par datoru tiek izmantots tad vajag klikšķināt uz `Etcher for Windows (x86|x64) (Installer)` Windows versijas.

<img src="https://github.com/user-attachments/assets/11f38fa9-a096-47ce-a44c-7476caa78725" />

Tālāk jāgaida kad lejupielādēsies balenaEtcher uzstādīšanas programmatūra.

<img src="https://github.com/user-attachments/assets/26499e69-2fc1-458e-b438-30adce90dfce" />

<img alt="image" src="https://github.com/user-attachments/assets/e2171a4b-8d4e-4bdf-a5b8-99ffde69a7c8" />

Kad tā pabeidz lādēties, vienkārši jānoklikšķina augšējā labajā stūrī uz lejupielāžu pogas un jānoklikšķina uz tikko ielādētā faila.


## Uzprogrammēšanas soļi
Iespraust Raspberry PI micro SD karti datorā

Atverot programmu jāizvēlas `Flash from file`

![image](https://github.com/user-attachments/assets/9175e0ce-09c6-4278-a6ca-2a81c0849d75)

Jāatrod lejupielādētais image fails, šajā gadījumā `Iris2.img`

![image](https://github.com/user-attachments/assets/1cabf397-c28b-4c07-8a03-5243124da8b5)

Tālāk jāspiež uz `Select target` un jāizvēlas SD karte

![image](https://github.com/user-attachments/assets/da245cb7-3f3e-4af3-8f0f-b8c62d281a36)

Beigās jānospiež `Flash!` un jāgaida līdz image fails uzprogrammējas uz SD kartes

![image](https://github.com/user-attachments/assets/79b016de-fbbc-4c2a-b2a4-a8f250bef4cb)

Jāizņem SD karte un jāieliek Raspberry PI

### Tālāk dodies uz `Kā uzstādīt Raspberry PI`










## 1.4.2 Kā uzstādīt Raspberry PI

### Raspberry PI uzstādīšana izmantojot gatavu image failu

ieliek uzprogrammēto SD karti Raspberry PI

> [!IMPORTANT]
> Lai pieslēgtos Raspberry PI pirmo reizi, pievieno ethernet vadu pie datora no Raspberry PI

## Pieslēgšanās Raspberry PI

Uz datora atver termināli
- Uz Windows meklētājā ieraksta `Command Prompt`
- Uz MacOS meklētājā ieraksta `Terminal`
- Uz linux tu jau zini kā

<img src="https://github.com/user-attachments/assets/70567d04-0865-4c01-a9ea-e27858f17b30" />

<img src="https://github.com/user-attachments/assets/eb40fb4a-e13d-40aa-b53d-3b6201a0b47b" />

un ievada komandu:
```bash
ssh raspberry@iris
```

<img src="https://github.com/user-attachments/assets/f8ce9b38-4423-4448-bea5-623ab82e24d6" />

Ievada paroli (**Jāievēro lielie burti**)  
Ievadot paroli, ekrānā nekas nerādīsies (ne zvaigznītes, ne punktiņi) – tas ir drošības dēļ. Vienkārši ierakstiet paroli līdz galam un spiediet Enter.
```
Iris2
```



<img src="https://github.com/user-attachments/assets/6fd8523b-e88f-49a2-a2d7-66b7120dcf3e" />

## WIFI tīkla uzstādīšana

jāuzstāda wifi izmantojot komandu
```bash
sudo raspi-config
```

<img src="https://github.com/user-attachments/assets/153c81fb-bea1-4374-b187-832fed0517bd" />


Izmantojot bultiņas un `enter`, lai izvēlētos vai `esc`, lai dotos atpakaļ:
Izvēlēties `System Options`
<img width="1169" height="671" alt="image" src="https://github.com/user-attachments/assets/150f0ac7-3465-48d4-9de8-cc23584d9957" />

Izvēlēties `Wireless LAN`
<img width="1102" height="656" alt="image" src="https://github.com/user-attachments/assets/22bc20aa-94fa-4390-a95d-74929f23bc40" />

Ievadīt WIFI tīkla nosaukumu
<img width="828" height="560" alt="image" src="https://github.com/user-attachments/assets/39b38567-46c9-4237-9541-5e5f4d7bf5d3" />

Ievadīt WIFI tīkla paroli
<img width="1007" height="667" alt="image" src="https://github.com/user-attachments/assets/4efb17c3-ef5e-4cd7-923c-0c31d35416e4" />

Iziet ārā no konfigurācijas izvēloties `back` vai arī spiežot `esc`

#### Tagad viss darbojas un var pieslēgties pie sava Raspberry Pi no tā wifi pie kura tas tikko tika pieslēgts iepriekšējā solī.

Node-RED dashboard var pieslēgties atverot interneta pārlūku vietnē
#### http://iris:1880/ui

---

## Tailscale instalēšana **(Šis solis nav obligāts. Šis ir nepieciešams tikai tad, ja vēlies pieslēgties savam Raspberry Pi attālināti no jebkuras citas ierīces pie jebkura WIFI vai mobilajiem datiem.)**

>[!IMPORTANT]
>Pirms mēģini uzstādīt tailscale uz Raspberry PI, pārliecinies, ka esi instalējis tailscale uz sava datora vietnē https://tailscale.com/download lai varētu pievienot Raspberry PI pie sava profila izveidotā tailnet 

Instalē tailscale uz sava datora vai telefona, no kā vēlies pieslēgties attālināti ārpus lokālā WIFI tīkla https://tailscale.com/download

Jāpieslēdzas savam Raspberry Pi kā [iepriekš](Pieslēgšanās-Raspberry-PI) (var arī turpināt darboties jau atvērtajā terminālī no WIFI uzstādīšanas.)
jāielādē Tailscale izmantojot sekojošo komandu
```
curl -fsSL https://tailscale.com/install.sh | sh
```

jāpievieno Raspberry PI pie sava tailnet
```
sudo tailscale login
```
<img width="561" height="232" alt="image" src="https://github.com/user-attachments/assets/96b0a6c9-7cba-4deb-9d03-33a35ea25605" />

Jāsagaida `Success.` un tad jāpalaiž tailscale
```
sudo tailscale up
```

### jāseko programmas norādītajiem soļiem ielogojoties savā tailscale profilā


## Beigās

Restartēt Raspberry PI
```
sudo reboot
```

Un Izspraust ethernet vadu no Raspberry PI un datora











## 1.4.3 Īsa Node-RED pamācība






#### Kā nolādēt csv failu ar datiem

Atverot Grafana caur saiti http://iris:3000 nospiest kreisajā pusē uz `Dashboards`

<img alt="image" src="https://github.com/user-attachments/assets/b2c5647e-7f06-4f04-b77c-6a154b96bcf5" />

Tad atvērt savu dashboard (noklusējumā `New dashboard`)

<img alt="image" src="https://github.com/user-attachments/assets/6377e775-97f2-4ad8-a9f5-d22a7886ce05" />

Augšā izvēlēties kādus datus vēlas iegūt pamainot mainīgos

<img alt="image" src="https://github.com/user-attachments/assets/0d216e52-c786-45a2-af9d-65656abd993d" />

Tad nospiest uz trīs punktiņiem savā izvēlētajā grafikā un `Inspect` un `Data`

<img alt="image" src="https://github.com/user-attachments/assets/fa8a07ad-d718-4225-a544-4e446adbe364" />

Tālāk var izvēlēties kādus datus precīzāk vajag un kā tos noformatēt

<img alt="image" src="https://github.com/user-attachments/assets/ee574ef6-5479-4623-877d-4cde8f975461" />

Nospied `Download CSV` un gatavs :)


# 1.5 Node-RED pamācība
Node-RED dashboard var pieslēgties atverot interneta pārlūku vietnē
### http://iris:1880/ui

Noklusējuma username:
```
admin
```

Noklusējuma parole:
```
administrator
```

![image](https://github.com/user-attachments/assets/101d6437-d50b-4ddc-9477-42d30a90ec22)


[Detalizētāks vadības centra apraksts](Raspberry-PI-vadības-centra-apraksts)




### Advancētākas Raspberry PI pamācības
> **Nav paredzēts Lietotājam** 
> [Advancētākas Raspberry PI pamācības](Advancētākas-Raspberry-PI-pamācības)