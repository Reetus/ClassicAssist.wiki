# 클래식어시스트 매크로 명령어  
생성된 2024-08-15 오전 11:26:04  
버전: 4.425.17+32a55fcc3d9ea7808ec9821b23954c0668de07a6  
Translated by Mark Hunt & Andy H.  
  
## 무역  
### TradeAccept  
  
메서드 시그니처:  
  
**Void TradeAccept()**  
  
설명:  
  
**Accepts the current trade window**  
  
예시:  
  
```python  
TradeAccept()  
```  
  
### TradeClose  
  
메서드 시그니처:  
  
**Void TradeClose()**  
  
설명:  
  
**Closes the current trade window**  
  
예시:  
  
```python  
TradeClose()  
```  
  
### TradeCurrency  
  
메서드 시그니처:  
  
**Void TradeCurrency(Int32, Int32)**  
  
설명:  
  
**Sets the gold and platinum in the trade window (for shards that support it)**  
  
예시:  
  
```python  
TradeCurrency(60000, 1)  
```  
  
### TradeReject  
  
메서드 시그니처:  
  
**Void TradeReject()**  
  
설명:  
  
**Rejects (unticks) the current trade window**  
  
예시:  
  
```python  
TradeReject()  
```  
  
### WaitForTradeWindow  
  
메서드 시그니처:  
  
**Boolean WaitForTradeWindow(Int32)**  
  
#### 파라미터  
* timeout: milliseconds 지정된 시간초과됨. (옵션)  
  
설명:  
  
**Waits the specified number of milliseconds for trade window action, -1 for infinite**  
  
예시:  
  
```python  
WaitForTradeWindow(5000)  
```  
  



