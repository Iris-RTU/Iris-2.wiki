# SD kartes uzprogrammēšana izmantojot gatavu image failu

## Vajadzīgā programmatūra
Noklikšķinot uz zilās saites atvērsies balenaEtcher mājaslapa.
https://etcher.balena.io/

![image](https://github.com/user-attachments/assets/0edcd067-a09c-41c8-97c3-1c879a52835d)

Tālāk jāklikšķina uz `Download Etcher` un jāizvēlās atbilstošā versija datoram.
- Ja izmantotais dators izmanto Windows operētājsistēmu tad jāklikšķina zilā `Download` poga pie `Etcher for Windows (x86|x64) (Installer)`, kas ir domāta Windows versijai.
- Ja izmantotais dators ir Apple firmas dators un tas ir **vecāks** par 2020. gadu tad jāklikšķina `Download` pie `Etcher for macOS` versijas.
- Ja izmantotais dators ir Aplle firmas dators un tas ir **jaunāks** par 2020. gadu tad jāklikšķina `Download` pie `Etcher for macOS **(arm64)**` versijas.
- Ja nav zināms, kas par datoru tiek izmantots tad vajag klikšķināt uz `Etcher for Windows (x86|x64) (Installer)` Windows versijas.

<img src="https://github.com/user-attachments/assets/11f38fa9-a096-47ce-a44c-7476caa78725" />

Tālāk jāgaida kad lejupielādēsies balenaEtcher uzstādīšanas programmatūra.

<img src="https://github.com/user-attachments/assets/26499e69-2fc1-458e-b438-30adce90dfce" />

<img alt="image" src="https://github.com/user-attachments/assets/e2171a4b-8d4e-4bdf-a5b8-99ffde69a7c8" />

Kad tā pabeidz lādēties, vienkārši jānoklikšķina augšējā labajā stūrī uz lejupielāžu pogas un jānoklikšķina uz tikko ielādētā faila.


## Uzprogrammēšanas soļi
Iespraust Raspberry PI micro SD karti datorā

Atverot programmu jāizvēlas `Flash from file`

![image](https://github.com/user-attachments/assets/9175e0ce-09c6-4278-a6ca-2a81c0849d75)

Jāatrod lejupielādētais image fails, šajā gadījumā `Iris2.img`

![image](https://github.com/user-attachments/assets/1cabf397-c28b-4c07-8a03-5243124da8b5)

Tālāk jāspiež uz `Select target` un jāizvēlas SD karte

![image](https://github.com/user-attachments/assets/da245cb7-3f3e-4af3-8f0f-b8c62d281a36)

Beigās jānospiež `Flash!` un jāgaida līdz image fails uzprogrammējas uz SD kartes

![image](https://github.com/user-attachments/assets/79b016de-fbbc-4c2a-b2a4-a8f250bef4cb)

Jāizņem SD karte un jāieliek Raspberry PI

### Tālāk dodies uz [Kā uzstādīt Raspberry PI](Raspberry-PI-uzstādīšana)