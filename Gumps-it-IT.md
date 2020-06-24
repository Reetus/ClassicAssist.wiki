# Lista Comandi per gli Script di ClassicAssist  
Generato il 24/06/2020 10:25:36  
Versione: 0.2.118.188  
Tradotto da riin4  
  
## Gumps  
### CloseGump  
  
Sintassi del comando:  
  
**Void CloseGump(Int32)**  
  
#### Parameters  
* serial: An entity serial such as 0xf00ff00f.  
  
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
  
**Displays an ingame prompt with the specified message, returns True if Okay was press, False if not.**  
  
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
  
#### Parameters  
* gumpid: An entity serial in integer or hex format, or an alias string such as "self".  
* text: String value - See description for usage.  
  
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
  
#### Parameters  
* obj: An entity serial in integer or hex format, or an alias string such as "self". (Optional)  
  
Descrizione:  
  
**Opens the Virtue gump of the given serial/alias (defaults to current player)**  
  
Esempio:  
  
```python  
OpenVirtueGump("enemy")  
```  
  
### ReplyGump  
  
Sintassi del comando:  
  
**Void ReplyGump(UInt32, Int32, Int32[])**  
  
#### Parameters  
* gumpid: ItemID / Graphic such as  0x3db.  
* buttonid: Gump button ID.  
* switches: Integer value - See description for usage. (Optional)  
  
Descrizione:  
  
**Seleziona un opzione nel Gump, i parametri sono gumpID e buttonID**  
  
Esempio:  
  
```python  
ReplyGump(0xff, 0)  
```  
  
### WaitForGump  
  
Sintassi del comando:  
  
**Boolean WaitForGump(UInt32, Int32)**  
  
#### Parameters  
* gumpid: ItemID / Graphic such as  0x3db. (Optional)  
* timeout: Timeout specified in milliseconds. (Optional)  
  
Descrizione:  
  
**Attendi finche le propietà del Gump vengono caricate completamente**  
  
Esempio:  
  
```python  
WaitForGump(0xff, 5000)  
```  
  



