#calibration#

kopš 2026. gada novembra ir atjaunināta sensoru kalibrācija. Atšķirībā no bijušā koda, nav vairākas reizes jāpārlādē kods.
Tagad viss nepieciešamais kalibrācijai ir iekļauts esošajā kodā.

   kas nepieciešamais kalibrācijai

   1.   jābūt sensora modulī ieinstalēts jaunākais kods, atbilstoši sensora tipam.
   2.   lai iesāktu kalibrāciju nepieciešams savienojums ar datoru (Caur UART)
   3.   Atvērtai ArduinoIDE programmēšanas vide ar Serial monitor logug atvērtu
   4.   sensora blokam jābūt operacionālam (ja nav strāva nevar kalibrēties)
   5.   Sagatavoti maisijumi priekš ūdens sensoriem (priekš pH sensora 4pH, 7pH, 10pH. priekš EC sensora...)
> [!IMPORTANT] 
> gaisa sensoriem nekas nav jāsagatavo, tas jākalibrē ārpusē, tīrā gaisā.

##kā iesākt kalibrāciju##

1. Savienot sensoru ar datoru. nepieciešams izmantot uz Arduino augšpuses pieejamos kontaktus. TX -> RX, RX -> TX, GND -> GND

> [!WARNING] 
> esiet uzmanīgi lai nesavienot Arduino Vcc kontaktu ar jebko. Savienojot to ar UART Adaptera 3.3V vai 5V veidojas neizsargāts savienojums uz batteriju, kas var iznīcināt Mikrokontroleri, vai sliktāk, datora USB portu!
> Ja nepieciešams uzlādēt sensoru izmantot lādēšanas micro USB portu uz Sensora moduļa.

2. piespiest RESET pogu, kas atrodas uz Arduino virspuses (iesaku nospiest ar nagu)

3. Serial monitor logā sagaidīt atbildi no Sensora, kad var uzsākt kalibrāciju.
<img width="694" height="185" alt="Screenshot_20261123_000557" src="https://github.com/user-attachments/assets/a9b1263d-f014-4c59-ac28-5706a74e9f70" />

4. nospiest uz tastatūras 'ENTER' (pārliecinaties ka ir uzklikšķināts uz Serial monitor ieejas lodziņa)

5. Tagad iznesiet svaigā gaisā (balkons, dārzs galvenais lai ir pasargāts no elementiem)

6. Atstāt kalibrēt stundu vai vairāk. (Sensiron pats iesaka atstāt kalibrēt uz stundu, bet to darīt 7 dienas pēc kārtas.)

7. lai beigtu kalibrēt, nepieciešams piespiest restart un izslēgt, ieslēgt barošanu.

8. done. 
