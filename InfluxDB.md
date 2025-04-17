InfluxDB ir laika rindu datubāze, kas optimizēta lielu apjomu laikā indeksētu datu (piemēram, sensoru rādījumu, metrikas) ātrai glabāšanai un apstrādei.

> [!NOTE]
> InfluxDB instalācijas pamācība - [InfluxDB instalācija](Programmatūras-instalācija#23-influxdb-instalēšana-v1x)
>
> InfluxDB konfigurācijas pamācība - [InfluxDB konfigurācija](Programmatūras-konfigurācija#1-influxdb-v1-klients)


## Dažas noderīgas `influx` komandas:

Lai palaistu InfluxDB clienta termināli izmanto `influx` komandu.

```sql
    SHOW DATABASES       -- Parāda visas datubāzes
    USE mydb             -- Izvēlas datubāzi 'mydb' turpmākajām komandām
    SHOW MEASUREMENTS    -- Parāda visas datu tabulas (measurements) izvēlētajā datubāzē
    SHOW USERS           -- Parāda visus InfluxDB lietotājus
    SELECT * FROM "nama_tabula" LIMIT 10 -- Parāda pirmos 10 ierakstus no norādītās tabulas (ja tabulas nosaukumā ir speciālas rakstzīmes, lietojiet pēdiņas)
```