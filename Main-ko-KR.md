# 클래식어시스트 매크로 명령어  
생성된 2020-07-08 오전 6:55:53  
버전: 0.3.5.0  
Translated by Mark Hunt & Andy H.  
  
## 메인  
### Hotkeys  
  
메서드 시그니처:  
  
**Void Hotkeys()**  
  
설명:  
  
**Enable and disable hotkeys.**  
  
예시:  
  
```python  
Hotkeys()  
```  
  
### Info  
  
메서드 시그니처:  
  
**Void Info(System.Object)**  
  
#### 파라미터  
* obj: 정수 또는 16진수 형식의 실제 시리얼, 또는 "self"와 같은 이름 문자열. (옵션)  
  
설명:  
  
**Show object inspector for supplied serial / alias, will prompt for target if no parameter given.**  
  
예시:  
  
```python  
Info("self")  
```  
  
### InvokeVirtue  
  
메서드 시그니처:  
  
**Void InvokeVirtue(System.String)**  
  
#### 파라미터  
* virtue: 문자열 값 - 사용 방법에 대한 설명을 보세요. 참조: [Virtues](#Virtues)  
  
설명:  
  
**Use a virtue by name.**  
  
예시:  
  
```python  
InvokeVirtue("Honor")  
```  
  
### MessageBox  
  
메서드 시그니처:  
  
**Void MessageBox(System.String, System.String)**  
  
#### 파라미터  
* title: 문자열 값 - 사용 방법에 대한 설명을 보세요.  
* body: 문자열 값 - 사용 방법에 대한 설명을 보세요.  
  
설명:  
  
**Show a simple message box with a custom title and body.**  
  
예시:  
  
```python  
MessageBox("title", "message")  
```  
  
### Pause  
  
메서드 시그니처:  
  
**Void Pause(Int32)**  
  
#### 파라미터  
* milliseconds: milliseconds 지정된 시간초과됨.  
  
설명:  
  
**Pauses execution for the given amount in milliseconds.**  
  
예시:  
  
```python  
Pause(1000)  
```  
  
### Playing  
  
메서드 시그니처:  
  
**Boolean Playing(System.String)**  
  
#### 파라미터  
* macroname: 매크로 이름.  
  
설명:  
  
**Returns true if there is a macro, use in background macros.**  
  
예시:  
  
```python  
if Playing():  
```  
  
### Playing  
  
메서드 시그니처:  
  
**Boolean Playing()**  
  
설명:  
  
**Returns true if there is a macro, use in background macros.**  
  
예시:  
  
```python  
if Playing():  
```  
  
### PlaySound  
  
메서드 시그니처:  
  
**Void PlaySound(System.Object)**  
  
설명:  
  
**Play sound by id or system .wav file.**  
  
예시:  
  
```python  
PlaySound("Bike Horn.wav")  
```  
  
### Resync  
  
메서드 시그니처:  
  
**Void Resync()**  
  
설명:  
  
**Sends Resync request to server.**  
  
예시:  
  
```python  
Resync()  
```  
  
### SetQuietMode  
  
메서드 시그니처:  
  
**Void SetQuietMode(Boolean)**  
  
#### 파라미터  
* onoff: "on" or "off".  
  
설명:  
  
**Set quiet mode True/False, True reduces the number of messages macro commands emit.**  
  
예시:  
  
```python  
SetQuietMode(True)  
```  
  
### SysMessage  
  
메서드 시그니처:  
  
**Void SysMessage(System.String, Int32)**  
  
#### 파라미터  
* text: 문자열 값 - 사용 방법에 대한 설명을 보세요.  
* hue: 아이탬 색조 또는 모든 값에 -1. (옵션)  
  
설명:  
  
**Send a text message.**  
  
예시:  
  
```python  
# default hue
SysMessage("Hello")
# specifying hue
SysMessage("Hello", 35)  
```  
  
### WarMode  
  
메서드 시그니처:  
  
**Void WarMode(System.String)**  
  
#### 파라미터  
* onoff: "on" or "off". (옵션)  
  
설명:  
  
**Sets war mode status, parameter on, off, or toggle, defaults to toggle if no parameter given.**  
  
예시:  
  
```python  
WarMode("on")  
```  
  



## 타입  
### Virtues  
* None  
* Honor  
* Sacrafice  
* Valor  
* Compassion  
* Honesty  
* Humility  
* Justice  
* Spirituality  
  
