# SENSORU MODUĻU TESTĒŠANA MEŽVIDU SILTUMNĪCĀ

21.02.2025 tikai veikts komandējums uz SIA LDL Mežvidu siltumnīcu, kura gaitā siltumnīcā tika uzstādīti 5 sensoru moduļu prototipi un viens centrālās iekārtas prototips (skat. tabulu 7.1.). Šie sensori darbojās visu pārskata periodu, nu turpina darboties arī uz doto mirkli (06082025).

**1. Tabula**

**Uzstādītie sensoru prototipi un uzstādīšanas vieta Mežvidu siltumnīcā**

| Sensora ID | Sensora veids | Uzstādīšanas vieta |
| :--- | :--- | :--- |
| - | Vadības centrs | 8. rinda 3 stabs (augšā) |
| ID1 | EC sensors | 8. rinda 3 stabs |
| ID2 | PH sensors | 8. rinda 3 stabs |
| ID3 | TH sensors (SHT31) | 8. rinda 3 stabs |
| ID4 | THCO2 sensors (SCD30) | 24. rinda 3 stabs |
| ID5 | CV sensors | 24. rinda 3 stabs |

Paši pirmie testēšanas rezultāti uzrādīja to, ka bija pirmais uzstādītais EC sensors rādīja nekorektus datus (skat. att. zemāk), kaut gan veicot sākotnējos testus laboratorijas apstākļos, rādījumi bija pietiekoši patiesi.

<img width="512" height="212" alt="image" src="https://github.com/user-attachments/assets/c772bef2-6c83-442e-b052-ba493a6d7fc2" />

*Att. 1. EC sensora dati*

Rādījumi saturēja tai skaitā arī negatīvās vērtības (grafikā nofiltrēts). Pēc sensora moduļa nomaiņas (maija beigās), dati kļuva ticami.

Papildus sensoru moduļu monitoringa dati par akumulatoru baterijas spriegumu (skat. att. zemāk) par pilno veiktās testēšanas periodu ļauj izdarīt provizoriskus secinājumus par sensoru moduļu reālo energoefektivitāti un aptuveno darbības ilgumu no vienas akumulatoru bateriju uzlādes (šeit var atgādināt, ka katrs sensoru modulis tika aprīkots ar 2 x Samsung INR18650-35E 3000mAh akumulatoru baterijām, datu sūtīšana tiek veikta reizi divās minūtēs).

<img width="960" height="720" alt="Untitled drawing (1)" src="https://github.com/user-attachments/assets/a80b6f8e-7db4-414c-adfc-3a3004beb7be" />
<img width="512" height="212" alt="unnamed" src="https://github.com/user-attachments/assets/7578c934-d35d-4e49-ad57-cf32dd4302ac" />

*Att. 2. Sensoru moduļu akumulatoru bateriju spriegumu dati*

Kā var redzēt, energoefektīvākais sensors ir TH sensors, tas varētu nostrādāt pilnu sezonu (vienu gadu) arī no vienas akumulatoru baterijas Samsung INR18650-35E 3000mAh.

Otrais pēc energoefektivitātes ir PH sensors, tam arī pilnai darba sezonai iespējams varētu pietikt viena minētās ietilpības akumulatoru baterija.

Trešais pēc energoefektivitātes seko THCO2 sensors. Tā palielināto enerģijas patēriņu pamatā nosaka CO2 mērīšanas algoritms. Dotajā testēšanas periodā, dati par CO2 šajā sensorā tika izgūti tikai uz katru 5 mērījumu (t.i. reizi 10 min). Neskatoties uz to, ar 2 x Samsung INR18650-35E 3000mAh akumulatoru baterijas iespējams var nepietikt pilnai darba sezonai.

Visbeidzot visenergoneefetīvākais izrādās EC sensors. Tas ir saistīts ar to, ka tas ir aprīkots ar savu individuālo mikrokontrolleri, kurš atkarībā no integrētām sensoru mikroshēmām veido ievērojami lielāku enerģijas patēriņu. Šo sensoru moduli ar 2 x Samsung INR18650-35E 3000mAh akumulatoru baterijām būtu jālādē aptuveni divreiz sezonā.

Norādītie sensoru darbības termiņi ir provizoriski, saistībā ar to, ka akumulatoru bateriju darba mūžu papildus var ietekmēt apkārtējā gaisa temperatūras un mitruma vērtības, u.c. parametri.

Papildus no akumulatoru bateriju sprieguma datiem varēja nevērot datu nestabilitāti PH sensoram aprīļa mēneša otrajā pusē un maija mēneša pirmajā pusē. Iemeslam netika atrasts skaidrojums, problēma atrisinājās pati pa sevi.

Dati par uzstādītā CV sensora energoefektivitāti nav apspriežami, jo tas darbojas no tīkla sprieguma (šāda sensora izstrāde uz akumulatoru baterija barošanas pamata navl ietderīga, dēļ liela kopēja sensora elementu enerģijas patēriņa).

Datu patiesumu no TH un THCO2 sensoriem apliecina savstarpējā sakritība (skat. att. zemāk).

<img width="960" height="720" alt="Untitled drawing (2)" src="https://github.com/user-attachments/assets/6efc4072-1618-4145-9006-612f3de535c4" />

*Att. 3. TH un THCO2 sensoru temperatūras datu salīdzinājums*

EC un PH, kā arī pabeigtā SoilH sensora dati tiks verificēti pret profesionālo mēraparatūru laboratorijas apstākļos nākamajā projekta periodā.