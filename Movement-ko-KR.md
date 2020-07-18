# 클래식어시스트 매크로 명령어  
생성된 2020-07-18 오전 9:03:24  
버전: 0.3.14.214  
Translated by Mark Hunt & Andy H.  
  
## 이동  
### Run  
  
메서드 시그니처:  
  
**Boolean Run(System.String)**  
  
#### 파라미터  
* direction: 방향 예시) "서쪽". 참조: [Direction](#Direction)  
  
설명:  
  
**동쪽 방향으로 달린다.**  
  
예시:  
  
```python  
Run("east")  
```  
  
### SetForceWalk  
  
메서드 시그니처:  
  
**Void SetForceWalk(Boolean)**  
  
설명:  
  
**포스 걷기 설정**  
  
예시:  
  
```python  
SetForceWalk(True)  
```  
  
### ToggleForceWalk  
  
메서드 시그니처:  
  
**Void ToggleForceWalk()**  
  
설명:  
  
**포스 걷기 토글**  
  
예시:  
  
```python  
ToggleForceWalk()  
```  
  
### Turn  
  
메서드 시그니처:  
  
**Void Turn(System.String)**  
  
#### 파라미터  
* direction: 방향 예시) "서쪽". 참조: [Direction](#Direction)  
  
설명:  
  
**동쪽 방향으로 돕니다.**  
  
예시:  
  
```python  
Turn("east")  
```  
  
### Walk  
  
메서드 시그니처:  
  
**Boolean Walk(System.String)**  
  
#### 파라미터  
* direction: 방향 예시) "서쪽".  
  
설명:  
  
**동쪽  방향으로 걷습니다.**  
  
예시:  
  
```python  
Walk("east")  
```  
  



## 타입  
### Direction  
* North  
* Northeast  
* East  
* Southeast  
* South  
* Southwest  
* West  
* Northwest  
* Invalid  
  
