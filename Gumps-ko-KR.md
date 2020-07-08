# 클래식어시스트 매크로 명령어  
생성된 2020-07-08 오전 6:55:53  
버전: 0.3.5.0  
Translated by Mark Hunt & Andy H.  
  
## 검프  
### CloseGump  
  
메서드 시그니처:  
  
**Void CloseGump(Int32)**  
  
#### 파라미터  
* serial: 시리얼 예시) 0xf00ff00f .  
  
설명:  
  
**Close a specified gump serial**  
  
예시:  
  
```python  
CloseGump(0x454ddef)  
```  
  
### ConfirmPrompt  
  
메서드 시그니처:  
  
**Boolean ConfirmPrompt(System.String, Boolean)**  
  
설명:  
  
**Displays an ingame prompt with the specified message, returns True if Okay was pressed, False if not.**  
  
예시:  
  
```python  
res = ConfirmPrompt("Play macro?")

if res:
 PlayMacro("Macro")  
```  
  
### GumpExists  
  
메서드 시그니처:  
  
**Boolean GumpExists(UInt32)**  
  
설명:  
  
**Checks if a gump id exists or not.**  
  
예시:  
  
```python  
if GumpExists(0xff):  
```  
  
### InGump  
  
메서드 시그니처:  
  
**Boolean InGump(UInt32, System.String)**  
  
#### 파라미터  
* gumpid: 정수 또는 16진수 형식의 실제 시리얼, 또는 "self"와 같은 이름 문자열.  
* text: 문자열 값 - 사용 방법에 대한 설명을 보세요.  
  
설명:  
  
**Check for a text in gump.**  
  
예시:  
  
```python  
if InGump(0xf00f, "lethal darts"):  
```  
  
### OpenGuildGump  
  
메서드 시그니처:  
  
**Void OpenGuildGump()**  
  
설명:  
  
**Opens the Guild gump**  
  
예시:  
  
```python  
OpenGuildGump()  
```  
  
### OpenQuestsGump  
  
메서드 시그니처:  
  
**Void OpenQuestsGump()**  
  
설명:  
  
**Opens the Quests gump**  
  
예시:  
  
```python  
OpenQuestsGump()  
```  
  
### OpenVirtueGump  
  
메서드 시그니처:  
  
**Void OpenVirtueGump(System.Object)**  
  
#### 파라미터  
* obj: 정수 또는 16진수 형식의 실제 시리얼, 또는 "self"와 같은 이름 문자열. (옵션)  
  
설명:  
  
**Opens the Virtue gump of the given serial/alias (defaults to current player)**  
  
예시:  
  
```python  
OpenVirtueGump("enemy")  
```  
  
### ReplyGump  
  
메서드 시그니처:  
  
**Void ReplyGump(UInt32, Int32, Int32[])**  
  
#### 파라미터  
* gumpid: 아이템ID/그래픽 예시) 0x3db .  
* buttonid: 검프버튼 ID.  
* switches: 정수 값 - 사용 방법에 대한 설명을 보세요. (옵션)  
  
설명:  
  
**Sends a button reply to server gump, parameters are gumpID and buttonID.**  
  
예시:  
  
```python  
ReplyGump(0xff, 0)  
```  
  
### WaitForGump  
  
메서드 시그니처:  
  
**Boolean WaitForGump(UInt32, Int32)**  
  
#### 파라미터  
* gumpid: 아이템ID/그래픽 예시) 0x3db . (옵션)  
* timeout: milliseconds 지정된 시간초과됨. (옵션)  
  
설명:  
  
**Pauses until incoming gump packet is received, optional paramters of gump ID and timeout**  
  
예시:  
  
```python  
WaitForGump(0xff, 5000)  
```  
  



