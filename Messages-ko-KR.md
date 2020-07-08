# 클래식어시스트 매크로 명령어  
생성된 2020-07-08 오전 6:55:53  
버전: 0.3.5.0  
Translated by Mark Hunt & Andy H.  
  
## 메시지  
### AllyMsg  
  
메서드 시그니처:  
  
**Void AllyMsg(System.String)**  
  
#### 파라미터  
* message: 문자열 값 - 사용 방법에 대한 설명을 보세요.  
  
설명:  
  
**Sends given message to alliance chat.**  
  
예시:  
  
```python  
AllyMsg("alert")  
```  
  
### CancelPrompt  
  
메서드 시그니처:  
  
**Void CancelPrompt()**  
  
설명:  
  
**Cancels the current prompt.**  
  
예시:  
  
```python  
CancelPrompt()  
```  
  
### ChatMsg  
  
메서드 시그니처:  
  
**Void ChatMsg(System.String)**  
  
#### 파라미터  
* message: 문자열 값 - 사용 방법에 대한 설명을 보세요.  
  
설명:  
  
**Sends a chat message.**  
  
예시:  
  
```python  
ChatMsg("Mary had a little lamb")  
```  
  
### EmoteMsg  
  
메서드 시그니처:  
  
**Void EmoteMsg(System.String)**  
  
#### 파라미터  
* message: 문자열 값 - 사용 방법에 대한 설명을 보세요.  
  
설명:  
  
**Emotes the given message**  
  
예시:  
  
```python  
EmoteMsg("hi")  
```  
  
### GuildMsg  
  
메서드 시그니처:  
  
**Void GuildMsg(System.String)**  
  
#### 파라미터  
* message: 문자열 값 - 사용 방법에 대한 설명을 보세요.  
  
설명:  
  
**Sends given message to guild chat.**  
  
예시:  
  
```python  
GuildMsg("alert")  
```  
  
### HeadMsg  
  
메서드 시그니처:  
  
**Void HeadMsg(System.String, System.Object, Int32)**  
  
#### 파라미터  
* message: 문자열 값 - 사용 방법에 대한 설명을 보세요.  
* obj: 정수 또는 16진수 형식의 실제 시리얼, 또는 "self"와 같은 이름 문자열. (옵션)  
* hue: 아이탬 색조 또는 모든 값에 -1. (옵션)  
  
설명:  
  
**Displays overhead message above given mobile / item.**  
  
예시:  
  
```python  
HeadMsg("hi", "backpack")  
```  
  
### Msg  
  
메서드 시그니처:  
  
**Void Msg(System.String, Int32)**  
  
#### 파라미터  
* message: 문자열 값 - 사용 방법에 대한 설명을 보세요.  
* hue: 아이탬 색조 또는 모든 값에 -1. (옵션)  
  
설명:  
  
**Speaks the given message, Optional hue**  
  
예시:  
  
```python  
Msg("hi")  
```  
  
### PartyMsg  
  
메서드 시그니처:  
  
**Void PartyMsg(System.String)**  
  
#### 파라미터  
* message: 문자열 값 - 사용 방법에 대한 설명을 보세요.  
  
설명:  
  
**Sends given message to party chat.**  
  
예시:  
  
```python  
PartyMsg("alert")  
```  
  
### PromptMsg  
  
메서드 시그니처:  
  
**Void PromptMsg(System.String)**  
  
#### 파라미터  
* message: 문자열 값 - 사용 방법에 대한 설명을 보세요.  
  
설명:  
  
**Sends the specified message as a prompt response**  
  
예시:  
  
```python  
PromptMsg("hello")  
```  
  
### WaitForPrompt  
  
메서드 시그니처:  
  
**Boolean WaitForPrompt(Int32)**  
  
#### 파라미터  
* timeout: milliseconds 지정된 시간초과됨.  
  
설명:  
  
**Wait the specified timeout for a prompt packet to be received**  
  
예시:  
  
```python  
WaitForPrompt(5000)  
```  
  
### WhisperMsg  
  
메서드 시그니처:  
  
**Void WhisperMsg(System.String)**  
  
#### 파라미터  
* message: 문자열 값 - 사용 방법에 대한 설명을 보세요.  
  
설명:  
  
**Whispers the given message**  
  
예시:  
  
```python  
WhisperMsg("hi")  
```  
  
### YellMsg  
  
메서드 시그니처:  
  
**Void YellMsg(System.String)**  
  
#### 파라미터  
* message: 문자열 값 - 사용 방법에 대한 설명을 보세요.  
  
설명:  
  
**Yells the given message**  
  
예시:  
  
```python  
YellMsg("hi")  
```  
  



