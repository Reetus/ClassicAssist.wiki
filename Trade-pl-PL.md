# Lista komend makr  
Utworzono na 05.01.2025 06:50:16  
Wersja: 4.5.1+b51c2255947841746a3ef6c844a7f313392177c9  
Aru (ŁCh)  
  
## Handel  
### TradeAccept  
  
Sygnatura metody:  
  
**Void TradeAccept()**  
  
Opis:  
  
**Accepts the current trade window**  
  
Przykład:  
  
```python  
TradeAccept()  
```  
  
### TradeClose  
  
Sygnatura metody:  
  
**Void TradeClose()**  
  
Opis:  
  
**Closes the current trade window**  
  
Przykład:  
  
```python  
TradeClose()  
```  
  
### TradeCurrency  
  
Sygnatura metody:  
  
**Void TradeCurrency(Int32, Int32)**  
  
Opis:  
  
**Sets the gold and platinum in the trade window (for shards that support it)**  
  
Przykład:  
  
```python  
TradeCurrency(60000, 1)  
```  
  
### TradeReject  
  
Sygnatura metody:  
  
**Void TradeReject()**  
  
Opis:  
  
**Rejects (unticks) the current trade window**  
  
Przykład:  
  
```python  
TradeReject()  
```  
  
### WaitForTradeWindow  
  
Sygnatura metody:  
  
**Boolean WaitForTradeWindow(Int32)**  
  
#### Parametry  
* timeout: Timeout w milisekundach. (Opcjonalny)  
  
Opis:  
  
**Waits the specified number of milliseconds for trade window action, -1 for infinite**  
  
Przykład:  
  
```python  
WaitForTradeWindow(5000)  
```  
  



