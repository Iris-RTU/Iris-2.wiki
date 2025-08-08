# Image faila sagatavošana uzstādīšanai gala lietotājam

## Win32 Disk Imager
https://sourceforge.net/projects/win32diskimager/

## Nomainīt hostname
Nomainīt hostname uz `iris` izmantojot:
```bash
sudo raspi-config
``` 

## Izdzēst datubāzes (InfluxDB)
ieiet influx klientā izmantojot komandu:
```
influx
```
izdzēst datubāzi izmantojot komandu un pēc tam izveidot svaigu datubāzi:
```
DROP DATABASE mydb
CREATE DATABASE mydb
```

## Izdzēst Tailscale
```bash
sudo apt-get remove tailscale -y
```
