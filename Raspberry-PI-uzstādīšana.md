# Raspberry PI uzstādīšana izmantojot gatavu image failu

### Vispirms jānolādē Tailscale uz sava datora

ieliek uzprogrammēto SD karti Raspberry PI

Pievieno ethernet vadu pie datora un Raspberry PI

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

jāuzstāda wifi izmantojot komandu
```bash
sudo raspi-config
```

Izmantojot bultiņas un `enter`, lai izvēlētos vai `esc`, lai dotos atpakaļ:
Izvēlēties `System Options`
<img width="1169" height="671" alt="image" src="https://github.com/user-attachments/assets/150f0ac7-3465-48d4-9de8-cc23584d9957" />

Izvēlēties `Wireless LAN`
<img width="1668" height="826" alt="image" src="https://github.com/user-attachments/assets/848a6707-4ad9-4d10-9af0-bf2cbd280b4a" />

Ievadīt WIFI tīkla nosaukumu
<img width="828" height="560" alt="image" src="https://github.com/user-attachments/assets/39b38567-46c9-4237-9541-5e5f4d7bf5d3" />

Ievadīt WIFI tīkla paroli
<img width="1673" height="833" alt="image" src="https://github.com/user-attachments/assets/63bb4306-a4d8-45e9-9061-ec2b01262f9d" />

### Iziet ārā no konfigurācijas izvēloties `back` vai arī spiežot `esc`

jāielādē Tailscale un jāseko programmas norādītajiem soļiem ielogojoties savā tailscale profilā
```
curl -fsSL https://tailscale.com/install.sh | sh
```
