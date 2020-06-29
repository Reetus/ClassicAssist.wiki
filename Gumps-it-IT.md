# Lista Comandi per gli Script di ClassicAssist  
Generato il 29/06/2020 19:26:51  
Versione: 0.2.123.194  
Tradotto da riin4  
  
## Gumps  
### CloseGump  
  
Sintassi del comando:  
  
**Void CloseGump(Int32)**  
  
#### Parametri  
* serial: Un Seriale, per esempio 0xgfoijhd.  
  
Descrizione:  
  
**Chiudi un gump (seriale)**  
  
Esempio:  
  
```python  
CloseGump(0x454ddef)  
```  
  
### ConfirmPrompt  
  
Sintassi del comando:  
  
**Boolean ConfirmPrompt(System.String, Boolean)**  
  
Descrizione:  
  
**Displays an ingame prompt with the specified message, returns True if Okay was pressed, False if not.**  
  
Esempio:  
  
```python  
res = ConfirmPrompt("Play macro?")

if res:
 PlayMacro("Macro")  
```  
  
### GumpExists  
  
Sintassi del comando:  
  
**Boolean GumpExists(UInt32)**  
  
Descrizione:  
  
**Controlla se un Gump esiste (seriale)**  
  
Esempio:  
  
```python  
if GumpExists(0xff):  
```  
  
### InGump  
  
Sintassi del comando:  
  
**Boolean InGump(UInt32, System.String)**  
  
#### Parametri  
* gumpid: Un'entità seriale in formato intero o esadecimale o una stringa alias come "self".  
* text: Valore stringa: vedere la descrizione per l'utilizzo.  
  
Descrizione:  
  
**Cerca un determinato testo in un Gump**  
  
Esempio:  
  
```python  
if InGump(0xf00f, "lethal darts"):  
```  
  
### OpenGuildGump  
  
Sintassi del comando:  
  
**Void OpenGuildGump()**  
  
Descrizione:  
  
**Opens the Guild gump**  
  
Esempio:  
  
```python  
OpenGuildGump()  
```  
  
### OpenQuestsGump  
  
Sintassi del comando:  
  
**Void OpenQuestsGump()**  
  
Descrizione:  
  
**Opens the Quests gump**  
  
Esempio:  
  
```python  
OpenQuestsGump()  
```  
  
### OpenVirtueGump  
  
Sintassi del comando:  
  
**Void OpenVirtueGump(System.Object)**  
  
#### Parametri  
* obj: Un'entità seriale in formato intero o esadecimale o una stringa alias come "self". (Opzionale)  
  
Descrizione:  
  
**Opens the Virtue gump of the given serial/alias (defaults to current player)**  
  
Esempio:  
  
```python  
OpenVirtueGump("enemy")  
```  
  
### ReplyGump  
  
Sintassi del comando:  
  
**Void ReplyGump(UInt32, Int32, Int32[])**  
  
#### Parametri  
* gumpid: ID oggetto o ID grafico tipo 0x3db.  
* buttonid: ID tasto Gump.  
* switches: Valore intero: vedere la descrizione per l'utilizzo. (Opzionale)  
  
Descrizione:  
  
**Seleziona un opzione nel Gump, i parametri sono gumpID e buttonID**  
  
Esempio:  
  
```python  
ReplyGump(0xff, 0)  
```  
  
### WaitForGump  
  
Sintassi del comando:  
  
**Boolean WaitForGump(UInt32, Int32)**  
  
#### Parametri  
* gumpid: ID oggetto o ID grafico tipo 0x3db. (Opzionale)  
* timeout: Timeout specificato in millisecondi. (Opzionale)  
  
Descrizione:  
  
**Attendi finche le propietà del Gump vengono caricate completamente**  
  
Esempio:  
  
```python  
WaitForGump(0xff, 5000)  
```  
  



