# 클래식어시스트 매크로 명령어  
생성된 2020-07-08 오전 6:55:53  
버전: 0.3.5.0  
Translated by Mark Hunt & Andy H.  
  
## 타겟  
### CancelTarget  
  
메서드 시그니처:  
  
**Void CancelTarget()**  
  
설명:  
  
**Cancel an existing cursor/target.**  
  
예시:  
  
```python  
CancelTarget()  
```  
  
### ClearTargetQueue  
  
메서드 시그니처:  
  
**Void ClearTargetQueue()**  
  
설명:  
  
**Clears the target queue when queue last target/target self is enabled.**  
  
예시:  
  
```python  
ClearTargetQueue()  
```  
  
### GetEnemy  
  
메서드 시그니처:  
  
**Boolean GetEnemy(System.Collections.Generic.IEnumerable`1[System.String], System.String, System.String, System.String)**  
  
#### 파라미터  
* notorieties:  . 참조: [TargetNotoriety](#TargetNotoriety)  
* bodytype:  . (옵션) 참조: [TargetBodyType](#TargetBodyType)  
* distance:  . (옵션) 참조: [TargetDistance](#TargetDistance)  
* infliction:  . (옵션) 참조: [TargetInfliction](#TargetInfliction)  
  
설명:  
  
**Get mobile and set enemy alias.**  
  
예시:  
  
```python  
#get murderer
GetEnemy(['Murderer'])
#get closest murderer, any body type
GetEnemy(['Murderer'], 'Any', 'Closest')
#get next any notoriety, humanoid or transformation - unmounted
GetEnemy(['Any'], 'Both', 'Next', 'Unmounted')  
```  
  
### GetFriend  
  
메서드 시그니처:  
  
**Boolean GetFriend(System.Collections.Generic.IEnumerable`1[System.String], System.String, System.String, System.String)**  
  
#### 파라미터  
* notorieties:  . 참조: [TargetNotoriety](#TargetNotoriety)  
* bodytype:  . (옵션) 참조: [TargetBodyType](#TargetBodyType)  
* distance:  . (옵션) 참조: [TargetDistance](#TargetDistance)  
* infliction:  . (옵션) 참조: [TargetInfliction](#TargetInfliction)  
  
설명:  
  
**Get mobile and set friend alias.**  
  
예시:  
  
```python  
GetFriend(["Murderer"])  
```  
  
### GetFriendListOnly  
  
메서드 시그니처:  
  
**Boolean GetFriendListOnly(System.String, System.String, System.String)**  
  
#### 파라미터  
* distance:  . (옵션) 참조: [TargetDistance](#TargetDistance)  
* targetinfliction:  . (옵션) 참조: [TargetInfliction](#TargetInfliction)  
* bodytype:  . (옵션) 참조: [TargetBodyType](#TargetBodyType)  
  
설명:  
  
**Get friend that only exists in the friends list, parameter distance 'Closest'/'Nearest'/'Next'**  
  
예시:  
  
```python  
GetFriendListOnly("Closest")  
```  
  
### SetEnemy  
  
메서드 시그니처:  
  
**Void SetEnemy(System.Object)**  
  
#### 파라미터  
* obj: 정수 또는 16진수 형식의 실제 시리얼, 또는 "self"와 같은 이름 문자열.  
  
설명:  
  
**Sets the enemy to the given serial/alias.**  
  
예시:  
  
```python  
SetEnemy("mount")  
```  
  
### SetFriend  
  
메서드 시그니처:  
  
**Void SetFriend(System.Object)**  
  
#### 파라미터  
* obj: 정수 또는 16진수 형식의 실제 시리얼, 또는 "self"와 같은 이름 문자열.  
  
설명:  
  
**Sets the friend to the given serial/alias.**  
  
예시:  
  
```python  
SetFriend("mount")  
```  
  
### SetLastTarget  
  
메서드 시그니처:  
  
**Void SetLastTarget(System.Object)**  
  
#### 파라미터  
* obj: 정수 또는 16진수 형식의 실제 시리얼, 또는 "self"와 같은 이름 문자열.  
  
설명:  
  
**Sets the last target to the given serial/alias.**  
  
예시:  
  
```python  
SetLastTarget("mount")  
```  
  
### Target  
  
메서드 시그니처:  
  
**Void Target(System.Object, Boolean, Boolean)**  
  
#### 파라미터  
* obj: 정수 또는 16진수 형식의 실제 시리얼, 또는 "self"와 같은 이름 문자열.  
* checkrange: 지정되지 않음 - 사용 방법에 대한 설명을 보세요. (옵션)  
* usequeue: 지정되지 않음 - 사용 방법에 대한 설명을 보세요. (옵션)  
  
설명:  
  
**Targets the given object (parameter can be serial or alias).**  
  
예시:  
  
```python  
Target("self")  
```  
  
### TargetByResource  
  
메서드 시그니처:  
  
**Void TargetByResource(System.Object, System.String)**  
  
#### 파라미터  
* toolobj: 정수 또는 16진수 형식의 실제 시리얼, 또는 "self"와 같은 이름 문자열.  
* resourcetype: 문자열 값 - 사용 방법에 대한 설명을 보세요. 참조: [TargetResourceType](#TargetResourceType)  
  
설명:  
  
**Uses tool and targets specified resource type (Requires server support (OSI / ServUO))**  
  
예시:  
  
```python  
TargetByResource('pickaxe', 'Ore')  
```  
  
### TargetExists  
  
메서드 시그니처:  
  
**Boolean TargetExists(System.String)**  
  
#### 파라미터  
* targetexiststype: 대상 유형 - "harmful", "beneficial", "neutral". (옵션) 참조: [TargetExistsType](#TargetExistsType)  
  
설명:  
  
**Returns true if a target cursor is displayed and the notoriety matches the supplied value, defaults to 'Any', options are 'Any', 'Beneficial', 'Harmful' or 'Neutral'**  
  
예시:  
  
```python  
if TargetExists("Harmful"):  
```  
  
### TargetGround  
  
메서드 시그니처:  
  
**Void TargetGround(System.Object, Int32, Int32)**  
  
#### 파라미터  
* obj: 정수 또는 16진수 형식의 실제 시리얼, 또는 "self"와 같은 이름 문자열.  
* hue: 아이탬 색조 또는 모든 값에 -1. (옵션)  
* range: 거리 예시) 10. (옵션)  
  
설명:  
  
**Target the specified type on the ground, optional parameters for hue and distance.**  
  
예시:  
  
```python  
TargetGround(0x190, -1, 10)  
```  
  
### TargetTileOffset  
  
메서드 시그니처:  
  
**Void TargetTileOffset(Int32, Int32, Int32, Int32)**  
  
#### 파라미터  
* xoffset: X 좌표 변수.  
* yoffset: Y 좌표 변수.  
* zoffset: Y 좌표 변수.  
* itemid: 아이템ID/그래픽 예시) 0x3db . (옵션)  
  
설명:  
  
**Targets the tile at the given offsets relative to the player**  
  
예시:  
  
```python  
#Targets the tile at the current Y coordinate + 1
TargetTileOffset(0, 1, 0)  
```  
  
### TargetTileOffsetResource  
  
메서드 시그니처:  
  
**Void TargetTileOffsetResource(Int32, Int32, Int32, Int32)**  
  
#### 파라미터  
* xoffset: X 좌표 변수.  
* yoffset: Y 좌표 변수.  
* zoffset: Y 좌표 변수.  
* itemid: 아이템ID/그래픽 예시) 0x3db . (옵션)  
  
설명:  
  
**Targets the tile at the given offsets relative to the player (automatically targeting trees/cave tiles/water if present)**  
  
예시:  
  
```python  
TargetTileOffsetResource(0, -1, 0)  
```  
  
### TargetTileRelative  
  
메서드 시그니처:  
  
**Void TargetTileRelative(System.Object, Int32, Boolean, Int32)**  
  
#### 파라미터  
* obj: 정수 또는 16진수 형식의 실제 시리얼, 또는 "self"와 같은 이름 문자열.  
* distance: 정수 값 - 사용 방법에 대한 설명을 보세요.  
* reverse: Ture/False 값, 사용 방법에 대한 설명을 보세요. (옵션)  
* itemid: 아이템ID/그래픽 예시) 0x3db . (옵션)  
  
설명:  
  
**Target tile the given distance relative to the specified alias/serial, optional boolean for reverse mode.**  
  
예시:  
  
```python  
TargetTileRelative("self", 1, False)  
```  
  
### TargetType  
  
메서드 시그니처:  
  
**Void TargetType(System.Object, Int32, Int32)**  
  
#### 파라미터  
* obj: 정수 또는 16진수 형식의 실제 시리얼, 또는 "self"와 같은 이름 문자열.  
* hue: 아이탬 색조 또는 모든 값에 -1. (옵션)  
* range: 거리 예시) 10. (옵션)  
  
설명:  
  
**Target specified type in player backpack, optional parameters for hue and search level.**  
  
예시:  
  
```python  
TargetType(0xff, 0, 3)  
```  
  
### TargetXYZ  
  
메서드 시그니처:  
  
**Void TargetXYZ(Int32, Int32, Int32, Int32)**  
  
#### 파라미터  
* x: X 좌표.  
* y: Y 좌표.  
* z: Z 좌표.  
* itemid: 아이템ID/그래픽 예시) 0x3db . (옵션)  
  
설명:  
  
**Targets the ground at the given coordinates.**  
  
예시:  
  
```python  
TargetXYZ(1000, 1000, 0)  
```  
  
### WaitForTarget  
  
메서드 시그니처:  
  
**Boolean WaitForTarget(Int32)**  
  
#### 파라미터  
* timeout: milliseconds 지정된 시간초과됨. (옵션)  
  
설명:  
  
**Wait for target packet from server, optional timeout parameter (default 5000 milliseconds).**  
  
예시:  
  
```python  
WaitForTarget(5000)  
```  
  
### WaitForTargetOrFizzle  
  
메서드 시그니처:  
  
**Boolean WaitForTargetOrFizzle(Int32)**  
  
#### 파라미터  
* timeout: milliseconds 지정된 시간초과됨.  
  
설명:  
  
**Waits the specified timeout for target cursor whilst returning false if the spell is fizzled / uncastable beforehand.**  
  
예시:  
  
```python  
WaitForTargetOrFizzle(5000)  
```  
  
### WaitingForTarget  
  
메서드 시그니처:  
  
**Boolean WaitingForTarget()**  
  
설명:  
  
**Returns true whenever the core is internally waiting for a server target**  
  
예시:  
  
```python  
if WaitingForTarget():  
```  
  



## 타입  
### TargetBodyType  
* Any  
* Humanoid  
* Transformation  
* Both  
  
### TargetDistance  
* Next  
* Nearest  
* Closest  
* Previous  
  
### TargetExistsType  
* Any  
* Beneficial  
* Harmful  
* Neutral  
  
### TargetInfliction  
* Any  
* Lowest  
* Poisoned  
* Mortaled  
* Paralyzed  
* Dead  
* Unmounted  
  
### TargetNotoriety  
* None  
* Innocent  
* Criminal  
* Enemy  
* Murderer  
* Friend  
* Gray  
* Any  
  
### TargetResourceType  
* Ore  
* Sand  
* Wood  
* Graves  
* Red_Mushrooms  
  
