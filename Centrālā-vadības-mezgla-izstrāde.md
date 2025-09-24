# Pamācība

Izveidotas detalizētas pamācības parastajam lietotājam un advancētam lietotājam.
Parastajam lietotājam ir īsa un vienkārša pamācība ar minimāli vajadzīgajām darbībām, lai uzstādītu savu Raspberry Pi.
Advancētam lietotājam ir pamācība ar visu kā uzstādīt “jaunu" Raspberry Pi no sākuma un izskaidrotas tehniskās lietas.
Abas pamācības pieejamas Github vietnē:
https://github.com/TailGuy/Iris-2/wiki

<img src="https://github.com/user-attachments/assets/f2ed31c0-7d01-4f3f-9ee8-9acf98992953" />

## Raspberry Pi

### HC-12 radio modulis

HC-12 radio modulim tika pievienota automātiska kanāla un jaudas uzstādīšana ieslēdzot Raspberry Pi izmantojot Node-RED vadības sistēmu, lai pārliecinātos, ka radio modulis vienmēr būtu uzstādīts uz kanālu 100 ar frekvenci 473.0MHz un uz lielāko jaudu - 20 dBm.

## Programmatūra

### Node-RED

#### Grafiku ģenerēšana

Tika pievienota jauna grafiku ģenerēšanas sistēma, kas izmanto individuālu sensora ID. Tas katram sensoram ir unikāls un ļauj vizualizēt datus no jebkura atsevišķa sensora vai sensoru grupas.

<img src="https://github.com/user-attachments/assets/5502c35d-7d16-4177-9276-bd3886722378" />

Oriģinālajai sistēmai tika pārveidota grafana saites ģenerēšanas sistēma, kas dinamiski izvēlas IP adresi, lai būtu iespēja vizualizēt datus gan pie lokālā interneta tīkla, gan arī attālināti caur tailscale neatkarīgi no lietotāja atrašanās vietas. (Šī funkcija tika arī ieviesta jaunajā versijā)

Izvēlnes tika pārveidotas, lai būtu dinamiskas un rādītu tikai eksistējošos datus.
Joprojām tiek rādīti visi sensoru tipi, bet sensoru ID un datu tipi tiek rādīti tikai no tiem, kas eksistē datubāzē.

<img src="https://github.com/user-attachments/assets/068b79f7-ca75-4f4a-87bd-dc2d7c413a5c" />

#### Lietotāja vides uzlabošana

Nomainītas ikonas katrai lapai, lai vienkāršāk atšķirtu katru lapu.

<img src="https://github.com/user-attachments/assets/ba476e09-5e49-46f4-b7ae-383c7d73ca41" />

## Grafana

Grafiku ģenerēšanas sistēma tika pārveidota lai izmantotu `flux` vaicājumu valodu, kas būtiski uzlaboja grafiku ģenerēšanas veiktspēju un arī ļāva pārveidot vaicājumus, lai būtu iespējams sarežģītākas un dinamiskākas sistēmas Node-RED paneļu izvēlnēm, tādējādi dodot iespēju vizualizēt tikai tādus datus, kas ir pieejami datubāzē.
Dinamiskie mainīgie tagad tiek automātiski aizpildīti tikai ar esošajiem datiem no datu bāzes.

<img src="https://github.com/user-attachments/assets/c167b37d-2c34-4396-a660-82eebdce22b5" />

## InfluxDB

Sensoru ID tagad tiek rakstīts kā `tag` nevis `field`, ļaujot būtiski uzlabot veiktspēju dinamiskajām sistēmām, kuras tika ieviestas Grafana un Node-RED. `tag` ieraksti tiek automātiski indeksēti, kas ļauj tos viegli filtrēt, nevis pārskatīt katru `field`, kas ir daudz neefektīvāk.
InfluxDB sistēma pagaidām netiks atjaunota uz influxDB v2, lai projektu būtu iespējams palaist uz vecākas 3. paaudzes Raspberry Pi.