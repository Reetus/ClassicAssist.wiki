# 클래식어시스트 매크로 명령어  
생성된 2020-07-08 오전 6:55:53  
버전: 0.3.5.0  
Translated by Mark Hunt & Andy H.  
  
## 에이전트  
### Counter  
  
메서드 시그니처:  
  
**Int32 Counter(System.String)**  
  
#### 파라미터  
* name: 에이전트 항목 이름.  
  
설명:  
  
**Returns the count of the given counter agent.**  
  
예시:  
  
```python  
Counter("bm")  
```  
  
### Dress  
  
메서드 시그니처:  
  
**Void Dress(System.String)**  
  
#### 파라미터  
* name: 에이전트 항목 이름. (옵션)  
  
설명:  
  
**Dress all items in the specified dress agent.**  
  
예시:  
  
```python  
Dress("Dress-1")  
```  
  
### DressConfig  
  
메서드 시그니처:  
  
**Void DressConfig()**  
  
설명:  
  
**Adds all equipped items to a temporary list that isn't persisted on client close.**  
  
예시:  
  
```python  
DressConfig()  
```  
  
### Dressing  
  
메서드 시그니처:  
  
**Boolean Dressing()**  
  
설명:  
  
**Returns true if the Dress agent is currently dressing or undressing.**  
  
예시:  
  
```python  
if Dressing():  
```  
  
### Organizer  
  
메서드 시그니처:  
  
**Void Organizer(System.String, System.Object, System.Object)**  
  
#### 파라미터  
* name: 에이전트 항목 이름.  
* sourcecontainer: 정수 또는 16진수 형식의 실제 시리얼, 또는 "self"와 같은 이름 문자열. (옵션)  
* destinationcontainer: 정수 또는 16진수 형식의 실제 시리얼, 또는 "self"와 같은 이름 문자열. (옵션)  
  
설명:  
  
**Executes the named Organizer agent.**  
  
예시:  
  
```python  
Organize("Organizer-1")  
```  
  
### Organizing  
  
메서드 시그니처:  
  
**Boolean Organizing()**  
  
설명:  
  
**Returns true if currently running an organizer agent, or false if not.**  
  
예시:  
  
```python  
if Organizing():  
```  
  
### SetAutolootContainer  
  
메서드 시그니처:  
  
**Void SetAutolootContainer(System.Object)**  
  
#### 파라미터  
* obj: 정수 또는 16진수 형식의 실제 시리얼, 또는 "self"와 같은 이름 문자열.  
  
설명:  
  
**Sets the container for the Autoloot agent to put items into...**  
  
예시:  
  
```python  
SetAutolootContainer("backpack")  
```  
  
### Undress  
  
메서드 시그니처:  
  
**Void Undress(System.String)**  
  
#### 파라미터  
* name: 에이전트 항목 이름.  
  
설명:  
  
**Undress all items in the specified dress agent.**  
  
예시:  
  
```python  
Undress("Dress-1")  
```  
  



