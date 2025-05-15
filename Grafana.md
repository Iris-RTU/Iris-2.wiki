Grafana ir datu vizualizācijas rīks, kas ļauj veidot interaktīvus paneļus datu uzraudzībai un izpētei no dažādiem datu avotiem.

> [!NOTE]
> Grafana instalācijas pamācība - [Grafana instalācija](Programmatūras-instalācija#24-grafana-instalēšana)
>
> Grafana konfigurācijas pamācība - [Grafana konfigurācija](Programmatūras-konfigurācija#3-grafana-konfigurācija)

Lai izveidotu jaunu Grafana dashboard kreisajā sānu panelī jānospiež uz `Dashboards` un tad `New Dashboard`.

![image](https://github.com/user-attachments/assets/c60d2878-55f6-4b99-8ab8-5a59062a9a2f)

![image](https://github.com/user-attachments/assets/fee15f9a-22af-43de-a761-97a027aae045)

> [!NOTE]
> Pirms vizualizācijas izveides jāpievieno mainīgie `variables`, lai būtu iespējams interaktīvi izvēlētis kuru datus vizualizēt.

Lai izveidotu variables ir jānospiež uz settings,

![image](https://github.com/user-attachments/assets/4e530b8e-0569-4049-b6f6-df1f6a6cd4f9)

tad jādodas uz `variables` sadaļu.

![image](https://github.com/user-attachments/assets/163cb1b9-526c-4b91-9277-489a68a4ceb4)

Lai pievienotu mainīgo jānospiež `add variable`

![image](https://github.com/user-attachments/assets/36db98b5-49fb-4908-928f-15c7548c3987)

Pie variable type jāizvēlas `Custom`, lai būtu iespēja pašam definēt katru mainīgā vērtību.

![image](https://github.com/user-attachments/assets/482e08d0-adcb-4cb1-8a13-7c9319486513)

Jānosauc mainīgais pie `Name`.

![image](https://github.com/user-attachments/assets/e1562c6c-29f3-439b-8448-f2e5ebd02ec1)

Pie `Custom Options` jāpievieno visas mainīgā vērtības atdalītas ar komatu.

![image](https://github.com/user-attachments/assets/36e124b6-e9b1-4e2f-9409-4ab7961a3c5a)

Un jāatlasa `Multi-value` opcija, lai būtu iespējams vizualizēt vairākus grafiku vienlaicīgi.

![image](https://github.com/user-attachments/assets/b7df3c12-340d-4be1-a31f-d478d1e07307)

Beigās jāpārbauda vai `Preview of values` izskatās sakarīgi un tad jādodās atpakaļ uz mainīgo sarakstu nospiežot `Back to list`.

![image](https://github.com/user-attachments/assets/625e8fff-6723-4aeb-aace-c45ef25db3f5)

> [!NOTE]
> Pievieno pārējos mainīgos kā redzams nākamajā attēlā

![image](https://github.com/user-attachments/assets/52bbc63d-6692-49fb-bf48-3fda9ac86989)

Jāpievieno vēl `sensorID` mainīgais, lai būtu iespēja filtrēt datus pēc sensoru ID

![image](https://github.com/user-attachments/assets/d5e5c595-5ff5-4aee-ba3d-b9d678898de1)

Šim mainīgajam ir jāizmanto `Query` mainīgā tips ar šo InfluxDB query, lai automātiski nolasītu visus sensoru ID.

![image](https://github.com/user-attachments/assets/043627a4-5f8f-4114-99a1-f5fe63715619)

Izvēlieties InfluxDB datu avotu un zemāk pārbaudiet vai vaicājums strādā nospiežot `Run Query`

![image](https://github.com/user-attachments/assets/aacf7352-73f0-4823-9d1d-7e658dc99880)

___

Tagad jāizveido vizualizācijas panelis nospiežot `Add visualization`

![image](https://github.com/user-attachments/assets/8ba9ef96-d25f-4e78-868f-ab70c77eb626)

Tad jāizvēlas iepriekš pievienotais data source

![image](https://github.com/user-attachments/assets/30194ffa-5391-4b22-9666-7d3dd5f7ae22)

Labajā pusē jānospiež uz zīmuļa, lai pārietu uz `raw query mode`, lai būtu iespēja rakstīt pielāgotus vaicājumus

![image](https://github.com/user-attachments/assets/0b5261b9-dced-4b47-a012-82db8243246b)

Tālāk jāievada sekojošais query un jāspiež `Add Query` apakšā.

![image](https://github.com/user-attachments/assets/4dc7ac26-cba9-4a05-b604-fa2a5ac541ce)

```flux
timestart = uint(v: v.timeRangeStart)
timestop = uint(v: v.timeRangeStop)
duration = duration(v:timestop - timestart)

from(bucket: "mydb")
  |> range(start: v.timeRangeStart, stop: v.timeRangeStop)
  |> filter(fn: (r) => r._measurement =~ /^(${sensor:regex})$/)
  |> filter(fn: (r) => r._field       =~ /^(${dataType:regex})$/)
  |> filter(fn: (r) => 
    if r._field == "temperature" then (r._value >= 1 and r._value <= 50.0) else
    if r._field == "humidity"    then (r._value >= 10.0 and r._value <= 100.0) else
    if r._field == "co2"         then (r._value >= 200.0 and r._value <= 3000.0) else
    if r._field == "voltage"     then (r._value >= 3.0  and r._value <= 5.0)    else
    if r._field == "PH"          then (r._value >= 2.0  and r._value <= 13.0)   else
    if r._field == "EC"          then (r._value >= 0.07 and r._value <= 50000.0)
    else false)
  |> aggregateWindow(every: 
  if int(v:duration) <= int(v:2d) then  1m
  else if int(v:duration) <= int(v:7d) then 5m
  else if int(v:duration) <= int(v:1mo) then 1h 
  else 1d, fn:mean)
  // |> aggregateWindow(every: 30m, fn: mean)
```

Jaunajā vaicājumā jāpievieno sekojošais kods.

![image](https://github.com/user-attachments/assets/38800404-cca6-4850-ab26-a2486023ac46)

```
timestart = uint(v: v.timeRangeStart)
timestop = uint(v: v.timeRangeStop)
duration = duration(v:timestop - timestart)

from(bucket: "mydb")
  |> range(start: v.timeRangeStart, stop: v.timeRangeStop)
  |> filter(fn: (r) => r._measurement =~ /^(${sensorRight:regex})$/)
  |> filter(fn: (r) => r._field       =~ /^(${dataTypeRight:regex})$/)
  |> filter(fn: (r) => 
    if r._field == "temperature" then (r._value >= 1 and r._value <= 50.0) else
    if r._field == "humidity"    then (r._value >= 10.0 and r._value <= 100.0) else
    if r._field == "co2"         then (r._value >= 200.0 and r._value <= 3000.0) else
    if r._field == "voltage"     then (r._value >= 3.0  and r._value <= 5.0)    else
    if r._field == "PH"          then (r._value >= 2.0  and r._value <= 13.0)   else
    if r._field == "EC"          then (r._value >= 0.07 and r._value <= 50000.0)
    else false)
  |> aggregateWindow(every: 
  if int(v:duration) <= int(v:2d) then  1m 
  else if int(v:duration) <= int(v:7d) then 5m
  else if int(v:duration) <= int(v:1mo) then 1h 
  else 1d, fn:mean)
  // |> aggregateWindow(every: 30m, fn: mean)
```

Lai otrajam vaicājumam y ass dati rādītos labajā pusē jāpievieno `field override` ar `fields returned by query` un jāizvēlas otrā vaicājuma burts, kas šājā gadījumā ir C.

![image](https://github.com/user-attachments/assets/dde783a9-22e0-454c-99c2-4ece8378cf8c)

Pie šī `override` jāpievieno `ovveride property` ar `Axis > Placement` un jāuzstāda uz `Right`.

![image](https://github.com/user-attachments/assets/5ed82dc5-639a-4e48-9dfe-db32f18da7a9)

![image](https://github.com/user-attachments/assets/b7e9cbdd-bcb6-44c8-a8fa-15e4b3fa5257)

