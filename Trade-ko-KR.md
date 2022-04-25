# 클래식어시스트 매크로 명령어  
생성된 2022-04-25 오전 2:25:45  
버전: 0.4.399  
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
  



