## Kā nomainīt kanālu iekš Nodered?

# 1. ieiet Nodered Vidē


# 2. atrast `SET-RADIO` plūsmu.

<img width="960" height="192" alt="image" src="https://github.com/user-attachments/assets/de85f38a-26ad-40a8-9840-7e476f379786" />

*attēls no nodered vides ar zīmi uz SET-RADIO plūsmu*

# 2,5. ja neredz `SET-RADIO`

ja atverot vidi neatrod plūsmu, var piespiest pogas kas navigē tālāk pa plūsmām, kas atrodas lapas augšpusē, labajā pusē.

<img width="234" height="146" alt="image" src="https://github.com/user-attachments/assets/29767341-cd33-4b82-9747-7244f49ada7a" />

*attēls būltiņa navigācijai*

# 3. atverot `SET-RADIO` plūsmu, ar kreiso peles taustiņu veikt dubūltklikšķi uz `kanāls` blociņu. tas atver rediģēšanas logu.

<img width="550" height="273" alt="image" src="https://github.com/user-attachments/assets/00968618-561a-41ff-9195-a02ede5c4ad0" />

*attēls no `SET-RADIO` plūsmas*

# 4. rediģet kanālu.

Komunikācija starp radio moduļa iestatijumiem ir nepieciešams nosūtit specialu ziņu, kas sākas ar `AT+` un beidzas ar dažādiem parametriem.
Priekš kanāla slēgšanas tas būs `AT+Cxxx` kur xxx ir kanāla numurs.

>[!NOTE]
> kanālu vajag norādīt ar visiem trim skaitļiem. Tas ir, ja vēlamies izvēlēties, piemēram, 30. kanālu, jāievada `AT+C030`.

# 5. iestatijumu saglabāšana

<img width="667" height="342" alt="image" src="https://github.com/user-attachments/assets/4cb9d6d2-346b-4ff8-b1be-6872b70d385d" />

*attēls ar `kanāla` saglabašanas poga.

jānospiež `done` lai lokālajā vidē saglabātu izmaiņas.

<img width="837" height="342" alt="image" src="https://github.com/user-attachments/assets/43c3bbe5-6784-483e-a5ca-19399e998f80" />

jānospiež `deploy` lai saglābātu izmaiņas uz Raspberry pi.

# 6. palaišana

<img width="786" height="517" alt="image" src="https://github.com/user-attachments/assets/9d85b585-b764-4b09-aeb3-b19fe3ef775d" />

*attēls no palaišanas pogas*

Lai veiktu izmaiņas, vajag palaist plūsmu. To var izdarīt caur nodered vidi piespiežot `0` bloka kreisajā pusē podziņu (kuru var redzēt attēlā)

Var arī to veikt pārrestartējot raspberry pi. 

# Kas paveikts?

ir nomainīts raspberry pi kontroles modulim kanāls.