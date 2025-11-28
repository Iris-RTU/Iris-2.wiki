Vadības centrs ir balstīts uz Raspberry Pi vienplates datora, kas nodrošina datu apstrādi, uzglabāšanu un vizualizāciju.

Projekta programmatūra balstās uz atvērtā koda risinājumiem:
* **Node-RED:** Datu plūsmas vadībai un loģikas izstrādei.
* **InfluxDB:** Laikrindu datubāze sensoru datu uzglabāšanai.
* **Grafana:** Datu vizualizācijai un paneļu (dashboards) izveidei.

## Node-RED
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
    Sistēmas "veselības" pārbaude. Šeit vienuviet redzams saraksts ar visiem sensoriem – kad tie pēdējo reizi devuši ziņu un kāds ir to baterijas līmenis. Ja kāds sensors ir "nomiris" vai rāda muļķības, šeit to var redzēt un izdzēst no saraksta.

*   **LIVE DATA:**
    Kas notiek tieši tagad? Šeit skrien "dzīvie" grafiki ar pēdējiem mērījumiem (temperatūra, mitrums, CO2 u.c.). Ideāli piemērots, lai ātri uzmestu aci un saprastu – viss ir kārtībā vai kaut kas jālabo.

*   **Data select grafiks / SensorID grafiks:**
    Iespēja parakņāties vēsturē. Šī sadaļa izmanto **Grafana** jaudu, ļaujot tev pašam salikt grafiku – izvēlies laika periodu, konkrētu sensoru un salīdzini datus (piemēram, kā mainījās mitrums, kad uzkāpa temperatūra).

*   **relay-control:**
    Galvenā vadības pults. Šeit tu kontrolē "dzelžus" (laistīšanu, ventilatorus, gaismas). Ir trīs veidi, kā to darīt:
    1.  **Manual:** Slēdz iekšā/ārā ar roku (kā gaismas slēdzi).
    2.  **Schedule:** Iestati laikus, kad kam jāstrādā (piem., laistīt no 8:00 līdz 8:15).
    3.  **Sensor-based:** Gudrais režīms – piemēram, "ieslēdz ventilatoru, ja temperatūra ir virs 25°C".

*   **RPi Data:**
    Kā jūtas pats dators (Raspberry Pi)? Te var redzēt, vai procesors nekarst un vai pietiek atmiņas. Te atradīsi arī pogas, lai droši restartētu vai izslēgtu sistēmu.


## InfluxDB