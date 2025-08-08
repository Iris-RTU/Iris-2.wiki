# Raspberry PI uzstādīšana izmantojot gatavu image failu

> [!NOTE]
> Instalē tailscale uz sava datora vai telefona, no kā vēlies pieslēgties attālināti ārpus lokālā WIFI tīkla https://tailscale.com/download

ieliek uzprogrammēto SD karti Raspberry PI

> [!IMPORTANT]
> Lai pieslēgtos Raspberry PI pirmo reizi, pievieno ethernet vadu pie datora no Raspberry PI

## Pieslēgšanās Raspberry PI

Uz datora atver termināli
- Uz Windows meklētājā ieraksta `Command Prompt`
- Uz MacOS meklētājā ieraksta `Terminal`
- Uz linux tu jau zini kā

un ievada komandu:
```bash
ssh raspberry@iris
```
Ievada paroli (**Jāievēro lielie burti**)
```
Iris2
```

## WIFI tīkla uzstādīšana

jāuzstāda wifi izmantojot komandu
```bash
sudo raspi-config
```

Izmantojot bultiņas un `enter`, lai izvēlētos vai `esc`, lai dotos atpakaļ:
Izvēlēties `System Options`
<img width="1169" height="671" alt="image" src="https://github.com/user-attachments/assets/150f0ac7-3465-48d4-9de8-cc23584d9957" />

Izvēlēties `Wireless LAN`
<img width="1102" height="656" alt="image" src="https://github.com/user-attachments/assets/22bc20aa-94fa-4390-a95d-74929f23bc40" />

Ievadīt WIFI tīkla nosaukumu
<img width="828" height="560" alt="image" src="https://github.com/user-attachments/assets/39b38567-46c9-4237-9541-5e5f4d7bf5d3" />

Ievadīt WIFI tīkla paroli
<img width="1007" height="667" alt="image" src="https://github.com/user-attachments/assets/4efb17c3-ef5e-4cd7-923c-0c31d35416e4" />

### Iziet ārā no konfigurācijas izvēloties `back` vai arī spiežot `esc`

## Tailscale instalēšana

>[!IMPORTANT]
>Pirms mēģini uzstādīt tailscale uz Raspberry PI, pārliecinies, ka esi instalējis tailscale uz sava datora vietnē https://tailscale.com/download lai varētu pieslēgties gan no lokālā WIFI tīkla un arī attālināti no jebkuras ierīces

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
