# Lista Comandi per gli Script di ClassicAssist  
Generato il 01/01/2024 09:15:54  
Versione: 0.4.425-prerelease+13.05d6669675767b51088de6f48576f41c52927487  
Tradotto da riin4  
  
## Principale  
### BringClientWindowToFront  
  
Sintassi del comando:  
  
**Void BringClientWindowToFront()**  
  
Descrizione:  
  
**Bring client window to front**  
  
Esempio:  
  
```python  
BringClientWindowToFront()  
```  
  
### DisplayQuestPointer  
  
Sintassi del comando:  
  
**Void DisplayQuestPointer(Int32, Int32, Boolean)**  
  
#### Parametri  
* x: X Coordinate.  
* y: Y Coordinate.  
* enabled: Valore True/False, vedere la descrizione per l'uso. (Opzionale)  
  
Descrizione:  
  
**Mostra il puntatore a freccia (quest) alle coordinate specificate**  
  
Esempio:  
  
```python  
# add pointer
DisplayQuestPointer(1000, 1000, True)
Pause(2000)
# remove pointer
DisplayQuestPointer(1000, 1000, False)  
```  
  
### HideEntity  
  
Sintassi del comando:  
  
**Void HideEntity(System.Object)**  
  
#### Parametri  
* obj: Un'entità seriale in formato intero o esadecimale o una stringa alias come "self".  
  
Descrizione:  
  
**Rimuove un Oggetto/Mobile dallo schermo**  
  
Esempio:  
  
```python  
ClearIgnoreList()
# Hide all corpses on screen
while FindType(0x2006):
 HideEntity('found')
 IgnoreObject('found')  
```  
  
### Hotkeys  
  
Sintassi del comando:  
  
**Void Hotkeys(System.String)**  
  
#### Parametri  
* onoff: "on" oppure "off". (Opzionale)  
  
Descrizione:  
  
**Abilita/Disabilita i Tasti Rapidi**  
  
Esempio:  
  
```python  
Hotkeys()  
```  
  
### Info  
  
Sintassi del comando:  
  
**Void Info(System.Object)**  
  
#### Parametri  
* obj: Un'entità seriale in formato intero o esadecimale o una stringa alias come "self". (Opzionale)  
  
Descrizione:  
  
**Ispeziona Oggetto (seriale o alias. Altrimenti apre un Target)**  
  
Esempio:  
  
```python  
Info("self")  
```  
  
### InvokeVirtue  
  
Sintassi del comando:  
  
**Void InvokeVirtue(System.String)**  
  
#### Parametri  
* virtue: Valore stringa: vedere la descrizione per l'utilizzo. Guarda anche: [Virtues](#Virtues)  
  
Descrizione:  
  
**Utilizza una Virtù**  
  
Esempio:  
  
```python  
InvokeVirtue("Honor")  
```  
  
### Logout  
  
Sintassi del comando:  
  
**Void Logout()**  
  
Descrizione:  
  
**Sconnetti dal server e torna alla schermata di login**  
  
Esempio:  
  
```python  
Logout()  
```  
  
### MessageBox  
  
Sintassi del comando:  
  
**Void MessageBox(System.String, System.String)**  
  
#### Parametri  
* title: Valore stringa: vedere la descrizione per l'utilizzo.  
* body: Valore stringa: vedere la descrizione per l'utilizzo.  
  
Descrizione:  
  
**Fai apparire un Box di avviso con titolo, testo, e tasto ok**  
  
Esempio:  
  
```python  
MessageBox("title", "message")  
```  
  
### OpenECV  
  
Sintassi del comando:  
  
**Void OpenECV(System.Object)**  
  
#### Parametri  
* obj: Un'entità seriale in formato intero o esadecimale o una stringa alias come "self".  
  
Descrizione:  
  
**Apri il ECV (entity collection viewer) per uno specifico contenitore (seriale o Alias)**  
  
Esempio:  
  
```python  
OpenECV('backpack')  
```  
  
### Pause  
  
Sintassi del comando:  
  
**Void Pause(Int32)**  
  
#### Parametri  
* milliseconds: Timeout specificato in millisecondi.  
  
Descrizione:  
  
**Pausa. In millisecondi**  
  
Esempio:  
  
```python  
Pause(1000)  
```  
  
### Playing  
  
Sintassi del comando:  
  
**Boolean Playing(System.String)**  
  
#### Parametri  
* macroname: Nome Script.  
  
Descrizione:  
  
**Riporta se un altro Script è in svolgimento. Utile per non far sovrapporre Scripts negli script in background**  
  
Esempio:  
  
```python  
if Playing():  
```  
  
### Playing  
  
Sintassi del comando:  
  
**Boolean Playing()**  
  
Descrizione:  
  
**Riporta se un altro Script è in svolgimento. Utile per non far sovrapporre Scripts negli script in background**  
  
Esempio:  
  
```python  
if Playing():  
```  
  
### PlaySound  
  
Sintassi del comando:  
  
**Void PlaySound(System.Object, Boolean)**  
  
Descrizione:  
  
**Riproduci un suono. In base a ID o file .wav di sistema**  
  
Esempio:  
  
```python  
PlaySound("Bike Horn.wav")  
```  
  
### Quit  
  
Sintassi del comando:  
  
**Void Quit()**  
  
Descrizione:  
  
**Chiude il client**  
  
Esempio:  
  
```python  
Quit()  
```  
  
### Resync  
  
Sintassi del comando:  
  
**Void Resync()**  
  
Descrizione:  
  
**Risincronizza il client con il server**  
  
Esempio:  
  
```python  
Resync()  
```  
  
### SetAutologin  
  
Sintassi del comando:  
  
**Void SetAutologin(Boolean, System.String, Int32, Int32)**  
  
Descrizione:  
  
**Configura le impostazioni di autologin**  
  
Esempio:  
  
```python  
SetAutologin(False)  
```  
  
### SetQuietMode  
  
Sintassi del comando:  
  
**Void SetQuietMode(Boolean)**  
  
#### Parametri  
* onoff: "on" oppure "off".  
  
Descrizione:  
  
**Abilita/Disabilita la modalita Script Silenziosi (riduce la quantita di avvisi che gli script producono)**  
  
Esempio:  
  
```python  
SetQuietMode(True)  
```  
  
### Snapshot  
  
Sintassi del comando:  
  
**System.ValueTuple`2[System.Boolean,System.String] Snapshot(Int32, System.Nullable`1[System.Boolean], System.String)**  
  
#### Parametri  
* delay: Valore intero: vedere la descrizione per l'utilizzo. (Opzionale)  
* fullscreen: Valore True/False, vedere la descrizione per l'uso. (Opzionale)  
* filename: Valore stringa: vedere la descrizione per l'utilizzo. (Opzionale)  
  
Descrizione:  
  
**Fai uno screenshot allo schermo**  
  
Esempio:  
  
```python  
# Just the game client area, no delay, default filename
Snapshot()

# Fullscreen snapshot, 3 second delay, default filename
Snapshot(3000, True)

# Client area snapshot, no delay, custom filename
Snapshot(0, False, "screenshot.png")  
```  
  
### SysMessage  
  
Sintassi del comando:  
  
**Void SysMessage(System.String, Int32)**  
  
#### Parametri  
* text: Valore stringa: vedere la descrizione per l'utilizzo.  
* hue: ID colore oggetto o -1 per tutti. (Opzionale)  
  
Descrizione:  
  
**Invia un messaggio come fosse di sistema**  
  
Esempio:  
  
```python  
# default hue
SysMessage("Hello")
# specifying hue
SysMessage("Hello", 35)  
```  
  
### WarMode  
  
Sintassi del comando:  
  
**Void WarMode(System.String)**  
  
#### Parametri  
* onoff: "on" oppure "off". (Opzionale)  
  
Descrizione:  
  
**War ON/OFF. Attiva/Disattiva se nessun parametro è fornito**  
  
Esempio:  
  
```python  
WarMode("on")  
```  
  



## Tipi  
### Virtues  
* None  
* Honor  
* Sacrafice  
* Valor  
* Compassion  
* Honesty  
* Humility  
* Justice  
* Spirituality  
  
