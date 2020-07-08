# 클래식어시스트 매크로 명령어  
생성된 2020-07-08 오전 6:55:53  
버전: 0.3.5.0  
Translated by Mark Hunt & Andy H.  
  
## 별명  
### FindAlias  
  
메서드 시그니처:  
  
**Boolean FindAlias(System.String)**  
  
#### 파라미터  
* aliasname: 이름.  
  
설명:  
  
**Returns true if alias serial can be found on screen, false if not.**  
  
예시:  
  
```python  
if FindAlias("mount"):  
```  
  
### GetAlias  
  
메서드 시그니처:  
  
**Int32 GetAlias(System.String)**  
  
#### 파라미터  
* aliasname: 이름.  
  
설명:  
  
**Gets the value of the given alias name.**  
  
예시:  
  
```python  
GetAlias("mount")  
```  
  
### PromptAlias  
  
메서드 시그니처:  
  
**Int32 PromptAlias(System.String)**  
  
#### 파라미터  
* aliasname: 이름.  
  
설명:  
  
**Prompt with an in-game target cursor to supply value for given alias name.**  
  
예시:  
  
```python  
PromptAlias("mount")  
```  
  
### SetAlias  
  
메서드 시그니처:  
  
**Void SetAlias(System.String, System.Object)**  
  
#### 파라미터  
* aliasname: 이름.  
* obj: 정수 또는 16진수 형식의 실제 시리얼, 또는 "self"와 같은 이름 문자열.  
  
설명:  
  
**Sets the value of the given alias name.**  
  
예시:  
  
```python  
SetAlias("mount", 0x40000001)  
```  
  
### SetMacroAlias  
  
메서드 시그니처:  
  
**Void SetMacroAlias(System.String, System.Object)**  
  
#### 파라미터  
* aliasname: 이름.  
* obj: 정수 또는 16진수 형식의 실제 시리얼, 또는 "self"와 같은 이름 문자열.  
  
설명:  
  
**Sets the value of the given alias name, alias is valid only in the current macro.**  
  
예시:  
  
```python  
SetMacroAlias("mount", 0x40000001)  
```  
  
### UnsetAlias  
  
메서드 시그니처:  
  
**Void UnsetAlias(System.String)**  
  
#### 파라미터  
* aliasname: 이름.  
  
설명:  
  
**Removes the alias name given.**  
  
예시:  
  
```python  
UnsetAlias("mount")  
```  
  



