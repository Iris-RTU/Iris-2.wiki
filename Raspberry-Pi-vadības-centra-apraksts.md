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
Iespējams redzēt jaunākos datus no katra sensora un problēmas ar sensoriem.
<img src="https://github.com/user-attachments/assets/16ffc3d9-287a-4dd2-b6a0-2320d2cf0d3d" />

*   **LIVE DATA:**
Redzami grafiki par pēdējo dienu no katra sensora. (Nav saistīts ar InfluxDB vai Grafana)
<img src="https://github.com/user-attachments/assets/2e358e89-f8c8-4a53-a288-8a77bf4f70a2" />

*   **Data select grafiks:**
<img src="https://github.com/user-attachments/assets/ec10eb5f-bf5e-4e4b-addd-7742eff62d7f" />
<img src="https://github.com/user-attachments/assets/99316c17-5814-4ce5-b4f8-6a7b4c770646" />
<img src="https://github.com/user-attachments/assets/101d83f8-af4e-4040-886f-889d45cd5a19" />

*  **SensorID grafiks:**
<img src="https://github.com/user-attachments/assets/12b9f8cd-59f6-4c00-8678-f1c9b172fc1c" />
<img src="https://github.com/user-attachments/assets/a47f9613-2b88-4cf3-bda7-b611ba78f686" />

*   **relay-control:**
<img src="https://github.com/user-attachments/assets/7649b6ce-493d-4833-adc5-34322faecae5" />

*   **RPi Data:**
<img src="https://github.com/user-attachments/assets/2f927c8e-00b3-48b8-ac97-31cc518e0fa7" />


## InfluxDB