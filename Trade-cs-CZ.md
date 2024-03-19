# Seznam příkazů ClassicAssist  
Generováno na 19.03.2024 8:32:04  
Verze: 4.425.12+e316b4a55f92be39a79e5d1c1b442db036c0f1bc  
PoodyCZ(Dorchaide)  
  
## Obchod  
### TradeAccept  
  
Podpis metody:  
  
**Void TradeAccept()**  
  
Popis:  
  
**Accepts the current trade window**  
  
Příklad:  
  
```python  
TradeAccept()  
```  
  
### TradeClose  
  
Podpis metody:  
  
**Void TradeClose()**  
  
Popis:  
  
**Closes the current trade window**  
  
Příklad:  
  
```python  
TradeClose()  
```  
  
### TradeCurrency  
  
Podpis metody:  
  
**Void TradeCurrency(Int32, Int32)**  
  
Popis:  
  
**Sets the gold and platinum in the trade window (for shards that support it)**  
  
Příklad:  
  
```python  
TradeCurrency(60000, 1)  
```  
  
### TradeReject  
  
Podpis metody:  
  
**Void TradeReject()**  
  
Popis:  
  
**Rejects (unticks) the current trade window**  
  
Příklad:  
  
```python  
TradeReject()  
```  
  
### WaitForTradeWindow  
  
Podpis metody:  
  
**Boolean WaitForTradeWindow(Int32)**  
  
#### Parametry  
* timeout: Časový limit v milisekundách. (Volitelný)  
  
Popis:  
  
**Waits the specified number of milliseconds for trade window action, -1 for infinite**  
  
Příklad:  
  
```python  
WaitForTradeWindow(5000)  
```  
  



