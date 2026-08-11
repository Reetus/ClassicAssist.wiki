# Seznam příkazů ClassicAssist  
Generováno na 11.08.2026 19:11:01  
Verze: 5.0.4+ad524d3b372995f64349e2905a54266f96789c1f  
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
  



