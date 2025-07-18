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

jāielādē Tailscale un jāseko programmas norādītajiem soļiem ielogojoties savā tailscale profilā
```
curl -fsSL https://tailscale.com/install.sh | sh
```
