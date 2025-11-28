**13.solis** - iespraužam programmatoru datora USB portā


**14.solis** - ar Arduino datorprogrammu iekopēt kodu jaunā logā no apakša esoša loga iekš programmatūrā, pārrakstot jaunā logā esošo _void setup_ un _void loop_ funkcijas



```

//This code was written to be easy to understand.
//Modify this code as you see fit.
//This code will output data to the Arduino serial monitor.
//Type commands into the Arduino serial monitor to control the EC circuit.
//This code was written in the Arduino 2.3.2 IDE
//This code was last tested 9/2024


#include <SoftwareSerial.h>                           //we have to include the SoftwareSerial library, or else we can't use it
#define rx 11                                          //define what pin rx is going to be
#define tx 10                                          //define what pin tx is going to be

const int sensorPowerPin = 8;

SoftwareSerial myserial(rx, tx);                      //define how the soft serial port is going to work


String inputstring = "";                              //a string to hold incoming data from the PC
String sensorstring = "";                             //a string to hold the data from the Atlas Scientific product
boolean sensor_string_complete = false;               //have we received all the data from the Atlas Scientific product

void setup() {                                        //set up the hardware
  pinMode(sensorPowerPin, OUTPUT);
  digitalWrite(sensorPowerPin, HIGH);
  Serial.begin(9600);                                 //set baud rate for the hardware serial port_0 to 9600
  myserial.begin(9600);                               //set baud rate for the software serial port to 9600
  inputstring.reserve(10);                            //set aside some bytes for receiving data from the PC
  sensorstring.reserve(30);                           //set aside some bytes for receiving data from Atlas Scientific product
}

void loop() {                                         //here we go...

  if (Serial.available()) {                //if a string from the PC has been received in its entirety
    inputstring = Serial.readStringUntil(13);           //read the string until we see a <CR>
    myserial.print(inputstring);                      //send that string to the Atlas Scientific product
    myserial.print('\r');                             //add a <CR> to the end of the string
    inputstring = "";                                 //clear the string
  }

  if (myserial.available() > 0) {                     //if we see that the Atlas Scientific product has sent a character
    char inchar = (char)myserial.read();              //get the char we just received
    sensorstring += inchar;                           //add the char to the var called sensorstring
    if (inchar == '\r') {                             //if the incoming character is a <CR>
      sensor_string_complete = true;                  //set the flag
    }
  }


  if (sensor_string_complete == true) {               //if a string from the Atlas Scientific product has been received in its entirety
    if (isdigit(sensorstring[0]) == false) {          //if the first character in the string is a digit
      Serial.println(sensorstring);                   //send that string to the PC's serial monitor
    }
    else                                              //if the first character in the string is NOT a digit
    {
      print_EC_data();                                //then call this function 
    }
    sensorstring = "";                                //clear the string
    sensor_string_complete = false;                   //reset the flag used to tell if we have received a completed string from the Atlas Scientific product
  }
}



void print_EC_data(void) {                            //this function will pars the string  

  char sensorstring_array[30];                        //we make a char array
  char *EC;                                           //char pointer used in string parsing
  char *TDS;                                          //char pointer used in string parsing
  char *SAL;                                          //char pointer used in string parsing
  char *GRAV;                                         //char pointer used in string parsing
  float f_ec;                                         //used to hold a floating point number that is the EC
  
  sensorstring.toCharArray(sensorstring_array, 30);   //convert the string to a char array 
  EC = strtok(sensorstring_array, ",");               //let's pars the array at each comma
  TDS = strtok(NULL, ",");                            //let's pars the array at each comma
  SAL = strtok(NULL, ",");                            //let's pars the array at each comma
  GRAV = strtok(NULL, ",");                           //let's pars the array at each comma

  Serial.print("EC:");                                //we now print each value we parsed separately
  Serial.println(EC);                                 //this is the EC value

  Serial.print("TDS:");                               //we now print each value we parsed separately
  Serial.println(TDS);                                //this is the TDS value

  Serial.print("SAL:");                               //we now print each value we parsed separately
  Serial.println(SAL);                                //this is the salinity value

  Serial.print("GRAV:");                              //we now print each value we parsed separately
  Serial.println(GRAV);                               //this is the specific gravity
  Serial.println();                                   //this just makes the output easier to read
  
//f_ec= atof(EC);                                     //uncomment this line to convert the char to a float
}
```
parametri arduino MK

<img src="https://github.com/user-attachments/assets/5e5a966c-acb8-4b6d-b500-f0b9a77bc230" />

*1.20.att. Arduino datorprogrammas iestatījumi*

**15.solis** - Arduino datorprogrammā pie "rīkiem", jeb angliski "tools" veicam sekojošus iestatījumus (1.20.att.)

<img src="https://github.com/user-attachments/assets/0c5cc540-81ec-474e-b360-399d5d2a7737" />

*1.21.att. Ielādēt kodu mikrokontrollerī*

**16.solis** - Arduino datorprogrammā spiežam ielādēt kodu - kreisajā augšējā stūrī (1.21.att.) un turam pogu uz Arduino MK (1.11.att.), kolīdz Arduino datorprogrammā apakšējā labajā stūrī koda ielādes process sasniegs aptuveni 90% (1.22.att. 1.punkts) - atlaižam Arduino MK pogu

<img src="https://github.com/user-attachments/assets/18c56cc4-7c5d-40cd-b240-3b5c072d532d" />

*1.22.att. Seriālā monitora atvēršana*

**17.solis** - Arduino datorprogrammā spiežam atvērt seriālo monitoru (1.22.att. 2.punkts)

<img src="https://github.com/user-attachments/assets/98b9f745-7f2a-4d7e-9fb1-f7cab13b5194" />

*1.23.att. Seriālā monitora iestatījumi*

**18.solis** - Veicam seriālā monitora iestatījumus atbilstoši 1.23.att. 1.punktam

**19.solis** - Seriālā monitora augšā rakstam "C,0" un spiežam "Enter" 1.23.att. 2.punkts - tas apturēs sensora mērījumus

<img src="https://github.com/user-attachments/assets/af74f5cb-e2ce-4f08-9c43-bedb20d51346" />

*1.24.att. Sensora iestatījumi*

**20.solis** - Seriālā monitora augšā rakstam "K,0.1" un spiežam "Enter" 1.24.att. - tas iestatīs atbilstošo sensora probi

<img src="https://github.com/user-attachments/assets/20be3e69-d58c-483a-b0a7-438cb6ad0c06" />

*1.25.att. Sensora iestatījumi*

**21.solis** - Seriālā monitora augšā rakstam "O,TDS,0" un spiežam "Enter" 1.25.att. - tas apturēs vienu no liekajiem mērījumiem

<img src="https://github.com/user-attachments/assets/e89fd0ff-e80d-4427-9404-268f7b0f8a66" />

*1.26.att. Sensora iestatījumi*

**22.solis** - Seriālā monitora augšā rakstam "O,S,0" un spiežam "Enter" 1.26.att. - tas apturēs vienu no liekajiem mērījumiem

<img src="https://github.com/user-attachments/assets/927bf63d-eb36-4948-ab32-854ee1be550c" />

*1.27.att. Sensora iestatījumi*

**23.solis** - Seriālā monitora augšā rakstam "O,SG,0" un spiežam "Enter" 1.27.att. - tas apturēs vienu no liekajiem mērījumiem

<img src="https://github.com/user-attachments/assets/43f348ea-4772-4ac3-96cc-e38e274ccbac" />

*1.28.att. Sensora iestatījumi*

**24.solis** - Seriālā monitora augšā rakstam "C,1" un spiežam "Enter" 1.28.att. - tas atsāks sensora mērījumus ik pēc 1 sekundes

<img src="https://github.com/user-attachments/assets/8e814e20-30a0-45a6-9095-2ff2906c1c23" />

*1.29.att. Komplekta kalibrācijas šķīdumi*

**25.solis** - Sagatavojam kalibrācijas šķīdumus, kas ir nākuši komplektā ar sensoru

<img src="https://github.com/user-attachments/assets/6db63b7a-300b-4ba9-ae74-e58202f56916" />

*1.30.att. Sausa sensora probe*

<img src="https://github.com/user-attachments/assets/f1bb5081-712b-4bf5-a3c4-0b71d38233bd" />

*1.31.att. Sensora sausā kalibrēšana*

**26.solis** - Sensora probi pagaidām nekur nemērcam, bet atstājam uz galda (kā 1.30.att.), un seriālajā monitorā rakstam "Cal,dry" un spiežam "Enter" (1.31.att.)

<img src="https://github.com/user-attachments/assets/a6ad75db-5adf-4ddb-919f-7804df36fa07" />

*1.32.att. Sensora kalibrēšana pie 84 µS*

<img src="https://github.com/user-attachments/assets/4aba7079-6d7a-4d10-9a97-632594645eb6" />

*1.33.att. Sensora kalibrēšana*

**27.solis** - Kolīdz sensors ir nokalibrēts pie sausa režīma, iemērcam sensoru 84 µS šķīdumā (1.32.att.), uzgaidām kādas 20-30 sekundes līdz mērījumi nostabilizējas, un tad seriālajā monitorā rakstam "Cal,low,84" un spiežam "Enter" (1.33.att.)

<img src="https://github.com/user-attachments/assets/59dda6bd-0476-41ae-bf66-871bd04ea2aa" />

*1.34.att. Sensora kalibrēšana pie 1413 µS*

<img src="https://github.com/user-attachments/assets/40ddd517-511b-417f-84f0-98d42f8efe86" />

*1.35.att. Sensora kalibrēšana*

**28.solis** - Kolīdz sensors ir nokalibrēts pie 84 µS šķīduma, sensoru izņemam no šķīduma, noskalojam ar parastu ūdeni un noslaukam. Pēc tam iemērcam sensoru 1413 µS šķīdumā (1.34.att.), pagaidām 20-30 sekundes līdz mērījumi nostabilizējas, un tad seriālajā monitorā rakstam "Cal,high,1413" un spiežam "Enter" (1.35.att.)

<img src="https://github.com/user-attachments/assets/f5ea6d66-fb53-46c6-a913-dbf2d3b85982" />

*1.36.att. Sensora iestatījumi*

**29.solis** - Kolīdz sensors ir nokalibrēts pie 1413 µS šķīduma, sensoru izņemam no šķīduma, noskalojam ar parastu ūdeni un noslaukam. Pēc tam apturam sensora mērījumus - seriālajā monitorā rakstam "C,0" un spiežam "Enter" (1.36.att.)

<img src="https://github.com/user-attachments/assets/504b9758-6962-4f66-8a04-e535e7b66fca" />

*1.37.att. Sensora iestatījumi*

**30.solis** - Pēdējais sensora iestatījums - seriālajā monitorā rakstam "*OK,0" un spiežam "Enter" (1.37.att.), tas atspējos sensora atbildes ziņas

**30.5 solis** Ja ši ir atkārtota Sensora kalibrēšana, droši instalēt iepriekš uzstādīto kodu MK. Ja nē - tad sekot instrukcijai zemāk.

<img src="https://github.com/user-attachments/assets/b8838954-5fdc-4726-809c-3728d80d0117" />

*1.38.att. Universālā koda iestatījumi*


**31.solis** - Kolīdz sensors ir nokalibrēts un iestatījumi iestatīti, atveram universālo kodu un koda 22. un 23. rindiņās mainām tā, lai tās atbilstu 1.38.attēlam. "groupID[]" mainīgais uzdot sensora veidu, tāpēc aiz vienādības zīmes rakstām "$EC", bet "sensID[]" mainīgais uzdot sensora kārtas skaitli, tāpēc aiz vienādības zīmes rakstām "0", jo tas ir mūsu pirmais sensors. Ja Jūs siltumnīcā veidosiet vairākus šādus sensorus, tad katram "sensID[]" ir jāuzdod sava vērtība - savs kārtais skaitlis, lai tie savstarpēji nesakristu.

**32.solis OBLIGATI** - Veicam universālā koda ielādi tā pat, kā to darījām ar kalibrācijas kodu (15.-16. soļi).

**33.solis** - Kolīdz kods ir veiksmīgi ielādēts, atvienojam Arduino MK no programmatora





