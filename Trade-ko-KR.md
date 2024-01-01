# 클래식어시스트 매크로 명령어  
생성된 2024-01-01 오전 7:23:54  
버전: 0.5.0-develop+1277.a6aa7dba182b9a0fe7f90e4c1c97bb8f4ae88aa0  
Translated by Mark Hunt & Andy H.  
  
## Trade  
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
  



