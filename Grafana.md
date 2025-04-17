Grafana ir datu vizualizācijas rīks, kas ļauj veidot interaktīvus paneļus datu uzraudzībai un izpētei no dažādiem datu avotiem.

> [!NOTE]
> Grafana instalācijas pamācība - [Grafana instalācija](Programmatūras-instalācija#24-grafana-instalēšana)
>
> Grafana konfigurācijas pamācība - [Grafana konfigurācija](Programmatūras-konfigurācija#3-grafana-konfigurācija)




![image](https://github.com/user-attachments/assets/13f3fc46-7a94-4b90-aa08-1353e6cfc6b8)

# TODO: 

kā izveidot dashboard

kā uzstādīt mainīgos `variables`

kā izveidot paneli:

* query rakstīšana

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

* override fields query axis placement right

![image](https://github.com/user-attachments/assets/b7e9cbdd-bcb6-44c8-a8fa-15e4b3fa5257)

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
