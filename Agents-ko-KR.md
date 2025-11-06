# 클래식어시스트 매크로 명령어  
생성된 2025-11-06 오전 1:30:34  
버전: 4.500.1+caef4152379b9d2d54089cfe4fb7fe02fa3f2184  
Translated by Mark Hunt & Andy H.  
  
## 에이전트  
### Autoloot  
  
메서드 시그니처:  
  
**Void Autoloot(System.Object)**  
  
#### 파라미터  
* obj: 정수 또는 16진수 형식의 실제 시리얼, 또는 "self"와 같은 이름 문자열.  
  
설명:  
  
**Causes autoloot to check a particular container, even when not enabled, and bypassing the corpse type check**  
  
예시:  
  
```python  
Autoloot("found")  
```  
  
### Autolooting  
  
메서드 시그니처:  
  
**Boolean Autolooting()**  
  
설명:  
  
**Returns True if currently checking corpse / autolooting items.**  
  
예시:  
  
```python  
if Autolooting():  
```  
  
### ClearTrapPouch  
  
메서드 시그니처:  
  
**Void ClearTrapPouch()**  
  
설명:  
  
**Clears the items in the trap pouch agent...**  
  
예시:  
  
```python  
ClearTrapPouch()  
```  
  
### Counter  
  
메서드 시그니처:  
  
**Int32 Counter(System.String)**  
  
#### 파라미터  
* name: 에이전트 항목 이름.  
  
설명:  
  
**주어진 카운터 에이전트의 수를 반환합니다. **  
  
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
  
**특정된 드레스 에이전트의 모든 아이템을 입습니다.**  
  
예시:  
  
```python  
Dress("Dress-1")  
```  
  
### DressConfig  
  
메서드 시그니처:  
  
**Void DressConfig()**  
  
설명:  
  
**장착된 모든 아이템을 게임종료시 지속되지 않는 임시 목록에 추가**  
  
예시:  
  
```python  
DressConfig()  
```  
  
### Dressing  
  
메서드 시그니처:  
  
**Boolean Dressing()**  
  
설명:  
  
**드레스 에이전트 장비장착 유무에 상관 없이 작동합니다.**  
  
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
  
**오거나이저 에이전트를 실행합니다.**  
  
예시:  
  
```python  
Organizer("Organizer-1")  
```  
  
### Organizing  
  
메서드 시그니처:  
  
**Boolean Organizing()**  
  
설명:  
  
**오거나이저 에이전트가 작동 여부에 상관 없이 작동합니다.**  
  
예시:  
  
```python  
if Organizing():  
```  
  
### SetAutoloot  
  
메서드 시그니처:  
  
**Void SetAutoloot(System.String)**  
  
#### 파라미터  
* onoff: "on" or "off". (옵션)  
  
설명:  
  
**Enable/Disable/Toggle the Autoloot agent**  
  
예시:  
  
```python  
SetAutoloot("off")  
```  
  
### SetAutolootContainer  
  
메서드 시그니처:  
  
**Void SetAutolootContainer(System.Object)**  
  
#### 파라미터  
* obj: 정수 또는 16진수 형식의 실제 시리얼, 또는 "self"와 같은 이름 문자열.  
  
설명:  
  
**Autoloot 에이전트가 대상을 넣을 컨테이너를 지정합니다.**  
  
예시:  
  
```python  
SetAutolootContainer("backpack")  
```  
  
### SetOrganizerContainers  
  
메서드 시그니처:  
  
**Void SetOrganizerContainers(System.String, System.Object, System.Object)**  
  
#### 파라미터  
* entryname: 에이전트 항목 이름.  
* sourcecontainer: 정수 또는 16진수 형식의 실제 시리얼, 또는 "self"와 같은 이름 문자열. (옵션)  
* destinationcontainer: 정수 또는 16진수 형식의 실제 시리얼, 또는 "self"와 같은 이름 문자열. (옵션)  
  
설명:  
  
**지정된 오거나이저 이름의 소스 및 대상 설정**  
  
예시:  
  
```python  
SetOrganizerContainers("Organizer-1", "backpack", "bank")  
```  
  
### SetScavenger  
  
메서드 시그니처:  
  
**Void SetScavenger(System.String)**  
  
#### 파라미터  
* onoff: "on" or "off". (옵션)  
  
설명:  
  
**Enable/Disable/Toggle the Scavenger agent**  
  
예시:  
  
```python  
SetScavenger("off")  
```  
  
### SetTrapPouch  
  
메서드 시그니처:  
  
**Void SetTrapPouch(System.Object)**  
  
#### 파라미터  
* obj: 정수 또는 16진수 형식의 실제 시리얼, 또는 "self"와 같은 이름 문자열.  
  
설명:  
  
**Adds the specified item to the trap pouch agent item list...**  
  
예시:  
  
```python  
ClearTrapPouch()

if FindType(0xe79, -1, 'backpack'):
    Cast('Magic Trap', 'found')
    SetTrapPouch('found')  
```  
  
### SetVendorBuyAutoBuy  
  
메서드 시그니처:  
  
**Void SetVendorBuyAutoBuy(System.String, System.String)**  
  
#### 파라미터  
* listname: 리스트 이름.  
* onoff: "on" or "off". (옵션)  
  
설명:  
  
**지정된 이름의 자동구매를 활성화 또는 비활성화합니다.**  
  
예시:  
  
```python  
# set on
SetVendorBuyAutoBuy("regs", "on")
# set off
SetVendorBuyAutoBuy("regs", "off")
# default will toggle
SetVendorBuyAutoBuy("regs")  
```  
  
### StopDress  
  
메서드 시그니처:  
  
**Void StopDress()**  
  
설명:  
  
**Stops the dress agent is it is currently running**  
  
예시:  
  
```python  
StopDress()  
```  
  
### StopOrganizer  
  
메서드 시그니처:  
  
**Void StopOrganizer()**  
  
설명:  
  
**Stops the organizer agent if currently running**  
  
예시:  
  
```python  
StopOrganizer()  
```  
  
### Undress  
  
메서드 시그니처:  
  
**Void Undress(System.String)**  
  
#### 파라미터  
* name: 에이전트 항목 이름.  
  
설명:  
  
**모든 장비를 장착 해지합니다.**  
  
예시:  
  
```python  
Undress("Dress-1")  
```  
  
### UseTrapPouch  
  
메서드 시그니처:  
  
**Void UseTrapPouch()**  
  
설명:  
  
**Uses the first item in the Trap Pouch agent list...**  
  
예시:  
  
```python  
UseTrapPouch()  
```  
  



