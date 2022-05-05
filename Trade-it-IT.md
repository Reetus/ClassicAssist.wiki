# Lista Comandi per gli Script di ClassicAssist  
Generato il 05/05/2022 08:47:04  
Versione: 0.4.402  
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
  
### TradeCurrency  
  
Sintassi del comando:  
  
**Void TradeCurrency(Int32, Int32)**  
  
Descrizione:  
  
**Sets the gold and platinum in the trade window (for shards that support it)**  
  
Esempio:  
  
```python  
TradeCurrency(60000, 1)  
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
  



