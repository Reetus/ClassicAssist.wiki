# 클래식어시스트 매크로 명령어  
생성된 2025-11-06 오전 1:30:34  
버전: 4.500.1+caef4152379b9d2d54089cfe4fb7fe02fa3f2184  
Translated by Mark Hunt & Andy H.  
  
## 저널  
### ClearJournal  
  
메서드 시그니처:  
  
**Void ClearJournal(System.String)**  
  
#### 파라미터  
* buffer: 문자열 값 - 사용 방법에 대한 설명을 보세요. (옵션)  
  
설명:  
  
**모든 저널 텍스트를 삭제합니다.**  
  
예시:  
  
```python  
ClearJournal()  
```  
  
### InJournal  
  
메서드 시그니처:  
  
**Boolean InJournal(System.String, System.String, Int32, Int32, System.String)**  
  
#### 파라미터  
* text: 문자열 값 - 사용 방법에 대한 설명을 보세요.  
* author: 문자열 값 - 사용 방법에 대한 설명을 보세요. (옵션)  
* hue: 아이탬 색조 또는 모든 값에 -1. (옵션)  
* timeout: milliseconds 지정된 시간초과됨. (옵션)  
* buffer: 문자열 값 - 사용 방법에 대한 설명을 보세요. (옵션)  
  
설명:  
  
**저널의 텍스트 (선택적 소스 이름)를 확인합니다.**  
  
예시:  
  
```python  
if InJournal("town guards", "system"):  
```  
  
### WaitForJournal  
  
메서드 시그니처:  
  
**System.ValueTuple`2[System.Nullable`1[System.Int32],System.String] WaitForJournal(System.Collections.Generic.IEnumerable`1[System.String], Int32, System.String)**  
  
#### 파라미터  
* entries: 매개변수_설명_문자열 배열.  
* timeout: milliseconds 지정된 시간초과됨.  
* author: 문자열 값 - 사용 방법에 대한 설명을 보세요. (옵션)  
  
설명:  
  
**Wait up the given timeout for one of any of provided array of string to appear in journal**  
  
예시:  
  
```python  
(idx, text) = WaitForJournal(['sex', 'drugs'], 5000)

if idx != None:
 print "Found text '{}' at index {}".format(text, idx)
else:
 print 'None of them were found :('  
```  
  
### WaitForJournal  
  
메서드 시그니처:  
  
**Boolean WaitForJournal(System.String, Int32, System.String, Int32)**  
  
#### 파라미터  
* text: 문자열 값 - 사용 방법에 대한 설명을 보세요.  
* timeout: milliseconds 지정된 시간초과됨.  
* author: 문자열 값 - 사용 방법에 대한 설명을 보세요. (옵션)  
* hue: 아이탬 색조 또는 모든 값에 -1. (옵션)  
  
설명:  
  
**저널 텍스트가 나타날 때까지 주어진 시간 종료를 기다리십시오.**  
  
예시:  
  
```python  
if WaitForJournal("town guards", 5000, "system"):  
```  
  



