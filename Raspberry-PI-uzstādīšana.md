# Raspberry PI uzstādīšana izmantojot gatavu image failu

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

### Node-RED pamācība:
[Īsa Node-RED pamācība](Node-RED-pamācība)
