# Papildu konfigurācija un lietošana

### 5.1. InfluxDB (v1 klients)

InfluxDB v1 datubāzi pārvalda, izmantojot `influx` komandrindas klientu.
> [!NOTE]
> **Piezīme:** InfluxDB v1 ir vecāka versija. Jaunākā ir v2 (v3 vēl ir beta versijā), kas piedāvā interaktīvu grafisko vidi.  Ja sākat jaunu projektu, apsveriet iespēju lietot InfluxDB v2 vai jaunāku.

*   **Datubāzes izveide:**
    1.  Palaidiet klientu terminālī: `influx`
    2.  Izveidojiet datubāzi (piemēram, ar nosaukumu `mydb`):
        ```sql
        CREATE DATABASE mydb
        ```
    3.  Izejiet no klienta:
        ```sql
        exit
        ```

*   **Dažas noderīgas `influx` komandas:**
    ```sql
    SHOW DATABASES       -- Parāda visas datubāzes
    USE mydb             -- Izvēlas datubāzi 'mydb' turpmākajām komandām
    SHOW MEASUREMENTS    -- Parāda visas datu tabulas (measurements) izvēlētajā datubāzē
    SHOW USERS           -- Parāda visus InfluxDB lietotājus
    SELECT * FROM "nama_tabula" LIMIT 10 -- Parāda pirmos 10 ierakstus no norādītās tabulas (ja tabulas nosaukumā ir speciālas rakstzīmes, lietojiet pēdiņas)
    ```

### 5.2. Node-RED Paletes

Lai Node-RED varētu mijiedarboties ar InfluxDB un veidot vizuālu paneli, instalējiet papildu paletes:

1.  Atveriet Node-RED savā pārlūkprogrammā (`http://<RASPBERRY_PI_IP_ADRESE_VAI_NOSAUKUMS>:1880/`).
2.  Dodieties uz izvēlni (☰ ikona augšējā labajā stūrī) -> `Manage palette`.
3.  Atveriet `Install` cilni.
4.  Meklējiet un instalējiet šādas paletes:
    *   `node-red-contrib-influxdb` (Lai sūtītu datus uz InfluxDB un nolasītu tos)
    *   `node-red-contrib-ip` (Noder IP adreses iegūšanai, ja nepieciešams)
    *   `node-red-dashboard` (Lai veidotu lietotāja saskarnes un paneļus tieši Node-RED)

### 5.3. Grafana Konfigurācija

Lai Grafana grafikus varētu iegult (embed) Node-RED dashboard vai citās vietnēs, un lai tā varētu piekļūt InfluxDB datiem, ir jāveic dažas konfigurācijas darbības.

1.  **Iegulšanas (Embedding) un Anonīmā piekļuve:**

    *   Atveriet Grafana konfigurācijas failu rediģēšanai:
        ```bash
        sudo nano /etc/grafana/grafana.ini
        ```
    *   Atrodiet `[security]` sadaļu. Noņemiet semikolu (`;`) no sākuma rindai `allow_embedding` un nomainiet vērtību uz `true`:
        ```ini
        # Set to true if you want to allow browsers to render Grafana in a <frame>, <iframe>, <embed> or <object>. Default is false.
        allow_embedding = true
        ```
    *   Atrodiet `[auth.anonymous]` sadaļu. Noņemiet semikolu (`;`) no sākuma rindai `enabled` un nomainiet vērtību uz `true` (lai atļautu anonīmu piekļuvi paneļiem):
        ```ini
        # enable anonymous access
        enabled = true
        ```
        *Ja vēlaties, lai anonīmie lietotāji varētu tikai skatīties, pārliecinieties, ka zemāk esošais `org_role` ir iestatīts uz `Viewer`.*
    *   Saglabājiet failu (`Ctrl+O`, `Enter`) un aizveriet redaktoru (`Ctrl+X`).
    *   Restartējiet Grafana servisu, lai izmaiņas stātos spēkā:
        ```bash
        sudo systemctl restart grafana-server.service
        ```

2.  **Datu avota (Data Source) izveide Grafana (ar Flux):**

   > [!IMPORTANT]
   > Ja izmanojiet InfluxDB v2, jums būs nepieciešams InfluxDB **API Token** ar atbilstošām tiesībām lasīt datus no jūsu Bucket. To var izveidot InfluxDB lietotāja saskarnē.

![image](https://github.com/user-attachments/assets/3fe3ba13-7d6f-4c9b-abd7-5384f631b6ac)

 *   Pieslēdzieties Grafana (`http://<RASPBERRY_PI_IP_ADRESE_VAI_NOSAUKUMS>:3000/`).
 *   Kreisajā izvēlnē dodieties uz `Connections` -> `Data Sources`.
 *   Noklikšķiniet `Add data source`.
 *   Izvēlieties `InfluxDB`.
 *   Konfigurējiet datu avotu:
     *   **Name:** `InfluxDB Flux` (vai cits aprakstošs nosaukums, piem., `influxdb_mydb`)
     *   **Query Language:** Izvēlieties `Flux`
     *   **HTTP -> URL:** `http://localhost:8086` (Jo Grafana un InfluxDB darbojas uz tā paša Raspberry Pi)
     *   **Auth:** Atstājiet Basic Auth, TLS Client Auth, utt., izslēgtus, ja vien nav specifiska konfigurācija. Autentifikācija notiek ar Token.
     *   **InfluxDB Details:**
         *   **Organization:** Ievadiet savu InfluxDB organizācijas nosaukumu (piemēram, `admin` vai jūsu izveidoto).
         *   **Token:** Ja izmantojiet InfluxDB v2, tad pievienojiet izveidoto API token
         *   **Default Bucket:** Ievadiet InfluxDB Bucket nosaukumu, no kura primāri nolasīsiet datus (piemēram, `mydb`).
 *   Noklikšķiniet `Save & test`. Ja viss ir pareizi (URL, organizācija, token, bucket ir atrasts), parādīsies paziņojums par veiksmīgu savienojumu (piemēram, "Datasource is working. Found X buckets").



Tagad jūsu Grafana ir konfigurēta darbam ar InfluxDB, izmantojot Flux vaicājumu valodu.
