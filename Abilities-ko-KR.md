# 클래식어시스트 매크로 명령어  
생성된 2020-07-08 오전 6:55:53  
버전: 0.3.5.0  
Translated by Mark Hunt & Andy H.  
  
## 특수기  
### ClearAbility  
  
메서드 시그니처:  
  
**Void ClearAbility()**  
  
설명:  
  
**Clear weapon ability.**  
  
예시:  
  
```python  
ClearAbility()  
```  
  
### Fly  
  
메서드 시그니처:  
  
**Void Fly()**  
  
설명:  
  
**(Garoyle) Start flying if not already flying.**  
  
예시:  
  
```python  
Fly()  
```  
  
### Flying  
  
메서드 시그니처:  
  
**Boolean Flying(System.Object)**  
  
#### 파라미터  
* obj: 정수 또는 16진수 형식의 실제 시리얼, 또는 "self"와 같은 이름 문자열.  
  
설명:  
  
**Returns true if mobile is currently flying.**  
  
예시:  
  
```python  
if Flying("self"):  
```  
  
### Land  
  
메서드 시그니처:  
  
**Void Land()**  
  
설명:  
  
**(Garoyle) Stop flying if currently flying.**  
  
예시:  
  
```python  
Land()  
```  
  
### SetAbility  
  
메서드 시그니처:  
  
**Void SetAbility(System.String, System.String)**  
  
#### 파라미터  
* ability: 특수기 이름, "첫번째","두번째","마비" 또는 "무장해제".  
* onoff: "on" or "off". (옵션)  
  
설명:  
  
**Set weapon ability, parameter "primary" / "secondary".**  
  
예시:  
  
```python  
SetAbility("primary")  
```  
  



