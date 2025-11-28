Vadības centrs ir balstīts uz Raspberry Pi vienplates datora, kas nodrošina datu apstrādi, uzglabāšanu un vizualizāciju.

Projekta programmatūra balstās uz atvērtā koda risinājumiem:
* **Node-RED:** Datu plūsmas vadībai un loģikas izstrādei.
* **InfluxDB:** Laikrindu datubāze sensoru datu uzglabāšanai.
* **Grafana:** Datu vizualizācijai un paneļu (dashboards) izveidei.

## Node-RED
### Noklusējuma paroles un saites

| Rīks     | saite             | username    | password            | piezīmes                                                                                                                                    |
|----------|-------------------|-------------|---------------------|---------------------------------------------------------------------------------------------------------------------------------------------|
| Node-RED | http://iris:1880/ | ```admin``` | ```administrator``` | Atkarīgs, no tā, ko uzstādīja Node-RED instalēšanas procesā (TIKAI ADVANCĒTIEM LIETOTĀJIEM, ja uzstādīts caur image failu, šo soli izlaist) |
| Grafana  | http://iris:3000/ | ```admin``` | ```admin```         | Pēc ielogošanās, sistēma prasīs uzstādīt paroli, kas nav `admin`                                                                            


### Node-RED datu ievākšanas modulis var apstrādāt šādus datus:
*   **$TH:** Temperatūra, gaisa mitrums, barošanas spriegums
*   **$THCO2:** Temperatūra, gaisa mitrums, CO2 līmenis, barošanas spriegums
*   **$EC:** Elektrovadītspēja (EC), barošanas spriegums
*   **$PH:** Skābuma līmenis (pH), barošanas spriegums
*   **$SH:** Augsnes mitrums (mērījuma vērtība un procenti), barošanas spriegums
*   **$cv:** CV mērījums, barošanas spriegums

### Node-RED dashboard
<img src="https://github.com/user-attachments/assets/03ffa327-7eae-4288-8824-4da594cbfbdb" />

*   **SENSOR STATUS:**

*   **LIVE DATA:**

*   **Data select grafiks / SensorID grafiks:**

*   **relay-control:**

*   **RPi Data:**


## InfluxDB