# Apraksts

Zemes mitruma sensors, pašsaprotami, mēra zemes mitrumu. Tas ir analogs sensors, kurš mēra zemes kapacitāti. pagaidām tikai relatīvi no 0% līdz 100% (gaiss un ūdens). 


# Vadu izveide
1. Nogriezt 3 maza izmēra vadus 1 metra garumā, lai izmantotu sensora kabelim (ieteicams dzeltens/oranžs, melns, sarkans, lai sakristu ar sensora izejām).

<img width="464" height="347" alt="sensora vads" src= "https://github.com/user-attachments/assets/acf3056e-4cf5-4dce-9063-495cc94525fb" />

2. Pārgriezt sensoram esošo kabeli uz pusēm, notīrīt izolāciju no abiem vadiem un salodēt krāsu sakrītošos vadus.

<img width="347" height="464" alt="Analog sensor + MK" src="https://github.com/user-attachments/assets/4654354d-57e9-4023-a247-738a1ed01861"/>

#2. Ja vēlas sensoru atstāt bez modifikācijām (strādās līdz 3.3V), tad var turpināt uz programmas ielādi mikrokontrolerī, bet ja nepieciešams darbības spriegums līdz 3.0V tad būs nepieciešams modificēt sensoru, noņemot sprieguma regulatoru.
1. Noņemt sprieguma regulētāju – Var izmantot karsto gaisa staciju vai lodāmuru, precizitāte nav svarīga. 
#2. Salodēt “augšējo” un “labo” savienojumu. “kreiso” atstāt nemodificētu.
3. Pievienot sensoram kabeli un turpināt ielādēt programmatūru.
#3. Programmatūras ielāde izmantojot ArduinoIDE
1. savienot mikrokontroleri ar datoru, ar kuru veiksiet ielādi, un atvērt ArduinoIDE
2. izvēlēties “Arduino pro or pro mini” mikrokontrolera izvēlni
3. izvēlēties SensorID (40-49) un Sensor nosaukumu “asoilH” 
# Analogs SoilH izejas spriegums atkarība no ieejas sprieguma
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

# arduino koda fragments
	if (strcmp(groupID, "$aSH") == 0) {
	Serial.println("Start Communication with aSoilH");
	analogReference(EXTERNAL);
	wdt_enable(WDTO_8S);
	digitalWrite(sensorPowerPin, HIGH);
	delay(100);
	float moisture = 100-map(analogRead(analogSensorPin), 450, 850, 0, 100);
	Serial.println(moisture);
	delay(100);
	digitalWrite(sensorPowerPin, LOW);
	wdt_disable();
	
	strcat(sendData, groupID);
	strcat(sendData, "/");
	strcat(sendData, sensID);
	
	strcat(sendData, "/");
	itoa(int(1000-analogRead(analogSensorPin)), pData, DEC);
	strcat(sendData, pData);
	
	strcat(sendData, "/");	
	itoa(int(moisture), pData, DEC);
	strcat(sendData, pData);
	
	strcat(sendData, "/");
	itoa(int(voltage * 100), pData, DEC);
	strcat(sendData, pData);
	
	strcat(sendData, "/");
	itoa(strlen(sendData) + 2, pData, DEC); // CRC datu paketei
	strcat(sendData, pData);
	// Serial.println(strlen(sendData)); // CRC datu paketei ar pašu CRC
	strcat(sendData, ";");
	dataReady = true;

	} 

