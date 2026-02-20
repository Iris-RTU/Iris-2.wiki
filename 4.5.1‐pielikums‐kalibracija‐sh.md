# (pielikums) SoilH izejas spriegums atkarība no ieejas sprieguma (salīdzinājums ar NE555)
plaši pieejamie, lētie zemes mitruma sensori izmanto NE555 taimeri, kurš darbības spriegums ir līdz 2.7V, pie zemāka to izvades spriegums strauji krīt (nav iekļauts grafikā).

<img width="480" height="288" alt="voltageDRY-SOILH" src="https://github.com/user-attachments/assets/aa78591a-f9f4-4f13-be5c-22dea7ceecf7" />

<img width="484" height="292" alt="wetwoltageoutput" src="https://github.com/user-attachments/assets/fa0bd3ef-42b7-4666-a62f-8aa0ab3c6c0e" />




# Mērijumu apraksts
Mērījums tika veikts sensoriem esot gaisā un ūdenī. Ieejas spriegums no 4.2V līdz 2.7V, lai simulētu baterijas izlādi no pilnas. Abu sensoru izvades bija pieslēgti pie Arduino nano mikrokontrolera, ar referenci uz 5V.

Novērojumi: Izejas spriegums ir lineāri atkarīgs no ieejas sprieguma, kur 
sensors ar TL555 sauss: 0.9533*Vin-0.321




sensors ar TL555 mitrs: 0.568*Vin-0.407
maksimālais spriegums: 3.69V
Minimālais spriegums 1.26V

sensors ar NE555 sauss:   0.976*Vin-1.04
sensors ar NE555 mitrs 0.563*Vin – 0.99
Maksimālais spriegums: 3.04V
Minimālais spriegums: 0.63V

Tāpat salīdzinot ar sensora ieejas spriegumu  vērtības nobīdes ir minimālas. 3% uz voltu (31 ADC vērtības uz voltu). Tas nozīmē to ka, ja nav nepieciešams uzzināt zemes mitrumu tik precīzi ka gramus var aprēķināt, var pieņemt, ka, salīdzinot ar ieejas spriegumu, mitruma vērtības, kas ir starp 85% un 45~50% no Vin var tieši konvertēt uz 100% un 0% zemes mitrumu.

<img width="894" height="503" alt="image" src="https://github.com/user-attachments/assets/7293ad70-fc82-41bd-9627-3c63a3d1d6d0" />

Secinājumi: Lai pilnīgi izmērītu sensoru izejas spriegumu, ja mikrokontrolera ADC reference Vin (arduino tas ir DEFAULT), tad ir labāk izmantot TL555 aprīkoto sensoru. Tas sniedz plašāku diapozonu, jo tas sniedz (35% no ADC, kas sniedz rezolūciju 0.3% uz iedaļu.)
