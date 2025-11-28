Vadības centrs ir balstīts uz Raspberry Pi vienplates datora, kas nodrošina datu apstrādi, uzglabāšanu un vizualizāciju.

Projekta programmatūra balstās uz atvērtā koda risinājumiem:
* **Node-RED:** Datu plūsmas vadībai un loģikas izstrādei.
* **InfluxDB:** Laikrindu datubāze sensoru datu uzglabāšanai.
* **Grafana:** Datu vizualizācijai un paneļu (dashboards) izveidei.

Node-RED datu ievākšanas modulis var apstrādāt šādus datus:
*   **$TH:** Temperatūra, gaisa mitrums, barošanas spriegums
*   **$THCO2:** Temperatūra, gaisa mitrums, CO2 līmenis, barošanas spriegums
*   **$EC:** Elektrovadītspēja (EC), barošanas spriegums
*   **$PH:** Skābuma līmenis (pH), barošanas spriegums
*   **$SH:** Augsnes mitrums (mērījuma vērtība un procenti), barošanas spriegums
*   **$cv:** CV mērījums, barošanas spriegums