# 클래식어시스트 매크로 명령어  
생성된 2021-04-30 오후 12:55:16  
버전: 0.3.300.325  
Translated by Mark Hunt & Andy H.  
  
## 매크로  
### IsRunning  
  
메서드 시그니처:  
  
**Boolean IsRunning(System.String)**  
  
#### 파라미터  
* name: 매크로 이름.  
  
설명:  
  
**Returns True if the specified macro name is currently running**  
  
예시:  
  
```python  
if IsRunning('macro'):  
```  
  
### PlayMacro  
  
메서드 시그니처:  
  
**Void PlayMacro(System.String)**  
  
#### 파라미터  
* name: 매크로 이름.  
  
설명:  
  
**주어진 이름의 매크로를 재생합니다.**  
  
예시:  
  
```python  
PlayMacro("beep")  
```  
  
### Replay  
  
메서드 시그니처:  
  
**Void Replay()**  
  
설명:  
  
**현재 매크로 재생합니다.**  
  
예시:  
  
```python  
Replay()  
```  
  
### Stop  
  
메서드 시그니처:  
  
**Void Stop(System.String)**  
  
#### 파라미터  
* name: 매크로 이름. (옵션)  
  
설명:  
  
**현재 매크로를 중지합니다.**  
  
예시:  
  
```python  
# Stop the current macro
Stop()
# Stop a macro by name
Stop("Background Macro")  
```  
  
### StopAll  
  
메서드 시그니처:  
  
**Void StopAll()**  
  
설명:  
  
**실행중인 모든 매크로를 중지합니다.**  
  
예시:  
  
```python  
StopAll()  
```  
  



