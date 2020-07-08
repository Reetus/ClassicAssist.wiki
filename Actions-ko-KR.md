# 클래식어시스트 매크로 명령어  
생성된 2020-07-08 오전 6:55:53  
버전: 0.3.5.0  
Translated by Mark Hunt & Andy H.  
  
## 행동  
### Attack  
  
메서드 시그니처:  
  
**Void Attack(System.Object)**  
  
#### 파라미터  
* obj: 정수 또는 16진수 형식의 실제 시리얼, 또는 "self"와 같은 이름 문자열.  
  
설명:  
  
**Attack mobile (parameter can be serial or alias).**  
  
예시:  
  
```python  
Attack("last")  
```  
  
### BandageSelf  
  
메서드 시그니처:  
  
**Boolean BandageSelf()**  
  
설명:  
  
**Applies a bandage to the player.**  
  
예시:  
  
```python  
BandageSelf()  
```  
  
### ClearHands  
  
메서드 시그니처:  
  
**Void ClearHands(System.String)**  
  
#### 파라미터  
* hand: 손 - "왼쪽", "오른쪽", "양쪽". (옵션)  
  
설명:  
  
**Clear hands, "left", "right", or "both"**  
  
예시:  
  
```python  
ClearHands("both")  
```  
  
### ClearUseOnce  
  
메서드 시그니처:  
  
**Void ClearUseOnce()**  
  
설명:  
  
**Clear UseOnce list.**  
  
예시:  
  
```python  
ClearUseOnce()  
```  
  
### ClickObject  
  
메서드 시그니처:  
  
**Void ClickObject(System.Object)**  
  
#### 파라미터  
* obj: 정수 또는 16진수 형식의 실제 시리얼, 또는 "self"와 같은 이름 문자열.  
  
설명:  
  
**Single click object (parameter can be serial or alias).**  
  
예시:  
  
```python  
ClickObject("last")  
```  
  
### Contents  
  
메서드 시그니처:  
  
**Int32 Contents(System.Object)**  
  
#### 파라미터  
* obj: 정수 또는 16진수 형식의 실제 시리얼, 또는 "self"와 같은 이름 문자열.  
  
설명:  
  
**Returns the item count for given container.**  
  
예시:  
  
```python  
if Contents("backpack") > 120:  
```  
  
### ContextMenu  
  
메서드 시그니처:  
  
**Void ContextMenu(System.Object, Int32)**  
  
#### 파라미터  
* obj: 정수 또는 16진수 형식의 실제 시리얼, 또는 "self"와 같은 이름 문자열.  
* entry: 메뉴 화면 인덱스 숫자.  
  
설명:  
  
**Request a context menu option.**  
  
예시:  
  
```python  
ContextMenu(0x00aabbcc, 1)  
```  
  
### EquipItem  
  
메서드 시그니처:  
  
**Void EquipItem(System.Object, System.Object)**  
  
#### 파라미터  
* obj: 정수 또는 16진수 형식의 실제 시리얼, 또는 "self"와 같은 이름 문자열.  
* layer: "한손" 또는 "부적" 등과 같은 레이어를 나태니는 문자열. 참조: [Layer](#Layer)  
  
설명:  
  
**Equip a specific item into a given layer. Use object inspector to determine layer value.**  
  
예시:  
  
```python  
EquipItem("axe", "TwoHanded")  
```  
  
### EquipLastWeapon  
  
메서드 시그니처:  
  
**Void EquipLastWeapon()**  
  
설명:  
  
**Send quick switch weapon packet (probably not supported on pre-AoS servers.**  
  
예시:  
  
```python  
EquipLastWeapon()  
```  
  
### EquipType  
  
메서드 시그니처:  
  
**Void EquipType(Int32, System.Object)**  
  
#### 파라미터  
* id: 아이템ID/그래픽 예시) 0x3db .  
* layer: "한손" 또는 "부적" 등과 같은 레이어를 나태니는 문자열. 참조: [Layer](#Layer)  
  
설명:  
  
**Equip a specific type into a given layer. Use object inspector to determine layer value.**  
  
예시:  
  
```python  
EquipType(0xff, "TwoHanded")  
```  
  
### Feed  
  
메서드 시그니처:  
  
**Void Feed(System.Object, Int32, Int32, Int32)**  
  
#### 파라미터  
* obj: 정수 또는 16진수 형식의 실제 시리얼, 또는 "self"와 같은 이름 문자열.  
* graphic: 아이템ID/그래픽 예시) 0x3db .  
* amount: 수량을 나타내는 정수, 예) 10. (옵션)  
* hue: 아이탬 색조 또는 모든 값에 -1. (옵션)  
  
설명:  
  
**Feed a given alias or serial with graphic.**  
  
예시:  
  
```python  
Feed("mount", 0xff)  
```  
  
### FindLayer  
  
메서드 시그니처:  
  
**Boolean FindLayer(System.Object, System.Object)**  
  
#### 파라미터  
* layer: "한손" 또는 "부적" 등과 같은 레이어를 나태니는 문자열. 참조: [Layer](#Layer)  
* obj: 정수 또는 16진수 형식의 실제 시리얼, 또는 "self"와 같은 이름 문자열. (옵션)  
  
설명:  
  
**Returns true and updates found alias if an item exists in the specified layer, option serial/alias for mobile to check.**  
  
예시:  
  
```python  
if FindLayer("OneHanded"):  
```  
  
### InRegion  
  
메서드 시그니처:  
  
**Boolean InRegion(System.String, System.Object)**  
  
#### 파라미터  
* attribute: 문자열 값 - 사용 방법에 대한 설명을 보세요. 참조: [RegionAttributes](#RegionAttributes)  
* obj: 정수 또는 16진수 형식의 실제 시리얼, 또는 "self"와 같은 이름 문자열.  
  
설명:  
  
**Returns true if the region of the target has the specified attribute.**  
  
예시:  
  
```python  
if InRegion("Guarded", "self")  
```  
  
### Ping  
  
메서드 시그니처:  
  
**Int64 Ping()**  
  
설명:  
  
**Retrieve an approximated ping with server. -1 on failure.**  
  
예시:  
  
```python  
Ping()  
```  
  
### Rename  
  
메서드 시그니처:  
  
**Void Rename(System.Object, System.String)**  
  
#### 파라미터  
* obj: 정수 또는 16진수 형식의 실제 시리얼, 또는 "self"와 같은 이름 문자열.  
* name: 이름을 나타내는 문자열, 예시) "Snoopy".  
  
설명:  
  
**Sends rename request.**  
  
예시:  
  
```python  
Rename("mount", "Snoopy")  
```  
  
### ShowNames  
  
메서드 시그니처:  
  
**Void ShowNames(System.String)**  
  
#### 파라미터  
* showtype: 표시 유형 - "모빌" 또는 "시체". 참조: [ShowNamesType](#ShowNamesType)  
  
설명:  
  
**Display corpses and/or mobiles names (parameter "mobiles" or "corpses".**  
  
예시:  
  
```python  
ShowNames("corpses")  
```  
  
### ToggleMounted  
  
메서드 시그니처:  
  
**Void ToggleMounted()**  
  
설명:  
  
**Unmounts if mounted, or mounts if unmounted, will prompt for mount if no "mount" alias.**  
  
예시:  
  
```python  
ToggleMounted()  
```  
  
### UseObject  
  
메서드 시그니처:  
  
**Void UseObject(System.Object, Boolean)**  
  
#### 파라미터  
* obj: 정수 또는 16진수 형식의 실제 시리얼, 또는 "self"와 같은 이름 문자열.  
* skipqueue: 지정되지 않음 - 사용 방법에 대한 설명을 보세요. (옵션)  
  
설명:  
  
**Sends use (doubleclick) request for given object (parameter can be serial or alias).**  
  
예시:  
  
```python  
UseObject("mount")  
```  
  
### UseOnce  
  
메서드 시그니처:  
  
**Boolean UseOnce(Int32, Int32)**  
  
#### 파라미터  
* graphic: 아이템ID/그래픽 예시) 0x3db .  
* hue: 아이탬 색조 또는 모든 값에 -1. (옵션)  
  
설명:  
  
**Use a specific item type (graphic) from your backpack, only once**  
  
예시:  
  
```python  
UseOnce(0xff)  
```  
  
### UseType  
  
메서드 시그니처:  
  
**Void UseType(System.Object, Int32, System.Object)**  
  
#### 파라미터  
* type: 정수 또는 16진수 형식의 실제 시리얼, 또는 "self"와 같은 이름 문자열.  
* hue: 아이탬 색조 또는 모든 값에 -1. (옵션)  
* container: 정수 또는 16진수 형식의 실제 시리얼, 또는 "self"와 같은 이름 문자열. (옵션)  
  
설명:  
  
**Sends use (doubleclick) request for given type, optional parameters of hue and container object (defaults to player backpack) (parameters can be serial or alias).**  
  
예시:  
  
```python  
UseType(0xff)  
```  
  
### WaitForContents  
  
메서드 시그니처:  
  
**Boolean WaitForContents(System.Object, Int32)**  
  
#### 파라미터  
* obj: 정수 또는 16진수 형식의 실제 시리얼, 또는 "self"와 같은 이름 문자열.  
* timeout: milliseconds 지정된 시간초과됨. (옵션)  
  
설명:  
  
**Wait for container contents for given container.**  
  
예시:  
  
```python  
WaitForContents("backpack", 5000)  
```  
  
### WaitForContext  
  
메서드 시그니처:  
  
**Boolean WaitForContext(System.Object, Int32, Int32)**  
  
#### 파라미터  
* obj: 정수 또는 16진수 형식의 실제 시리얼, 또는 "self"와 같은 이름 문자열.  
* entry: 메뉴 화면 인덱스 숫자.  
* timeout: milliseconds 지정된 시간초과됨.  
  
설명:  
  
**Request or wait for a context menu option.**  
  
예시:  
  
```python  
WaitForContext(0x00aabbcc, 1, 5000)  
```  
  



## 타입  
### Layer  
* Invalid  
* OneHanded  
* TwoHanded  
* Shoes  
* Pants  
* Shirt  
* Helm  
* Gloves  
* Ring  
* Talisman  
* Neck  
* Hair  
* Waist  
* InnerTorso  
* Bracelet  
* Unused_xF  
* FacialHair  
* MiddleTorso  
* Earrings  
* Arms  
* Cloak  
* Backpack  
* OuterTorso  
* OuterLegs  
* InnerLegs  
* Mount  
* ShopBuy  
* ShopResale  
* ShopSell  
* Bank  
* LastValid  
  
### RegionAttributes  
* None  
* Guarded  
* Jail  
* Wilderness  
* Town  
* Dungeon  
* Special  
* Default  
  
### ShowNamesType  
* Mobiles  
* Corpses  
  
