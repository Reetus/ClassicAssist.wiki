# 클래식어시스트 매크로 명령어  
생성된 2020-07-08 오전 6:55:53  
버전: 0.3.5.0  
Translated by Mark Hunt & Andy H.  
  
## 게임오브젝트  
### AddFriend  
  
메서드 시그니처:  
  
**Int32 AddFriend(System.Object)**  
  
#### 파라미터  
* obj: 정수 또는 16진수 형식의 실제 시리얼, 또는 "self"와 같은 이름 문자열. (옵션)  
  
설명:  
  
**Adds a mobile to friends list, will display target cursor if no serial/alias supplied.**  
  
예시:  
  
```python  
AddFriend()  
```  
  
### Ally  
  
메서드 시그니처:  
  
**Boolean Ally(System.Object)**  
  
#### 파라미터  
* obj: 정수 또는 16진수 형식의 실제 시리얼, 또는 "self"와 같은 이름 문자열.  
  
설명:  
  
**Returns true if the mobile's notoriety is Ally**  
  
예시:  
  
```python  
if Criminal("mount"):  
```  
  
### BuffExists  
  
메서드 시그니처:  
  
**Boolean BuffExists(System.String)**  
  
#### 파라미터  
* name: 버프 이름.  
  
설명:  
  
**Check for a specific buff**  
  
예시:  
  
```python  
if BuffExists("Blood Oath"):  
```  
  
### BuffTime  
  
메서드 시그니처:  
  
**Double BuffTime(System.String)**  
  
#### 파라미터  
* name: 버프 이름.  
  
설명:  
  
**Returns milliseconds remaining for given buff name, or 0 if expired/not enabled.**  
  
예시:  
  
```python  
if not BuffExists('Enemy Of One') or BuffTime('Enemy Of One') < 5000:
    Cast('Enemy Of One')
  
```  
  
### ClearIgnoreList  
  
메서드 시그니처:  
  
**Void ClearIgnoreList()**  
  
설명:  
  
**Clears the ignore list.**  
  
예시:  
  
```python  
ClearIgnoreList()  
```  
  
### CountType  
  
메서드 시그니처:  
  
**Int32 CountType(Int32, System.Object, Int32)**  
  
#### 파라미터  
* graphic: 아이템ID/그래픽 예시) 0x3db .  
* source: 정수 또는 16진수 형식의 실제 시리얼, 또는 "self"와 같은 이름 문자열. (옵션)  
* hue: 아이탬 색조 또는 모든 값에 -1. (옵션)  
  
설명:  
  
**Amount comparison of item type inside a container.**  
  
예시:  
  
```python  
CountType(0xff, "backpack")  
```  
  
### CountTypeGround  
  
메서드 시그니처:  
  
**Int32 CountTypeGround(Int32, Int32, Int32)**  
  
#### 파라미터  
* graphic: 아이템ID/그래픽 예시) 0x3db .  
* hue: 아이탬 색조 또는 모든 값에 -1. (옵션)  
* range: 거리 예시) 10. (옵션)  
  
설명:  
  
**Amount comparison of item or mobile type on the ground.**  
  
예시:  
  
```python  
if CountGround(0xff, 0, 10) < 1:  
```  
  
### Criminal  
  
메서드 시그니처:  
  
**Boolean Criminal(System.Object)**  
  
#### 파라미터  
* obj: 정수 또는 16진수 형식의 실제 시리얼, 또는 "self"와 같은 이름 문자열.  
  
설명:  
  
**Returns true if the mobile's notoriety is Criminal**  
  
예시:  
  
```python  
if Criminal("mount"):  
```  
  
### Dead  
  
메서드 시그니처:  
  
**Boolean Dead(System.Object)**  
  
#### 파라미터  
* obj: 정수 또는 16진수 형식의 실제 시리얼, 또는 "self"와 같은 이름 문자열. (옵션)  
  
설명:  
  
**Returns true if given mobile is dead, false if not, if parameter is null, then returns the value from the player (parameter can be serial or alias).**  
  
예시:  
  
```python  
if Dead("self"):  
```  
  
### Dex  
  
메서드 시그니처:  
  
**Int32 Dex()**  
  
설명:  
  
**Returns the dexterity of the player**  
  
예시:  
  
```python  
if Str() < 100:  
```  
  
### DiffHits  
  
메서드 시그니처:  
  
**Int32 DiffHits(System.Object)**  
  
#### 파라미터  
* obj: 정수 또는 16진수 형식의 실제 시리얼, 또는 "self"와 같은 이름 문자열. (옵션)  
  
설명:  
  
**Returns the given mobiles difference between max and current hits, if parameter is null, then returns the value from the player (parameter can be serial or alias).**  
  
예시:  
  
```python  
if DiffHits("self") > 50:  
```  
  
### DiffWeight  
  
메서드 시그니처:  
  
**Int32 DiffWeight()**  
  
설명:  
  
**Returns the difference between max weight and weight.**  
  
예시:  
  
```python  
if DiffWeight() > 50:  
```  
  
### DirectionTo  
  
메서드 시그니처:  
  
**System.String DirectionTo(System.Object)**  
  
#### 파라미터  
* obj: 정수 또는 16진수 형식의 실제 시리얼, 또는 "self"와 같은 이름 문자열.  
  
설명:  
  
**Returns the Direction the entity is in relative to the player.**  
  
예시:  
  
```python  
Run(DirectionTo("enemy"))  
```  
  
### Distance  
  
메서드 시그니처:  
  
**Int32 Distance(System.Object)**  
  
#### 파라미터  
* obj: 정수 또는 16진수 형식의 실제 시리얼, 또는 "self"와 같은 이름 문자열. (옵션)  
  
설명:  
  
**Returns the distance to the given entity.**  
  
예시:  
  
```python  
if Distance("mount") < 4:  
```  
  
### Enemy  
  
메서드 시그니처:  
  
**Boolean Enemy(System.Object)**  
  
#### 파라미터  
* obj: 정수 또는 16진수 형식의 실제 시리얼, 또는 "self"와 같은 이름 문자열.  
  
설명:  
  
**Returns true if the mobile's notoriety is Enemy**  
  
예시:  
  
```python  
if Criminal("mount"):  
```  
  
### EquipWand  
  
메서드 시그니처:  
  
**Boolean EquipWand(System.String, Int32)**  
  
#### 파라미터  
* wandname: 지팡이 이름. 참조: [WandTypes](#WandTypes)  
* minimumcharges: 정수 값 - 사용 방법에 대한 설명을 보세요. (옵션)  
  
설명:  
  
**Search for a wand inside your backpack and equip it**  
  
예시:  
  
```python  
#Equip a fireball wand if one can be found in our backpack..
if FindWand("fireball", "backpack", 5):
 #Remove current item in hand
 if FindLayer("OneHanded"):
  ClearHands("left")
 #Equip the wand
 EquipWand("fireball")  
```  
  
### FindObject  
  
메서드 시그니처:  
  
**Boolean FindObject(System.Object, Int32, System.Object)**  
  
#### 파라미터  
* obj: 정수 또는 16진수 형식의 실제 시리얼, 또는 "self"와 같은 이름 문자열.  
* range: 거리 예시) 10. (옵션)  
* findlocation: 정수 또는 16진수 형식의 실제 시리얼, 또는 "self"와 같은 이름 문자열. (옵션)  
  
설명:  
  
**Searches for entity by serial and sets found alias, defaults to ground if no source given.**  
  
예시:  
  
```python  
# Find on ground
FindObject("mount")

# Find on ground with range
FindObject("mount", 10)

# Find in container, must specify search level or -1
FindObject("weapon", -1, "backpack")    
```  
  
### FindType  
  
메서드 시그니처:  
  
**Boolean FindType(Int32, Int32, System.Object, Int32)**  
  
#### 파라미터  
* graphic: 아이템ID/그래픽 예시) 0x3db .  
* range: 거리 예시) 10. (옵션)  
* findlocation: 정수 또는 16진수 형식의 실제 시리얼, 또는 "self"와 같은 이름 문자열. (옵션)  
* hue: 아이탬 색조 또는 모든 값에 -1. (옵션)  
  
설명:  
  
**Searches for entity by graphic ID and sets found alias, defaults to ground if no source given.**  
  
예시:  
  
```python  
# Look for a food item from a list and eat 1 if found.
if not ListExists("food"): 
 CreateList("food") 
 PushList("food", 0x9b7) #bird 
 PushList("food", 0x9d3) #ham 
 PushList("food", 0x97d) #cheese 
 PushList("food", 0x9d0) #apple 
 PushList("food", 0x9eb) #muffin 
 PushList("food", 0x97b) #fishsteak 
 PushList("food", 0x9c0) #sausage 
 PushList("food", 0x9f2) #ribs 
 PushList("food", 0x9d1) #grapes 
 PushList("food", 0x9d2) #peach 

for i in GetList("food"): 
 if FindType(i, -1, "backpack"): 
  UseObject("found") 
  break  
```  
  
### FindWand  
  
메서드 시그니처:  
  
**Boolean FindWand(System.String, System.Object, Int32)**  
  
#### 파라미터  
* wandname: 지팡이 이름. 참조: [WandTypes](#WandTypes)  
* containersource: 정수 또는 16진수 형식의 실제 시리얼, 또는 "self"와 같은 이름 문자열. (옵션)  
* minimumcharges: 정수 값 - 사용 방법에 대한 설명을 보세요. (옵션)  
  
설명:  
  
**Search for a wand and set alias "found".**  
  
예시:  
  
```python  
FindWand("fireball", "backpack", 10)  
```  
  
### Followers  
  
메서드 시그니처:  
  
**Int32 Followers()**  
  
설명:  
  
**Returns the number of current followers as per status bar data.**  
  
예시:  
  
```python  
if Followers() < 1:  
```  
  
### Gold  
  
메서드 시그니처:  
  
**Int32 Gold()**  
  
설명:  
  
**Returns the gold value as per status bar data.**  
  
예시:  
  
```python  
if Gold() < 2000:  
```  
  
### Graphic  
  
메서드 시그니처:  
  
**Int32 Graphic(System.Object)**  
  
#### 파라미터  
* obj: 정수 또는 16진수 형식의 실제 시리얼, 또는 "self"와 같은 이름 문자열. (옵션)  
  
설명:  
  
**Returns Item ID of given object (parameter can be serial or alias).**  
  
예시:  
  
```python  
Graphic("mount")  
```  
  
### Gray  
  
메서드 시그니처:  
  
**Boolean Gray(System.Object)**  
  
#### 파라미터  
* obj: 정수 또는 16진수 형식의 실제 시리얼, 또는 "self"와 같은 이름 문자열.  
  
설명:  
  
**Returns true if the mobile's notoriety is Attackable**  
  
예시:  
  
```python  
if Criminal("mount"):  
```  
  
### Hidden  
  
메서드 시그니처:  
  
**Boolean Hidden(System.Object)**  
  
#### 파라미터  
* obj: 정수 또는 16진수 형식의 실제 시리얼, 또는 "self"와 같은 이름 문자열. (옵션)  
  
설명:  
  
**Returns true if given mobile is hidden, false if not, if parameter is null, then returns the value from the player (parameter can be serial or alias).**  
  
예시:  
  
```python  
if Hidden("self"):  
```  
  
### Hits  
  
메서드 시그니처:  
  
**Int32 Hits(System.Object)**  
  
#### 파라미터  
* obj: 정수 또는 16진수 형식의 실제 시리얼, 또는 "self"와 같은 이름 문자열. (옵션)  
  
설명:  
  
**Returns the given mobiles hitpoints, if parameter is null, then returns the value from the player (parameter can be serial or alias).**  
  
예시:  
  
```python  
hits = Hits("self")  
```  
  
### Hue  
  
메서드 시그니처:  
  
**Int32 Hue(System.Object)**  
  
#### 파라미터  
* obj: 정수 또는 16진수 형식의 실제 시리얼, 또는 "self"와 같은 이름 문자열. (옵션)  
  
설명:  
  
**Returns Hue of given object (parameter can be serial or alias).**  
  
예시:  
  
```python  
if Hue("mount") == 0:  
```  
  
### IgnoreObject  
  
메서드 시그니처:  
  
**Void IgnoreObject(System.Object)**  
  
#### 파라미터  
* obj: 정수 또는 16진수 형식의 실제 시리얼, 또는 "self"와 같은 이름 문자열.  
  
설명:  
  
**Ignores the given object from find commands**  
  
예시:  
  
```python  
IgnoreObject("self")  
```  
  
### InFriendList  
  
메서드 시그니처:  
  
**Boolean InFriendList(System.Object)**  
  
#### 파라미터  
* obj: 정수 또는 16진수 형식의 실제 시리얼, 또는 "self"와 같은 이름 문자열.  
  
설명:  
  
**Returns true if supplied mobile exists in the friends list.**  
  
예시:  
  
```python  
if InFriendList("last"):  
```  
  
### InIgnoreList  
  
메서드 시그니처:  
  
**Boolean InIgnoreList(System.Object)**  
  
#### 파라미터  
* obj: 정수 또는 16진수 형식의 실제 시리얼, 또는 "self"와 같은 이름 문자열.  
  
설명:  
  
**Check whether the given serial / alias exists in the ignore list.**  
  
예시:  
  
```python  
if InIgnoreList("mount"):  
```  
  
### Innocent  
  
메서드 시그니처:  
  
**Boolean Innocent(System.Object)**  
  
#### 파라미터  
* obj: 정수 또는 16진수 형식의 실제 시리얼, 또는 "self"와 같은 이름 문자열.  
  
설명:  
  
**Returns true if the mobile's notoriety is Innocent**  
  
예시:  
  
```python  
if Criminal("mount"):  
```  
  
### InParty  
  
메서드 시그니처:  
  
**Boolean InParty(System.Object)**  
  
#### 파라미터  
* obj: 정수 또는 16진수 형식의 실제 시리얼, 또는 "self"와 같은 이름 문자열.  
  
설명:  
  
**Return the true if the given serial/alias is in party with you.**  
  
예시:  
  
```python  
if InParty("friend"):  
```  
  
### InRange  
  
메서드 시그니처:  
  
**Boolean InRange(System.Object, Int32)**  
  
#### 파라미터  
* obj: 정수 또는 16진수 형식의 실제 시리얼, 또는 "self"와 같은 이름 문자열.  
* distance: 거리.  
  
설명:  
  
**Check for range between your character and another mobile or an item**  
  
예시:  
  
```python  
if InRange("enemy", 10):  
```  
  
### Int  
  
메서드 시그니처:  
  
**Int32 Int()**  
  
설명:  
  
**Returns the intelligence of the player**  
  
예시:  
  
```python  
if Str() < 100:  
```  
  
### Invulnerable  
  
메서드 시그니처:  
  
**Boolean Invulnerable(System.Object)**  
  
#### 파라미터  
* obj: 정수 또는 16진수 형식의 실제 시리얼, 또는 "self"와 같은 이름 문자열.  
  
설명:  
  
**Returns true if the mobile's notoriety is Invulnerable**  
  
예시:  
  
```python  
if Criminal("mount"):  
```  
  
### Luck  
  
메서드 시그니처:  
  
**Int32 Luck()**  
  
설명:  
  
**Returns the luck value as per status bar data.**  
  
예시:  
  
```python  
if Luck() < 800:  
```  
  
### Mana  
  
메서드 시그니처:  
  
**Int32 Mana(System.Object)**  
  
#### 파라미터  
* obj: 정수 또는 16진수 형식의 실제 시리얼, 또는 "self"와 같은 이름 문자열. (옵션)  
  
설명:  
  
**Returns the given mobiles mana, if parameter is null, then returns the value from the player (parameter can be serial or alias).**  
  
예시:  
  
```python  
if Mana("self") < 25:  
```  
  
### MaxFollowers  
  
메서드 시그니처:  
  
**Int32 MaxFollowers()**  
  
설명:  
  
**Returns the number of max followers as per status bar data.**  
  
예시:  
  
```python  
if Followers() == MaxFollowers():  
```  
  
### MaxHits  
  
메서드 시그니처:  
  
**Int32 MaxHits(System.Object)**  
  
#### 파라미터  
* obj: 정수 또는 16진수 형식의 실제 시리얼, 또는 "self"와 같은 이름 문자열. (옵션)  
  
설명:  
  
**Returns the given mobiles max hitpoints, if parameter is null, then returns the value from the player (parameter can be serial or alias).**  
  
예시:  
  
```python  
hits = MaxHits("self")  
```  
  
### MaxMana  
  
메서드 시그니처:  
  
**Int32 MaxMana(System.Object)**  
  
#### 파라미터  
* obj: 정수 또는 16진수 형식의 실제 시리얼, 또는 "self"와 같은 이름 문자열. (옵션)  
  
설명:  
  
**Returns the given mobiles max mana, if parameter is null, then returns the value from the player (parameter can be serial or alias).**  
  
예시:  
  
```python  
mana = MaxMana("self")  
```  
  
### MaxStam  
  
메서드 시그니처:  
  
**Int32 MaxStam(System.Object)**  
  
#### 파라미터  
* obj: 정수 또는 16진수 형식의 실제 시리얼, 또는 "self"와 같은 이름 문자열. (옵션)  
  
설명:  
  
**Returns the given mobiles max stamina, if parameter is null, then returns the value from the player (parameter can be serial or alias).**  
  
예시:  
  
```python  
stam = MaxStam("self")  
```  
  
### MaxWeight  
  
메서드 시그니처:  
  
**Int32 MaxWeight()**  
  
설명:  
  
**Returns the max weight as per status bar data.**  
  
예시:  
  
```python  
if MaxWeight() < 300:  
```  
  
### Mounted  
  
메서드 시그니처:  
  
**Boolean Mounted(System.Object)**  
  
#### 파라미터  
* obj: 정수 또는 16진수 형식의 실제 시리얼, 또는 "self"와 같은 이름 문자열.  
  
설명:  
  
**Returns true if the specified mobile is mounted.**  
  
예시:  
  
```python  
if Mounted("self"):  
```  
  
### MoveItem  
  
메서드 시그니처:  
  
**Void MoveItem(System.Object, System.Object, Int32, Int32, Int32)**  
  
#### 파라미터  
* item: 정수 또는 16진수 형식의 실제 시리얼, 또는 "self"와 같은 이름 문자열.  
* destination: 정수 또는 16진수 형식의 실제 시리얼, 또는 "self"와 같은 이름 문자열.  
* amount: 수량을 나타내는 정수, 예) 10. (옵션)  
* x: X 좌표. (옵션)  
* y: Y 좌표. (옵션)  
  
설명:  
  
**Move item to container (parameters can be serials or aliases).**  
  
예시:  
  
```python  
MoveItem("source", "destination")  
```  
  
### MoveItemOffset  
  
메서드 시그니처:  
  
**Void MoveItemOffset(System.Object, Int32, Int32, Int32, Int32)**  
  
#### 파라미터  
* obj: 정수 또는 16진수 형식의 실제 시리얼, 또는 "self"와 같은 이름 문자열.  
* xoffset: X 좌표 변수.  
* yoffset: Y 좌표 변수.  
* zoffset: Z 좌표 변수.  
* amount: 수량을 나타내는 정수, 예) 10. (옵션)  
  
설명:  
  
**Move the given serial/alias to the specified x,y,z offset of the player, no amount specified or -1 will move the full stack.**  
  
예시:  
  
```python  
MoveItemOffset("trashitem", 0, 1, 0, -1)  
```  
  
### MoveType  
  
메서드 시그니처:  
  
**Void MoveType(Int32, System.Object, System.Object, Int32, Int32, Int32, Int32, Int32)**  
  
#### 파라미터  
* id: 아이템ID/그래픽 예시) 0x3db .  
* sourcecontainer: 정수 또는 16진수 형식의 실제 시리얼, 또는 "self"와 같은 이름 문자열.  
* destinationcontainer: 정수 또는 16진수 형식의 실제 시리얼, 또는 "self"와 같은 이름 문자열.  
* x: X 좌표. (옵션)  
* y: Y 좌표. (옵션)  
* z: Z 좌표. (옵션)  
* hue: 아이탬 색조 또는 모든 값에 -1. (옵션)  
* amount: 수량을 나타내는 정수, 예) 10. (옵션)  
  
설명:  
  
**Move a type from source to destintion.**  
  
예시:  
  
```python  
#To move a type to another container...

MoveType(0x170f, "backpack", "bank")

#Destination can be the ground by specifying destination container to -1 and specifying the coordinates...

MoveType(0x170f, "backpack", -1, 1928, 2526, 0)

#Optional parameters exist for Hue and Amount, to move 10 maximum with the a Hue of 50...
MoveType(0x170f, "backpack", "bank", -1, -1, 0, 50, 10)  
```  
  
### MoveTypeOffset  
  
메서드 시그니처:  
  
**Boolean MoveTypeOffset(Int32, System.Object, Int32, Int32, Int32, Int32)**  
  
#### 파라미터  
* id: 아이템ID/그래픽 예시) 0x3db .  
* findlocation: 정수 또는 16진수 형식의 실제 시리얼, 또는 "self"와 같은 이름 문자열.  
* xoffset: X 좌표 변수.  
* yoffset: Y 좌표 변수.  
* zoffset: Z 좌표 변수.  
* amount: 수량을 나타내는 정수, 예) 10. (옵션)  
  
설명:  
  
**Move the given type from the specified source container to the specified x,y,z offset of the player, no amount specified or -1 will move the full stack.**  
  
예시:  
  
```python  
MoveTypeOffset(0xf0e, "backpack", 0, 1, 0, -1)  
```  
  
### Murderer  
  
메서드 시그니처:  
  
**Boolean Murderer(System.Object)**  
  
#### 파라미터  
* obj: 정수 또는 16진수 형식의 실제 시리얼, 또는 "self"와 같은 이름 문자열.  
  
설명:  
  
**Returns true if the mobile's notoriety is Murderer**  
  
예시:  
  
```python  
if Criminal("mount"):  
```  
  
### Name  
  
메서드 시그니처:  
  
**System.String Name(System.Object)**  
  
#### 파라미터  
* obj: 정수 또는 16진수 형식의 실제 시리얼, 또는 "self"와 같은 이름 문자열. (옵션)  
  
설명:  
  
**Return the name of the given mobile.**  
  
예시:  
  
```python  
if Name("self") == "Shmoo":  
```  
  
### Paralyzed  
  
메서드 시그니처:  
  
**Boolean Paralyzed(System.Object)**  
  
#### 파라미터  
* obj: 정수 또는 16진수 형식의 실제 시리얼, 또는 "self"와 같은 이름 문자열.  
  
설명:  
  
**Returns true if the specified mobile is frozen.**  
  
예시:  
  
```python  
if Paralyzed("self"):  
```  
  
### Poisoned  
  
메서드 시그니처:  
  
**Boolean Poisoned(System.Object)**  
  
#### 파라미터  
* obj: 정수 또는 16진수 형식의 실제 시리얼, 또는 "self"와 같은 이름 문자열.  
  
설명:  
  
**Returns true if the specified mobile is poisoned.**  
  
예시:  
  
```python  
if Poisoned("self"):  
```  
  
### Rehue  
  
메서드 시그니처:  
  
**Void Rehue(System.Object, Int32)**  
  
#### 파라미터  
* obj: 정수 또는 16진수 형식의 실제 시리얼, 또는 "self"와 같은 이름 문자열.  
* hue: 아이탬 색조 또는 모든 값에 -1.  
  
설명:  
  
**Rehue an item/mobile the specified hue value, set to 0 to remove. (Experimental)**  
  
예시:  
  
```python  
Rehue("mount", 1176)  
```  
  
### RemoveFriend  
  
메서드 시그니처:  
  
**Void RemoveFriend(System.Object)**  
  
#### 파라미터  
* obj: 정수 또는 16진수 형식의 실제 시리얼, 또는 "self"와 같은 이름 문자열. (옵션)  
  
설명:  
  
**Removes a mobile from the friends list, will display target cursor if no serial/alias supplied.**  
  
예시:  
  
```python  
RemoveFriend()  
```  
  
### SpecialMoveExists  
  
메서드 시그니처:  
  
**Boolean SpecialMoveExists(System.String)**  
  
#### 파라미터  
* name: 특수기 이름.  
  
설명:  
  
**Check for a specific special move**  
  
예시:  
  
```python  
if SpecialMoveExists("Death Strike"):  
```  
  
### Stam  
  
메서드 시그니처:  
  
**Int32 Stam(System.Object)**  
  
#### 파라미터  
* obj: 정수 또는 16진수 형식의 실제 시리얼, 또는 "self"와 같은 이름 문자열. (옵션)  
  
설명:  
  
**Returns the given mobiles stamina, if parameter is null, then returns the value from the player (parameter can be serial or alias).**  
  
예시:  
  
```python  
if Stam("self") < 25:  
```  
  
### Str  
  
메서드 시그니처:  
  
**Int32 Str()**  
  
설명:  
  
**Returns the strength of the player**  
  
예시:  
  
```python  
if Str() < 100:  
```  
  
### TithingPoints  
  
메서드 시그니처:  
  
**Int32 TithingPoints()**  
  
설명:  
  
**Returns the current players' tithing points.**  
  
예시:  
  
```python  
if TithingPoints() < 1000:  
```  
  
### War  
  
메서드 시그니처:  
  
**Boolean War(System.Object)**  
  
#### 파라미터  
* obj: 정수 또는 16진수 형식의 실제 시리얼, 또는 "self"와 같은 이름 문자열.  
  
설명:  
  
**Checks whether a mobile is in war mode.**  
  
예시:  
  
```python  
if War("self"):  
```  
  
### Weight  
  
메서드 시그니처:  
  
**Int32 Weight()**  
  
설명:  
  
**Returns the current weight as as per status bar data.**  
  
예시:  
  
```python  
if Weight() > 300:  
```  
  
### X  
  
메서드 시그니처:  
  
**Int32 X(System.Object)**  
  
#### 파라미터  
* obj: 정수 또는 16진수 형식의 실제 시리얼, 또는 "self"와 같은 이름 문자열. (옵션)  
  
설명:  
  
**Returns X coordinate of given object (parameter can be serial or alias).**  
  
예시:  
  
```python  
x = X("self")  
```  
  
### Y  
  
메서드 시그니처:  
  
**Int32 Y(System.Object)**  
  
#### 파라미터  
* obj: 정수 또는 16진수 형식의 실제 시리얼, 또는 "self"와 같은 이름 문자열. (옵션)  
  
설명:  
  
**Returns Y coordinate of given object (parameter can be serial or alias).**  
  
예시:  
  
```python  
y = Y("self")  
```  
  
### YellowHits  
  
메서드 시그니처:  
  
**Boolean YellowHits(System.Object)**  
  
#### 파라미터  
* obj: 정수 또는 16진수 형식의 실제 시리얼, 또는 "self"와 같은 이름 문자열.  
  
설명:  
  
**Returns true if the specified mobile is yellowhits.**  
  
예시:  
  
```python  
if YellowHits("self"):  
```  
  
### Z  
  
메서드 시그니처:  
  
**Int32 Z(System.Object)**  
  
#### 파라미터  
* obj: 정수 또는 16진수 형식의 실제 시리얼, 또는 "self"와 같은 이름 문자열. (옵션)  
  
설명:  
  
**Returns Z coordinate of given object (parameter can be serial or alias).**  
  
예시:  
  
```python  
y = Y("self")  
```  
  



## 타입  
### WandTypes  
* Clumsy  
* Identification  
* Heal  
* Feeblemind  
* Weaken  
* Magic_Arrow  
* Harm  
* Fireball  
* Greater_Heal  
* Lightning  
* Mana_Drain  
  
