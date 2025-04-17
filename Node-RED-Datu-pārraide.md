## Datu savākšana un apstrāde

![image](https://github.com/user-attachments/assets/ce3ae413-4690-46b1-8df6-7a0594f72d62)

### Datu ievākšana 

Dati tiek ievākti izmantojot `serial in node` (šajā gadījumā `rxtx`)

![image](https://github.com/user-attachments/assets/65847532-e2f8-4a5e-86d8-4bfffe6e7fd2)

konfigurācija šim node redzama zemāk

![image](https://github.com/user-attachments/assets/8abd1445-baa9-4c8c-aa03-c8a386d3026d)

### Datu apstrāde

Tālāk dati tiek apstrādāti izmantojot `function node` (šajā gadījumā `ARDUINO to RPi`) ar sekojošo javascript kodu

```js
var now = new Date();
var serverTime = now.getTime();

var msg1 = {};
var msg2 = {};
var value;

//var size1 = msg.payload.length;                   // pilnais RAW ziņojuma garums
var output1 = msg.payload.split(";");               // atmetam terminatoru -> ";"

var fullMessage = output1[0];                       // lietderīgais ziņojums ar ziņojuma izmēra vērtību 

var receivedMsgSize = fullMessage.length;           //  saņemtā lietderīgā ziņojuma izmērs
msg.payload = receivedMsgSize;   // 22
//node.send(msg);

var messageParts = fullMessage.split("/");          // lietderīgā ziņojuma masīva sadalīšana pa elementiem       

var receivedMsgDataCount = messageParts.length;     // nosakām lietderīgā ziņojuma elementu skaitu (lai atrastu pēdējo kas glabā sevī ziņojuma izmēru)
msg.payload = receivedMsgDataCount;   // 6
//node.send(msg);

var sendedMsgSize = parseInt(messageParts[receivedMsgDataCount - 1]);       // nosūtītais ziņojuma izmērs, ko noteicis pats sūtītājs (jāsakrīt ar receivedMsgSize)
msg.payload = sendedMsgSize;     // 22
//node.send(msg);

if (receivedMsgSize == sendedMsgSize) {                                   // ja ziņojums saņemts pilnā apmērā, veidojam json prieks InfluxDB

var groupID = messageParts[0];                                            // nosakām sensoru grupu no kuras atnācis ziņojums


    switch (groupID) {
        case "$TH":
            msg1.measurement = "TH";
            msg.payload = "TH";
            //node.send(msg);
            // Izveidojam datu struktūru priekš InfluxDB
            msg1.payload = [
            {
                "time": Date.now(),
                "sensorID": messageParts[1],
                "temperature": parseFloat(messageParts[2]) / 100,
                "humidity": parseFloat(messageParts[3]) / 100,
                "voltage": parseFloat(messageParts[4]) / 100,
            }
            ];
            if (messageParts[2]/100 > 10) global.set("Temp1", messageParts[2]/100);
            if (messageParts[3] / 100 > 10) global.set("Hum1", messageParts[3]/100);
            break;

        case "$THCO2":
            msg1.measurement = "THCO2";
            msg.payload = "THCO2";     // 22
            // Izveidojam datu struktūru priekš InfluxDB
            msg1.payload = [
                {
                    "time": Date.now(),
                    "sensorID": messageParts[1],
                    "temperature": parseFloat(messageParts[2]) / 100,
                    "humidity": parseFloat(messageParts[3]) / 100,
                    "co2": parseFloat(messageParts[4]),
                    "voltage": parseFloat(messageParts[5]) / 100,
                }
                 ];
            if (messageParts[2] / 100 > 10) global.set("Temp2", messageParts[2]/100);
            if (messageParts[3] / 100 > 10) global.set("Hum2", messageParts[3]/100);
            if (messageParts[4] > 410) global.set("Co22", messageParts[4]);
            break; 

        case "$EC":
            msg1.measurement = "EC";
            msg.payload = "EC";     // 22
            // Izveidojam datu struktūru priekš InfluxDB
            msg1.payload = [
                {
                    "time": Date.now(),
                    "sensorID": messageParts[1],
                    "EC": parseFloat(messageParts[2]) / 10,
                    "voltage": parseFloat(messageParts[3]) / 100,
                }
            ];
            global.set("EC3", messageParts[2] / 10);
            break;

        case "$PH":
            msg1.measurement = "PH";
            msg.payload = "PH";     // 22
            // Izveidojam datu struktūru priekš InfluxDB
            msg1.payload = [
                {
                    "time": Date.now(),
                    "sensorID": messageParts[1],
                    "PH": parseFloat(messageParts[2]) / 100,
                    "voltage": parseFloat(messageParts[3]) / 100,
                }
            ];
            if (messageParts[2] / 100 > 3)  global.set("PH4", messageParts[2] / 100);
            break;
    }
    let noww = new Date();
    let seconds = noww.getSeconds();    // Tekošās sekundes
    let milliseconds = noww.getMilliseconds(); // Tekošās milisekundes
    msg2.payload = `${messageParts[1]},${seconds},${milliseconds}`; // Formatē kā 'sekundes,milisekundes'
    return [msg1, msg2];
}
else {
    msg.payload = "The message size is incorrect";     
    node.send(msg);
}
```

### Datu sūtīšana

Pirms datu sūtīšanas tiek nosūtīta atbilde caur radio moduli atpakaļ izmantojot `serial out node` (šajā gadījumā `rxtx`) ar iepriekš izveidoto serial konfigurāciju.

![image](https://github.com/user-attachments/assets/3262d2d8-f175-4364-b02e-8b294a7e9531)


Tālāk pārstrādātā informācija tiek nosūtīta uz InfluxDB izmantojot `influxdb out node` (šajā gadījumā `output to influxdb`).

![image](https://github.com/user-attachments/assets/433ccde6-e304-4634-b688-0d58777f177f)

> [!NOTE]
> Vispirms jāsakonfigurē InfluxDB attiecīgajai versijai un datubāzei

![image](https://github.com/user-attachments/assets/3326c443-49e7-45d1-970f-4518bd694f0f)
