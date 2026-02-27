**IRIS-2 PROJEKTA APRAKSTS**

**Ievads:**

Automatizācija un mehanizācija ir būtiska ikvienas nozīmīgas nozares
progresa sastāvdaļa. Šajā projektā tiek izstrādāti automātiskās vadības
un monitoringa open-source tipa risinājumi uzdevumiem, kas pašlaik tiek
veikti manuāli, vai arī ar kompleksu industriālu sistēmu palīdzību, kas
vairumā ir ražotas un aprobētas citiem klimatiskajiem un ekonomiskajiem
apstākļiem. Darbaspēka trūkums un nepārtraukta izmaksu pieaugums
lauksaimniecības nozarē ir kļuvuši par izteiktiem izaicinājumiem, kurus
nevar ignorēt nākotnes attīstības un ilgtermiņa izdzīvošanas
perspektīvā, gan Latvijā, gan visā Eiropā. Šie divi faktori kopā veido
sarežģītu vidi, kurā lauksaimniecības uzņēmumiem ir jāizstrādā radošas
un efektīvas stratēģijas, lai pielāgotos mainīgajiem tirgus apstākļiem
un saglabātu konkurētspēju gan Latvijas, gan Eiropas mērogā.

**Projekta mērķis:**

Projekta mērķis ir izstrādāt jaunu decentralizētu automatizētās vadības
un IoT sensoru sistēmu *IRIS-2*, kura būtu neatkarīga no ārējiem vadības
un monitoringa pakalpojumu sniedzējiem, ar lauksmainiecības nozarē
inovatīvu brīvas pieejamības (*open-source*) un izdari-pats (*DIY -
Do-It-Yourself*) pieeju. Tai skaitā projekta ietvaros izstrādāts
datorredzes (CV - Computer Vision) sensora prototips un veikta tā
mašīnapmācība kukaiņu-kaitekļu atpazīšanai, kā arī jauns augsnes mitruma
sensors.

Jaunāko sasniegumu izmantošana gan siltumnīcu vadības un monitoringa
tehnoloģijās, gan skaitļošanas un datu apstrādes algoritmos, tai skaitā
mākslīgā intelekta un datorredzes tehnoloģijās, ļaus nodrošināt pirmām
kārtām Latvijas vietējiem ražotājiem konkurētspēju, videi draudzīgu un
efektīvāku saimniekošanu.

**IRIS-2 sistēmas uzbūve un funcijas:**

Izstrādājamā sistēma *IRIS-2* satur trīs pamatelementu veidus (att. 1.),
no kuriem:

-   pirmais ir pats centrālā iekārta (vadības bloks), kas tiek būvēta uz
    atvērta koda un brīvi pieejamo elektronisko komponenšu bāzes;

-   otrais ir energoneatkarīga un mobila (neskaitot *CV* sensoru) *IoT*
    sensoru monitoringa sistēma gaisa, laistīšanas šķīduma un augsnes
    parametru mērīšanai, kā arī dažādu kaitēkļu vai slimību klātbūtnes
    atpazīšanai un siltumnīcas mikroklimata un citu tehnisko un
    bioloģisko parametru mērīšanai.

-   trešais ir releju bloks, slodzes vadībai (sūkņi, ventilatori,
    sildītāji utml).

<img width="3100" height="550" src="https://github.com/user-attachments/assets/8015343a-c3e7-40e7-9f99-8d377f7e7ca9" />
**Att. 1. IRIS-2 funkcionālā blokshēma**


kur,

-   *CENTRĀLĀ IEKĀRTA* -- ir uz vienplates datora bāzēta shēma, kura
    satur papildus radiomoduļus bezvadu sakariem ar sensoriem

-   *SENSORI* -- bezvadu sakaru IoT sensoru sistēma, ieskaitot:
       * *CV* -- jauns datorredzes sensors, kaitniecisko kukaiņu atpazīšanai un uzskaitei;
       * *SH* -- augsnes mitruma sensors;
       * *TH* -- gaisa temperatūras un mitruma sensors;
       * *THCO2* -- gaisa temperatūras, mitruma un CO2 sensors;
       * *PH* -- laistīšanas šķīduma PH sensors;
       * *EC* -- laistīšanas šķīduma EC sensors.

-   *VADĪBA (RELEJU)* -- slodzes vadības releju shēma.

-   *VADĪBA DIGITĀLĀ* -- speciālās vadības un datu nolasīšanas shēmas,
    izmantojot opcionālu MK ar brīvi konfigurējamu programmnodrošinājumu
    ar jebkuru nepieciešamo interfeisu salāgosānu (*Dry Contact, Extra
    I/O, dažādi industriālo PLC interfeisi utt)*

-   *UI* -- opcionāls lokālais lietotāja interfeiss, kas ir piejams arī
    lietotājiem attālināti (ieskaitot lokāli uz jebkuriem datoriem,
    telefoniem utt.), pateicoties izmantotajam programmnodrošinājumam

Datu plūsmas organizācijai IRIS-2 sistēmā tiek izmantoti elementi un
programmnodrošinājums, kas redzami zemāk piedāvātajā datu plūsmas
diagrammā (att. 2.).

<img width="3100" height="460" alt="2" src="https://github.com/user-attachments/assets/654d13cf-c42f-44f7-9f22-87a40a87e3b9" />
**Att. 2. IRIS-2 datu plūsmas diagramma**


kur,

-   *VIENPLATES DATORA PROGRMMATŪRA* -- *RPi OS*, kas nodrošina visas
    pārējās programmatūras darbību, aks tiek izmantota vienplates
    datorā.

-   *NODE RED* -- atvērtā pirmkoda vizuālās programmēšanas rīks, ļauj
    lietotājiem izveidot straumes (*flows*) un savienot dažādus *IoT*
    sensorus, ierīces un servisus vienā sistēmā, izmantojot *Node.js*
    servera pusē, kā arī modernu tīmekļa pārlūka interfeisu.

-   *GRAFANA* -- atvērtā koda datu analīzes un vizualizācijas rīks, kas
    ļauj izveidot dinamiskus un interaktīvas paneļus, lai uzraudzītu
    sistēmu darbību, analizētu datus, identificētu tendences un veiktu
    prognozes.

-   *InfluxDB, SQlite, MySQL* - atvērtā koda laika sērijas datu bāzes
    sistēmas, kas ir izstrādāta, lai uzglabātu, apstrādātu un analizētu
    laika sērijas datus.

-   *SENSORI* -- bezvadu sakaru vadības mikrokontrolleru
    programnodrošinājums.

-   *VADĪBA* -- vadības shēmas moduļa mikrokotrollera
    programmnodrošinājums.

-   *DIGITĀLIE KONTAKTI* -- ārējo interfeisu iespējamais
    programndodrošinājums, vai datu protokoli.

-   Opcionālais *MK* - Opcionālā *MK* programmatūra.

*IoT* monitoringa sensori tiek veidoti uz vienas kopējās shēmas pamata,
mainot tikai sensoru elementus. Funkcionālā blokshēma attēlota zemāk
(att. 3.).

<img width="2148" height="360" alt="3" src="https://github.com/user-attachments/assets/5c1c628b-b249-41e9-945b-1e4ed46ee225" />
**Att. 3. IRIS-2 sistēmas *IoT* sensora funkcionālā blokshēma**


kur,

-   *MK* -- vadības mikrokontrolleris,

-   *Interfeiss* -- mikrokontrollera un sensora interfeisa mikroshēma
    (piemēram *ADC*), kas nepieciešama signāla salāgošanai,

-   *Sensors* -- sensors konkrētajā sensora modulī (gaisa TH, *THCO2*,
    PH, EC, augsnes mitruma SH utt.),

-   *Radiomodulis* -- radiomodulis datu pārsūtīšanai ar darba frekvenci 433MHz;

-   *Akumulatoru baterija* -- akumulatoru baterija sensoru moduļa
    energoneatkarīgai barošanai vismaz vienas sezonas garumā,

-   Baterijas uzlādes/aizsardzības modulis,

-   *Saules panelis* -- opcionāls saules paneļa elements ar atbilstošo
    kontroles shēmu akumulatoru baterijas uzlādei, nodrošinot ilgāku
    laika period starp akumulatoru bateriju nomaiņu vai uzlādi.


Slodzes vadībai attiecīgi tiek izmantots releju modulis, kas tiek
veidots pēc sekojošas funkcionālās blokshēmas (att. 4.).

<img width="2148" height="390" alt="4" src="https://github.com/user-attachments/assets/6d42b7f8-7a6e-4857-9fb8-d1435de2b851" />
**Att. 4. IRIS-2 sistēmas slodzes vadības releju moduļa funkcionālā
blokshēma**


kur,

-   *MK* -- vadības mikrokontrolleris,

-   *Barošanas bloks* -- mikrokontrollera un releju moduļa barošanas
    bloks no elektriskā tīkla sprieguma,

-   *Releju modulis* -- releju grupa slodzes vadībai ar *NO/NC*
    kontaktiem,

-   *Radiomodulis* – vadības signālu saņemšanai un nosūtīošanai uz vadības centru bezvadu sakaru kanālā.

IRIS-2 sistēma papildus tiek nodrošināta ar konfigurējamu intuitīvo
lietotāju saskarni, ar kuras palīdzību lokāli vai attālināti lietotajam
ir iespēja manuāli vadīt vai regulēt automātisko darba režīmu
parametrus, kā arī sekot līdzi un izgūt visus monitoringa datus, kuru
saglabāšana tiks veikta attiecīgajā datubāzē, ar iespēju ergonomiski
jebkurā laikā tos vizualizēt un analizēt sistēmas darba režīmu
pielāgošanai.

Papildus lietotāja saskarne nodrošina automātisko apziņošanu situācijās,
ja kādi no kritiskiem sistēmas parametriem pārsniedz savas uzdototās
robežvērtības, kādam energoneatkarīgam sensoram ir nepieciešama
akumulatoru baterijas uzlāde vai nomaiņa, vai arī no tā noteiktu laiku
nav saņemti jebkādi dati, kas ļauj operatīvi novērst visas iespējamās
kļūmes un nezaudēt svarīgos monitoringa datus.

Projekta ietvaros ir izveidota tehniskā dokumentācija, instrukcijas un
pāmācības, nodrošināti apmācību semināri, kas nodrošina nepieciešamo
publicitāti visiem interesentiem, rezultātā nodrošinot tiem iespēju
patstāvīgi no sagatavotām atvērtas pieejamības komponentēm izveidot un
ekspluatēt minēto sistēmu.

**Projekta ekonomiskās lietderības novērtējums:**

Šobrīd tirgū nav zināmi brīvas pieejamības un atvērta koda
decentralizētas IoT sensoru sistēmas lauksaimnieciskās darbības
vajadzībām. Analizējot tirgu pēc līdzīgiem risinājumiem, var atrast
dažādus piedāvājumu, bet tiem ir noteikti trūkumi, salīdzinot ar
izstrādājamo decentralizēto sistēmu.

Veiktā tirgū pieejamo risinājumu izpēte ļauj secināt, ka esošo
risinājumu ieviešana var būt problēmatiskā un neizdevīga īpaši mazo
siltumnīcu īpašniekiem.

Savukārt, šī projektā izstrādājamā open-source DIY sistēma piedāvā
ekonomiski lietdērīgu un ērtu risinājumu saimniekiem veidojot pašiem
savām vajadzībām piemēroto sistēmu ar atvērta koda komponentēm pēc
shēmām, instrukcijām un apmācības bez obligātām IT un programmēšanas
zināšanu prasībām. Papildus iespēja pašiem integrēt savā sistēmā
projektā izstrādāto jaunu datorredzes sensora moduli palielina
lietdērību.

Salīdzinājumam pievienotas arī dažādu sensoru izmaksu salīdzinājums.

Industriālo sensoru izmaksas:

-   PAR sensors - 1520 Eur

-   Kompleksais T+RH+CO2 sensoru bloks - 3000 Eur

-   T+RH bloks - 637 Eur

DIY projektā izmantojamo sensoru izmaksas:

-   NTC temperatūras sensors - 76 Eur

-   ePAR sensors - 400 Eur

-   Kompleksais T+RH+CO2 sensoru bloks - 85-100 Eur

-   T+RH bloks - 80 Eur

Izstrādājamā pieeja ir izmantojama gan lielu saimniecību, gan mazu
siltumnīcu saimniecību gadījumos, un nosedz visas nozares dalībnieku
vajadzības, un raksturojama ar lielu uzlabošanas potenciālu pateicoties
*open-source* un *DIY - Do-It-Yourself* pieejai.

