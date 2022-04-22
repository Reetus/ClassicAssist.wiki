# Lista Comandi per gli Script di ClassicAssist  
Generato il 22/04/2022 03:09:33  
Versione: 0.4.398  
Tradotto da riin4  
  
## Trade  
### TradeAccept  
  
Sintassi del comando:  
  
**Void TradeAccept()**  
  
Descrizione:  
  
**Accepts the current trade window**  
  
Esempio:  
  
```python  
TradeAccept()  
```  
  
### TradeClose  
  
Sintassi del comando:  
  
**Void TradeClose()**  
  
Descrizione:  
  
**Closes the current trade window**  
  
Esempio:  
  
```python  
TradeClose()  
```  
  
### TradeReject  
  
Sintassi del comando:  
  
**Void TradeReject()**  
  
Descrizione:  
  
**Rejects (unticks) the current trade window**  
  
Esempio:  
  
```python  
TradeReject()  
```  
  
### WaitForTradeWindow  
  
Sintassi del comando:  
  
**Boolean WaitForTradeWindow(Int32)**  
  
#### Parametri  
* timeout: Timeout specificato in millisecondi. (Opzionale)  
  
Descrizione:  
  
**Waits the specified number of milliseconds for trade window action, -1 for infinite**  
  
Esempio:  
  
```python  
WaitForTradeWindow(5000)  
```  
  



