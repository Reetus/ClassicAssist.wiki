# Lista Comandi per gli Script di ClassicAssist  
Generato il 09/06/2020 07:54:26  
Versione: 0.2.103.176  
Tradotto da riin4  
  
## Principale  
### Hotkeys  
  
Sintassi del comando:  
  
**Void Hotkeys()**  
  
Descrizione:  
  
**Abilita/Disabilita i Tasti Rapidi**  
  
Esempio:  
  
```python  
Hotkeys()  
```  
  
### Info  
  
Sintassi del comando:  
  
**Void Info(System.Object)**  
  
#### Parameters  
* obj: An entity serial in integer or hex format, or an alias string such as "self". (Optional)  
  
Descrizione:  
  
**Ispeziona Oggetto (seriale o alias. Altrimenti apre un Target)**  
  
Esempio:  
  
```python  
Info("self")  
```  
  
### InvokeVirtue  
  
Sintassi del comando:  
  
**Void InvokeVirtue(System.String)**  
  
#### Parameters  
* virtue: String value - See description for usage. See Also: [Virtues](#Virtues)  
  
Descrizione:  
  
**Utilizza una Virtù**  
  
Esempio:  
  
```python  
InvokeVirtue("Honor")  
```  
  
### MessageBox  
  
Sintassi del comando:  
  
**Void MessageBox(System.String, System.String)**  
  
#### Parameters  
* title: String value - See description for usage.  
* body: String value - See description for usage.  
  
Descrizione:  
  
**Fai apparire un Box di avviso con titolo, testo, e tasto ok**  
  
Esempio:  
  
```python  
MessageBox("title", "message")  
```  
  
### Pause  
  
Sintassi del comando:  
  
**Void Pause(Int32)**  
  
#### Parameters  
* milliseconds: Timeout specified in milliseconds.  
  
Descrizione:  
  
**Pausa. In millisecondi**  
  
Esempio:  
  
```python  
Pause(1000)  
```  
  
### Playing  
  
Sintassi del comando:  
  
**Boolean Playing()**  
  
Descrizione:  
  
**Risulta se un altro Script è in svolgimento. Utile per non far sovrapporre Scripts negli script in background**  
  
Esempio:  
  
```python  
if Playing():  
```  
  
### Playing  
  
Sintassi del comando:  
  
**Boolean Playing(System.String)**  
  
#### Parameters  
* macroname: Macro name.  
  
Descrizione:  
  
**Risulta se un altro Script è in svolgimento. Utile per non far sovrapporre Scripts negli script in background**  
  
Esempio:  
  
```python  
if Playing():  
```  
  
### PlaySound  
  
Sintassi del comando:  
  
**Void PlaySound(System.Object)**  
  
Descrizione:  
  
**Riproduci un suono. In base a ID o file .wav di sistema**  
  
Esempio:  
  
```python  
PlaySound("Bike Horn.wav")  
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
  
### SetQuietMode  
  
Sintassi del comando:  
  
**Void SetQuietMode(Boolean)**  
  
#### Parameters  
* onoff: "on" or "off".  
  
Descrizione:  
  
**Abilita/Disabilita la modalita Script Silenziosi (riduce la quantita di avvisi che gli script producono)**  
  
Esempio:  
  
```python  
SetQuietMode(True)  
```  
  
### SysMessage  
  
Sintassi del comando:  
  
**Void SysMessage(System.String, Int32)**  
  
#### Parameters  
* text: String value - See description for usage.  
* hue: Item Hue or -1 for any. (Optional)  
  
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
  
#### Parameters  
* onoff: "on" or "off". (Optional)  
  
Descrizione:  
  
**War ON/OFF. Attiva/Disattiva se nessun parametro è fornito**  
  
Esempio:  
  
```python  
WarMode("on")  
```  
  



## Types  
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
  
