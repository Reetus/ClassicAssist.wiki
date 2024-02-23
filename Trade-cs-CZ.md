# Seznam příkazů ClassicAssist  
Generováno na 23.02.2024 5:26:45  
Verze: 4.425.11+afa34d892cf6743fed29db4f5b9471b29a5d4b45  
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
  



