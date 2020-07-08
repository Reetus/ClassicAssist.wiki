# 클래식어시스트 매크로 명령어  
생성된 2020-07-08 오전 6:55:53  
버전: 0.3.5.0  
Translated by Mark Hunt & Andy H.  
  
## 목록  
### ClearList  
  
메서드 시그니처:  
  
**Void ClearList(System.String)**  
  
#### 파라미터  
* listname: 리스트 이름.  
  
설명:  
  
**Clear a list by name.**  
  
예시:  
  
```python  
ClearList("list")  
```  
  
### CreateList  
  
메서드 시그니처:  
  
**Void CreateList(System.String)**  
  
#### 파라미터  
* listname: 리스트 이름.  
  
설명:  
  
**Create list with given name, if list already exists, it is overwritten.**  
  
예시:  
  
```python  
CreateList("list")  
```  
  
### GetList  
  
메서드 시그니처:  
  
**Int32[] GetList(System.String)**  
  
#### 파라미터  
* listname: 리스트 이름.  
  
설명:  
  
**Returns array of all entries in the list, for use with for loop etc.**  
  
예시:  
  
```python  
GetList("list")  
```  
  
### InList  
  
메서드 시그니처:  
  
**Boolean InList(System.String, Int32)**  
  
#### 파라미터  
* listname: 리스트 이름.  
* value: 정수 값 - 사용 방법에 대한 설명을 보세요.  
  
설명:  
  
**Checks whether a list contains a given element.**  
  
예시:  
  
```python  
if InList("shmoo", 1):  
```  
  
### List  
  
메서드 시그니처:  
  
**Int32 List(System.String)**  
  
#### 파라미터  
* listname: 리스트 이름.  
  
설명:  
  
**Returns the number of entries in the list.**  
  
예시:  
  
```python  
if List("list") < 5:  
```  
  
### ListExists  
  
메서드 시그니처:  
  
**Boolean ListExists(System.String)**  
  
#### 파라미터  
* listname: 리스트 이름.  
  
설명:  
  
**Returns true if list exist, or false if not.**  
  
예시:  
  
```python  
if ListExists("list"):  
```  
  
### PushList  
  
메서드 시그니처:  
  
**Void PushList(System.String, Int32)**  
  
#### 파라미터  
* listname: 리스트 이름.  
* value: 정수 값 - 사용 방법에 대한 설명을 보세요.  
  
설명:  
  
**Pushes a value to the end of the list, will create list if it doesn't exist.**  
  
예시:  
  
```python  
PushList("list", 1)  
```  
  
### RemoveList  
  
메서드 시그니처:  
  
**Void RemoveList(System.String)**  
  
#### 파라미터  
* listname: 리스트 이름.  
  
설명:  
  
**Removes the list with the given name.**  
  
예시:  
  
```python  
RemoveList("list")  
```  
  



