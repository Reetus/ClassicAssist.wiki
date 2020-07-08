# 클래식어시스트 매크로 명령어  
생성된 2020-07-08 오전 6:55:53  
버전: 0.3.5.0  
Translated by Mark Hunt & Andy H.  
  
## 저널  
### ClearJournal  
  
메서드 시그니처:  
  
**Void ClearJournal()**  
  
설명:  
  
**Clear all journal texts.**  
  
예시:  
  
```python  
ClearJournal()  
```  
  
### InJournal  
  
메서드 시그니처:  
  
**Boolean InJournal(System.String, System.String, Int32)**  
  
설명:  
  
**Check for a text in journal, optional source name.**  
  
예시:  
  
```python  
if InJournal("town guards", "system"):  
```  
  
### WaitForJournal  
  
메서드 시그니처:  
  
**Boolean WaitForJournal(System.String, Int32, System.String)**  
  
설명:  
  
**Wait the given timeout for the journal text to appear.**  
  
예시:  
  
```python  
if WaitForJournal("town guards", 5000, "system"):  
```  
  



