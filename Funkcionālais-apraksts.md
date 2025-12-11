## Īss funkcionāls apraksts — Sensora modulis

Sensora modulis ir enerģētiski efektīvs, mobilais IoT (Internet of Things) sensora elements, kas paredzēts vides parametru mērīšanai un monitorēšanai decentralizētā automatizētās vadības sistēmā. Modulis izmanto mikrokontrolleri un dažādus sensorus, lai sistēmiski nolasītu, apstrādātu un nosūtītu datus par konkrētiem fiziskiem parametriem.

### Ko tas dara
Sensora modulis veic šādas galvenās funkcijas:
- Mēra fiziskos parametrus, piemēram:
  - temperatūru un mitrumu (TH)
  - gaisa CO₂ līmeni plus mitrumu un temperatūru (THCO₂)
  - elektrisko vadītspēju (EC)
  - pH līmeni šķīdumos
  - augsnes mitrumu (SH)
- Apstrādā sensora signālus un pārveido tos par digitāliem datiem.
- Veido regulārus datu ziņojumus ar konfigurējamu periodu, kas nosaka, cik bieži dati tiek nolasīti un nosūtīti tālāk.
- Optimizē enerģijas patēriņu tā, lai modulis varētu darboties no baterijas iespējami ilgi.

### Kāpēc tas ir nepieciešams
Sensora modulis ir sistēmas pamatkomponents, kas nodrošina centralizētai vadībai nepieciešamos mērījumu datus reālajā laikā. Tas ļauj:
- izkliedētu mērpunktu kontroli
- automatizētu lēmumu pieņemšanu vadības sistēmā (piemēram, ventilācijas vai laistīšanas aktivizēšana)
- modulāru paplašināmību, jo to var pielāgot dažādiem sensoru veidiem

### Kā tas darbojas
1. **Datu nolasīšana:**  
   Sensoru signāli tiek nolasīti mikrokontrollerī, izmantojot analogo vai digitālo ievadi, vai komunikācijas protokolu.
2. **Datu apstrāde:**  
   Mikrokontrolleris pārveido iegūtos mērījumus, pielieto nepieciešamās kalibrācijas un formatē datus.
3. **Datu periods:**  
   Lietotājs var konfigurēt periodu, cik bieži tiks nodoti mērījumi.
4. **Datu nosūtīšana:**  
   Pēc apstrādes dati tiek nosūtīti uz centrālo mezglu, kur tie tiek analizēti, vizualizēti un integrēti vadības procesos.

---

**Kopsavilkumā:** sensora modulis ir decentralizēts IoT elements, kas autonomi mēra, apstrādā un nosūta vidi raksturojošus datus, ļaujot realizēt automatizētās vadības un monitoringa funkcijas lauksaimniecības aplikācijās.
