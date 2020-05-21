# ClassicAssist Macro Commands  
Generated on 5/21/2020 1:01:11 PM  
Version: 0.2.84.154  
  
## Abilities  
### ClearAbility  
  
Method Signature:  
  
**Void ClearAbility()**  
  
Description:  
  
**Clear weapon ability.**  
  
Example:  
  
```python  
ClearAbility()  
```  
  
### Fly  
  
Method Signature:  
  
**Void Fly()**  
  
Description:  
  
**(Garoyle) Start flying if not already flying.**  
  
Example:  
  
```python  
Fly()  
```  
  
### Flying  
  
Method Signature:  
  
**Boolean Flying(System.Object)**  
  
Description:  
  
**Returns true if mobile is currently flying.**  
  
Example:  
  
```python  
if Flying("self"):  
```  
  
### Land  
  
Method Signature:  
  
**Void Land()**  
  
Description:  
  
**(Garoyle) Stop flying if currently flying.**  
  
Example:  
  
```python  
Land()  
```  
  
### SetAbility  
  
Method Signature:  
  
**Void SetAbility(System.String, System.String)**  
  
Description:  
  
**Set weapon ability, parameter "primary" / "secondary".**  
  
Example:  
  
```python  
SetAbility("primary")  
```  
  



## Actions  
### Attack  
  
Method Signature:  
  
**Void Attack(System.Object)**  
  
Description:  
  
**Attack mobile (parameter can be serial or alias).**  
  
Example:  
  
```python  
Attack("last")  
```  
  
### BandageSelf  
  
Method Signature:  
  
**Boolean BandageSelf()**  
  
Description:  
  
**Applies a bandage to the player.**  
  
Example:  
  
```python  
BandageSelf()  
```  
  
### ClearHands  
  
Method Signature:  
  
**Void ClearHands(System.String)**  
  
Description:  
  
**Clear hands, "left", "right", or "both"**  
  
Example:  
  
```python  
ClearHands("both")  
```  
  
### ClearUseOnce  
  
Method Signature:  
  
**Void ClearUseOnce()**  
  
Description:  
  
**Clear UseOnce list.**  
  
Example:  
  
```python  
ClearUseOnce()  
```  
  
### ClickObject  
  
Method Signature:  
  
**Void ClickObject(System.Object)**  
  
Description:  
  
**Single click object (parameter can be serial or alias).**  
  
Example:  
  
```python  
ClickObject("last")  
```  
  
### Contents  
  
Method Signature:  
  
**Int32 Contents(System.Object)**  
  
Description:  
  
**Returns the item count for given container.**  
  
Example:  
  
```python  
if Contents("backpack") > 120:  
```  
  
### ContextMenu  
  
Method Signature:  
  
**Void ContextMenu(Int32, Int32)**  
  
Description:  
  
**Request a context menu option.**  
  
Example:  
  
```python  
ContextMenu(0x00aabbcc, 1)  
```  
  
### EquipItem  
  
Method Signature:  
  
**Void EquipItem(System.Object, System.Object)**  
  
Description:  
  
**Equip a specific item into a given layer. Use object inspector to determine layer value.**  
  
Example:  
  
```python  
EquipItem("axe", "TwoHanded")  
```  
  
### EquipLastWeapon  
  
Method Signature:  
  
**Void EquipLastWeapon()**  
  
Description:  
  
**Send quick switch weapon packet (probably not supported on pre-AoS servers.**  
  
Example:  
  
```python  
EquipLastWeapon()  
```  
  
### EquipType  
  
Method Signature:  
  
**Void EquipType(Int32, System.Object)**  
  
Description:  
  
**Equip a specific type into a given layer. Use object inspector to determine layer value.**  
  
Example:  
  
```python  
EquipType(0xff, "TwoHanded")  
```  
  
### Feed  
  
Method Signature:  
  
**Void Feed(System.Object, Int32, Int32, Int32)**  
  
Description:  
  
**Feed a given alias or serial with graphic.**  
  
Example:  
  
```python  
Feed("mount", 0xff)  
```  
  
### FindLayer  
  
Method Signature:  
  
**Boolean FindLayer(System.Object, System.Object)**  
  
Description:  
  
**Returns true and updates found alias if an item exists in the specified layer, option serial/alias for mobile to check.**  
  
Example:  
  
```python  
if FindLayer("OneHanded"):  
```  
  
### InRegion  
  
Method Signature:  
  
**Boolean InRegion(System.String, System.Object)**  
  
Description:  
  
**Returns true if the region of the target has the specified attribute.**  
  
Example:  
  
```python  
if InRegion("Guarded", "self")  
```  
  
### Ping  
  
Method Signature:  
  
**Int64 Ping()**  
  
Description:  
  
**Retrieve an approximated ping with server. -1 on failure.**  
  
Example:  
  
```python  
Ping()  
```  
  
### Rename  
  
Method Signature:  
  
**Void Rename(System.Object, System.String)**  
  
Description:  
  
**Sends rename request.**  
  
Example:  
  
```python  
Rename("mount", "Snoopy")  
```  
  
### ShowNames  
  
Method Signature:  
  
**Void ShowNames(System.String)**  
  
Description:  
  
**Display corpses and/or mobiles names (parameter "mobiles" or "corpses".**  
  
Example:  
  
```python  
ShowNames("corpses")  
```  
  
### ToggleMounted  
  
Method Signature:  
  
**Void ToggleMounted()**  
  
Description:  
  
**Unmounts if mounted, or mounts if unmounted, will prompt for mount if no "mount" alias.**  
  
Example:  
  
```python  
ToggleMounted()  
```  
  
### UseObject  
  
Method Signature:  
  
**Void UseObject(System.Object, Boolean)**  
  
Description:  
  
**Sends use (doubleclick) request for given object (parameter can be serial or alias).**  
  
Example:  
  
```python  
UseObject("mount")  
```  
  
### UseOnce  
  
Method Signature:  
  
**Boolean UseOnce(Int32, Int32)**  
  
Description:  
  
**Use a specific item type (graphic) from your backpack, only once**  
  
Example:  
  
```python  
UseOnce(0xff)  
```  
  
### UseType  
  
Method Signature:  
  
**Void UseType(System.Object, Int32, System.Object)**  
  
Description:  
  
**Sends use (doubleclick) request for given type, optional parameters of hue and container object (defaults to player backpack) (parameters can be serial or alias).**  
  
Example:  
  
```python  
UseType(0xff)  
```  
  
### WaitForContents  
  
Method Signature:  
  
**Boolean WaitForContents(System.Object, Int32)**  
  
Description:  
  
**Wait for container contents for given container.**  
  
Example:  
  
```python  
WaitForContents("backpack", 5000)  
```  
  
### WaitForContext  
  
Method Signature:  
  
**Boolean WaitForContext(System.Object, Int32, Int32)**  
  
Description:  
  
**Request or wait for a context menu option.**  
  
Example:  
  
```python  
WaitForContext(0x00aabbcc, 1, 5000)  
```  
  



## Agents  
### Counter  
  
Method Signature:  
  
**Int32 Counter(System.String)**  
  
Description:  
  
**Returns the count of the given counter agent.**  
  
Example:  
  
```python  
Counter("bm")  
```  
  
### Dress  
  
Method Signature:  
  
**Void Dress(System.String)**  
  
Description:  
  
**Dress all items in the specified dress agent.**  
  
Example:  
  
```python  
Dress("Dress-1")  
```  
  
### DressConfig  
  
Method Signature:  
  
**Void DressConfig()**  
  
Description:  
  
**Adds all equipped items to a temporary list that isn't persisted on client close.**  
  
Example:  
  
```python  
DressConfig()  
```  
  
### Dressing  
  
Method Signature:  
  
**Boolean Dressing()**  
  
Description:  
  
**Returns true if the Dress agent is currently dressing or undressing.**  
  
Example:  
  
```python  
if Dressing():  
```  
  
### Organizer  
  
Method Signature:  
  
**Void Organizer(System.String, System.Object, System.Object)**  
  
Description:  
  
**Executes the named Organizer agent.**  
  
Example:  
  
```python  
Organize("Organizer-1")  
```  
  
### Organizing  
  
Method Signature:  
  
**Boolean Organizing()**  
  
Description:  
  
**Returns true if currently running an organizer agent, or false if not.**  
  
Example:  
  
```python  
if Organizing():  
```  
  
### SetAutolootContainer  
  
Method Signature:  
  
**Void SetAutolootContainer(System.Object)**  
  
Description:  
  
**Sets the container for the Autoloot agent to put items into...**  
  
Example:  
  
```python  
SetAutolootContainer("backpack")  
```  
  
### Undress  
  
Method Signature:  
  
**Void Undress(System.String)**  
  
Description:  
  
**Undress all items in the specified dress agent.**  
  
Example:  
  
```python  
Undress("Dress-1")  
```  
  



## Aliases  
### FindAlias  
  
Method Signature:  
  
**Boolean FindAlias(System.String)**  
  
Description:  
  
**Returns true if alias serial can be found on screen, false if not.**  
  
Example:  
  
```python  
if FindAlias("mount"):  
```  
  
### GetAlias  
  
Method Signature:  
  
**Int32 GetAlias(System.String)**  
  
Description:  
  
**Gets the value of the given alias name.**  
  
Example:  
  
```python  
GetAlias("mount")  
```  
  
### PromptAlias  
  
Method Signature:  
  
**Void PromptAlias(System.String)**  
  
Description:  
  
**Prompt with an in-game target cursor to supply value for given alias name.**  
  
Example:  
  
```python  
PromptAlias("mount")  
```  
  
### SetAlias  
  
Method Signature:  
  
**Void SetAlias(System.String, System.Object)**  
  
Description:  
  
**Sets the value of the given alias name.**  
  
Example:  
  
```python  
SetAlias("mount", 0x40000001")  
```  
  
### SetMacroAlias  
  
Method Signature:  
  
**Void SetMacroAlias(System.String, System.Object)**  
  
Description:  
  
**Sets the value of the given alias name, alias is valid only in the current macro.**  
  
Example:  
  
```python  
SetMacroAlias("mount", 0x40000001")  
```  
  
### UnsetAlias  
  
Method Signature:  
  
**Void UnsetAlias(System.String)**  
  
Description:  
  
**Removes the alias name given.**  
  
Example:  
  
```python  
UnsetAlias("mount")  
```  
  



## Entity  
### AddFriend  
  
Method Signature:  
  
**Void AddFriend(System.Object)**  
  
Description:  
  
**Adds a mobile to friends list, will display target cursor if no serial/alias supplied.**  
  
Example:  
  
```python  
AddFriend()  
```  
  
### Ally  
  
Method Signature:  
  
**Boolean Ally(System.Object)**  
  
Description:  
  
**Returns true if the mobile's notoriety is Ally**  
  
Example:  
  
```python  
if Criminal("mount"):  
```  
  
### BuffExists  
  
Method Signature:  
  
**Boolean BuffExists(System.String)**  
  
Description:  
  
**Check for a specific buff**  
  
Example:  
  
```python  
if BuffExists("Blood Oath"):  
```  
  
### ClearIgnoreList  
  
Method Signature:  
  
**Void ClearIgnoreList()**  
  
Description:  
  
**Clears the ignore list.**  
  
Example:  
  
```python  
ClearIgnoreList()  
```  
  
### CountType  
  
Method Signature:  
  
**Int32 CountType(Int32, System.Object, Int32)**  
  
Description:  
  
**Amount comparison of item type inside a container.**  
  
Example:  
  
```python  
CountType(0xff, "backpack")  
```  
  
### CountTypeGround  
  
Method Signature:  
  
**Int32 CountTypeGround(Int32, Int32, Int32)**  
  
Description:  
  
**Amount comparison of item or mobile type on the ground.**  
  
Example:  
  
```python  
if CountGround(0xff, 0, 10) < 1:  
```  
  
### Criminal  
  
Method Signature:  
  
**Boolean Criminal(System.Object)**  
  
Description:  
  
**Returns true if the mobile's notoriety is Criminal**  
  
Example:  
  
```python  
if Criminal("mount"):  
```  
  
### Dead  
  
Method Signature:  
  
**Boolean Dead(System.Object)**  
  
Description:  
  
**Returns true if given mobile is dead, false if not, if parameter is null, then returns the value from the player (parameter can be serial or alias).**  
  
Example:  
  
```python  
if Dead("self"):  
```  
  
### Dex  
  
Method Signature:  
  
**Int32 Dex()**  
  
Description:  
  
**Returns the dexterity of the player**  
  
Example:  
  
```python  
if Str() < 100:  
```  
  
### DiffHits  
  
Method Signature:  
  
**Int32 DiffHits(System.Object)**  
  
Description:  
  
**Returns the given mobiles difference between max and current hits, if parameter is null, then returns the value from the player (parameter can be serial or alias).**  
  
Example:  
  
```python  
if DiffHits("self") > 50:  
```  
  
### DiffWeight  
  
Method Signature:  
  
**Int32 DiffWeight()**  
  
Description:  
  
**Returns the difference between max weight and weight.**  
  
Example:  
  
```python  
if DiffWeight() > 50:  
```  
  
### DirectionTo  
  
Method Signature:  
  
**System.String DirectionTo(System.Object)**  
  
Description:  
  
**Returns the Direction the entity is in relative to the player.**  
  
Example:  
  
```python  
Run(DirectionTo("enemy"))  
```  
  
### Distance  
  
Method Signature:  
  
**Int32 Distance(System.Object)**  
  
Description:  
  
**Returns the distance to the given entity.**  
  
Example:  
  
```python  
if Distance("mount") < 4:  
```  
  
### Enemy  
  
Method Signature:  
  
**Boolean Enemy(System.Object)**  
  
Description:  
  
**Returns true if the mobile's notoriety is Enemy**  
  
Example:  
  
```python  
if Criminal("mount"):  
```  
  
### EquipWand  
  
Method Signature:  
  
**Boolean EquipWand(System.String, Int32)**  
  
Description:  
  
**Search for a wand inside your backpack and equip it**  
  
Example:  
  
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
  
Method Signature:  
  
**Boolean FindObject(System.Object, Int32, System.Object)**  
  
Description:  
  
**Searches for entity by serial and sets found alias, defaults to ground if no source given.**  
  
Example:  
  
```python  
# Find on ground
FindObject("mount")

# Find on ground with range
FindObject("mount", 10)

# Find in container, must specify search level or -1
FindObject("weapon", -1, "backpack")    
```  
  
### FindType  
  
Method Signature:  
  
**Boolean FindType(Int32, Int32, System.Object, Int32)**  
  
Description:  
  
**Searches for entity by graphic ID and sets found alias, defaults to ground if no source given.**  
  
Example:  
  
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
  
Method Signature:  
  
**Boolean FindWand(System.String, System.Object, Int32)**  
  
Description:  
  
**Search for a wand and set alias "found".**  
  
Example:  
  
```python  
FindWand("fireball", "backpack", 10)  
```  
  
### Followers  
  
Method Signature:  
  
**Int32 Followers()**  
  
Description:  
  
**Returns the number of current followers as per status bar data.**  
  
Example:  
  
```python  
if Followers() < 1:  
```  
  
### Gold  
  
Method Signature:  
  
**Int32 Gold()**  
  
Description:  
  
**Returns the gold value as per status bar data.**  
  
Example:  
  
```python  
if Gold() < 2000:  
```  
  
### Graphic  
  
Method Signature:  
  
**Int32 Graphic(System.Object)**  
  
Description:  
  
**Returns Item ID of given object (parameter can be serial or alias).**  
  
Example:  
  
```python  
Graphic("mount")  
```  
  
### Gray  
  
Method Signature:  
  
**Boolean Gray(System.Object)**  
  
Description:  
  
**Returns true if the mobile's notoriety is Attackable**  
  
Example:  
  
```python  
if Criminal("mount"):  
```  
  
### Hidden  
  
Method Signature:  
  
**Boolean Hidden(System.Object)**  
  
Description:  
  
**Returns true if given mobile is hidden, false if not, if parameter is null, then returns the value from the player (parameter can be serial or alias).**  
  
Example:  
  
```python  
if Hidden("self"):  
```  
  
### Hits  
  
Method Signature:  
  
**Int32 Hits(System.Object)**  
  
Description:  
  
**Returns the given mobiles hitpoints, if parameter is null, then returns the value from the player (parameter can be serial or alias).**  
  
Example:  
  
```python  
hits = Hits("self")  
```  
  
### Hue  
  
Method Signature:  
  
**Int32 Hue(System.Object)**  
  
Description:  
  
**Returns Hue of given object (parameter can be serial or alias).**  
  
Example:  
  
```python  
if Hue("mount") == 0:  
```  
  
### IgnoreObject  
  
Method Signature:  
  
**Void IgnoreObject(System.Object)**  
  
Description:  
  
**Ignores the given object from find commands**  
  
Example:  
  
```python  
IgnoreObject("self")  
```  
  
### InFriendList  
  
Method Signature:  
  
**Boolean InFriendList(System.Object)**  
  
Description:  
  
**Returns true if supplied mobile exists in the friends list.**  
  
Example:  
  
```python  
if InFriendList("last"):  
```  
  
### InIgnoreList  
  
Method Signature:  
  
**Boolean InIgnoreList(System.Object)**  
  
Description:  
  
**Check whether the given serial / alias exists in the ignore list.**  
  
Example:  
  
```python  
if InIgnoreList("mount"):  
```  
  
### Innocent  
  
Method Signature:  
  
**Boolean Innocent(System.Object)**  
  
Description:  
  
**Returns true if the mobile's notoriety is Innocent**  
  
Example:  
  
```python  
if Criminal("mount"):  
```  
  
### InParty  
  
Method Signature:  
  
**Boolean InParty(System.Object)**  
  
Description:  
  
**Return the true if the given serial/alias is in party with you.**  
  
Example:  
  
```python  
if InParty("friend"):  
```  
  
### InRange  
  
Method Signature:  
  
**Boolean InRange(System.Object, Int32)**  
  
Description:  
  
**Check for range between your character and another mobile or an item**  
  
Example:  
  
```python  
if InRange("enemy", 10):  
```  
  
### Int  
  
Method Signature:  
  
**Int32 Int()**  
  
Description:  
  
**Returns the intelligence of the player**  
  
Example:  
  
```python  
if Str() < 100:  
```  
  
### Invulnerable  
  
Method Signature:  
  
**Boolean Invulnerable(System.Object)**  
  
Description:  
  
**Returns true if the mobile's notoriety is Invulnerable**  
  
Example:  
  
```python  
if Criminal("mount"):  
```  
  
### Luck  
  
Method Signature:  
  
**Int32 Luck()**  
  
Description:  
  
**Returns the luck value as per status bar data.**  
  
Example:  
  
```python  
if Luck() < 800:  
```  
  
### Mana  
  
Method Signature:  
  
**Int32 Mana(System.Object)**  
  
Description:  
  
**Returns the given mobiles mana, if parameter is null, then returns the value from the player (parameter can be serial or alias).**  
  
Example:  
  
```python  
if Mana("self") < 25:  
```  
  
### MaxFollowers  
  
Method Signature:  
  
**Int32 MaxFollowers()**  
  
Description:  
  
**Returns the number of max followers as per status bar data.**  
  
Example:  
  
```python  
if Followers() == MaxFollowers():  
```  
  
### MaxHits  
  
Method Signature:  
  
**Int32 MaxHits(System.Object)**  
  
Description:  
  
**Returns the given mobiles max hitpoints, if parameter is null, then returns the value from the player (parameter can be serial or alias).**  
  
Example:  
  
```python  
hits = MaxHits("self")  
```  
  
### MaxMana  
  
Method Signature:  
  
**Int32 MaxMana(System.Object)**  
  
Description:  
  
**Returns the given mobiles max mana, if parameter is null, then returns the value from the player (parameter can be serial or alias).**  
  
Example:  
  
```python  
mana = MaxMana("self")  
```  
  
### MaxStam  
  
Method Signature:  
  
**Int32 MaxStam(System.Object)**  
  
Description:  
  
**Returns the given mobiles max stamina, if parameter is null, then returns the value from the player (parameter can be serial or alias).**  
  
Example:  
  
```python  
stam = MaxStam("self")  
```  
  
### MaxWeight  
  
Method Signature:  
  
**Int32 MaxWeight()**  
  
Description:  
  
**Returns the max weight as per status bar data.**  
  
Example:  
  
```python  
if MaxWeight() < 300:  
```  
  
### Mounted  
  
Method Signature:  
  
**Boolean Mounted(System.Object)**  
  
Description:  
  
**Returns true if the specified mobile is mounted.**  
  
Example:  
  
```python  
if Mounted("self"):  
```  
  
### MoveItem  
  
Method Signature:  
  
**Void MoveItem(System.Object, System.Object, Int32, Int32, Int32)**  
  
Description:  
  
**Move item to container (parameters can be serials or aliases).**  
  
Example:  
  
```python  
MoveItem("source", "destination")  
```  
  
### MoveItemOffset  
  
Method Signature:  
  
**Void MoveItemOffset(System.Object, Int32, Int32, Int32, Int32)**  
  
Description:  
  
**Move the given serial/alias to the specified x,y,z offset of the player, no amount specified or -1 will move the full stack.**  
  
Example:  
  
```python  
MoveItemOffset("trashitem", 0, 1, 0, -1")  
```  
  
### MoveType  
  
Method Signature:  
  
**Void MoveType(Int32, System.Object, System.Object, Int32, Int32, Int32, Int32, Int32)**  
  
Description:  
  
**Move a type from source to destintion.**  
  
Example:  
  
```python  
#To move a type to another container...

MoveType(0x170f, "backpack", "bank")

#Destination can be the ground by specifying destination container to -1 and specifying the coordinates...

MoveType(0x170f, "backpack", -1, 1928, 2526, 0)

#Optional parameters exist for Hue and Amount, to move 10 maximum with the a Hue of 50...
MoveType(0x170f, "backpack", "bank", -1, -1, 0, 50, 10)  
```  
  
### MoveTypeOffset  
  
Method Signature:  
  
**Boolean MoveTypeOffset(Int32, System.Object, Int32, Int32, Int32, Int32)**  
  
Description:  
  
**Move the given type from the specified source container to the specified x,y,z offset of the player, no amount specified or -1 will move the full stack.**  
  
Example:  
  
```python  
MoveTypeOffset(0xf0e, "backpack", 0, 1, 0, -1)  
```  
  
### Murderer  
  
Method Signature:  
  
**Boolean Murderer(System.Object)**  
  
Description:  
  
**Returns true if the mobile's notoriety is Murderer**  
  
Example:  
  
```python  
if Criminal("mount"):  
```  
  
### Name  
  
Method Signature:  
  
**System.String Name(System.Object)**  
  
Description:  
  
**Return the name of the given mobile.**  
  
Example:  
  
```python  
if Name("self") == "Shmoo":  
```  
  
### Paralyzed  
  
Method Signature:  
  
**Boolean Paralyzed(System.Object)**  
  
Description:  
  
**Returns true if the specified mobile is frozen.**  
  
Example:  
  
```python  
if Paralyzed("self"):  
```  
  
### Poisoned  
  
Method Signature:  
  
**Boolean Poisoned(System.Object)**  
  
Description:  
  
**Returns true if the specified mobile is poisoned.**  
  
Example:  
  
```python  
if Poisoned("self"):  
```  
  
### RemoveFriend  
  
Method Signature:  
  
**Void RemoveFriend(System.Object)**  
  
Description:  
  
**Removes a mobile from the friends list, will display target cursor if no serial/alias supplied.**  
  
Example:  
  
```python  
RemoveFriend()  
```  
  
### SpecialMoveExists  
  
Method Signature:  
  
**Boolean SpecialMoveExists(System.String)**  
  
Description:  
  
**Check for a specific special move**  
  
Example:  
  
```python  
if SpecialMoveExists("Death Strike"):  
```  
  
### Stam  
  
Method Signature:  
  
**Int32 Stam(System.Object)**  
  
Description:  
  
**Returns the given mobiles stamina, if parameter is null, then returns the value from the player (parameter can be serial or alias).**  
  
Example:  
  
```python  
if Stam("self") < 25:  
```  
  
### Str  
  
Method Signature:  
  
**Int32 Str()**  
  
Description:  
  
**Returns the strength of the player**  
  
Example:  
  
```python  
if Str() < 100:  
```  
  
### TithingPoints  
  
Method Signature:  
  
**Int32 TithingPoints()**  
  
Description:  
  
**Returns the current players' tithing points.**  
  
Example:  
  
```python  
if TithingPoints() < 1000:  
```  
  
### War  
  
Method Signature:  
  
**Boolean War(System.Object)**  
  
Description:  
  
**Checks whether a mobile is in war mode.**  
  
Example:  
  
```python  
if War("self"):  
```  
  
### Weight  
  
Method Signature:  
  
**Int32 Weight()**  
  
Description:  
  
**Returns the current weight as as per status bar data.**  
  
Example:  
  
```python  
if Weight() > 300:  
```  
  
### X  
  
Method Signature:  
  
**Int32 X(System.Object)**  
  
Description:  
  
**Returns X coordinate of given object (parameter can be serial or alias).**  
  
Example:  
  
```python  
x = X("self")  
```  
  
### Y  
  
Method Signature:  
  
**Int32 Y(System.Object)**  
  
Description:  
  
**Returns Y coordinate of given object (parameter can be serial or alias).**  
  
Example:  
  
```python  
y = Y("self")  
```  
  
### YellowHits  
  
Method Signature:  
  
**Boolean YellowHits(System.Object)**  
  
Description:  
  
**Returns true if the specified mobile is yellowhits.**  
  
Example:  
  
```python  
if YellowHits("self"):  
```  
  
### Z  
  
Method Signature:  
  
**Int32 Z(System.Object)**  
  
Description:  
  
**Returns Z coordinate of given object (parameter can be serial or alias).**  
  
Example:  
  
```python  
y = Y("self")  
```  
  



## Gumps  
### CloseGump  
  
Method Signature:  
  
**Void CloseGump(Int32)**  
  
Description:  
  
**Close a specified gump serial**  
  
Example:  
  
```python  
CloseGump(0x454ddef)  
```  
  
### GumpExists  
  
Method Signature:  
  
**Boolean GumpExists(UInt32)**  
  
Description:  
  
**Checks if a gump id exists or not.**  
  
Example:  
  
```python  
if GumpExists(0xff):  
```  
  
### InGump  
  
Method Signature:  
  
**Boolean InGump(UInt32, System.String)**  
  
Description:  
  
**Check for a text in gump.**  
  
Example:  
  
```python  
if InGump(0xf00f, "lethal darts"):  
```  
  
### ReplyGump  
  
Method Signature:  
  
**Void ReplyGump(UInt32, Int32)**  
  
Description:  
  
**Sends a button reply to server gump, parameters are gumpID and buttonID.**  
  
Example:  
  
```python  
ReplyGump(0xff, 0)  
```  
  
### WaitForGump  
  
Method Signature:  
  
**Boolean WaitForGump(UInt32, Int32)**  
  
Description:  
  
**Pauses until incoming gump packet is received, optional paramters of gump ID and timeout**  
  
Example:  
  
```python  
WaitForGump(0xff, 5000)  
```  
  



## Journal  
### ClearJournal  
  
Method Signature:  
  
**Void ClearJournal()**  
  
Description:  
  
**Clear all journal texts.**  
  
Example:  
  
```python  
ClearJournal()  
```  
  
### InJournal  
  
Method Signature:  
  
**Boolean InJournal(System.String, System.String, Int32)**  
  
Description:  
  
**Check for a text in journal, optional source name.**  
  
Example:  
  
```python  
if InJournal("town guards", "system"):  
```  
  
### WaitForJournal  
  
Method Signature:  
  
**Boolean WaitForJournal(System.String, Int32, System.String)**  
  
Description:  
  
**Wait the given timeout for the journal text to appear.**  
  
Example:  
  
```python  
if WaitForJournal("town guards", 5000, "system"):  
```  
  



## Lists  
### ClearList  
  
Method Signature:  
  
**Void ClearList(System.String)**  
  
Description:  
  
**Clear a list by name.**  
  
Example:  
  
```python  
ClearList("list")  
```  
  
### CreateList  
  
Method Signature:  
  
**Void CreateList(System.String)**  
  
Description:  
  
**Create list with given name, if list already exists, it is overwritten.**  
  
Example:  
  
```python  
CreateList("list")  
```  
  
### GetList  
  
Method Signature:  
  
**Int32[] GetList(System.String)**  
  
Description:  
  
**Returns array of all entries in the list, for use with for loop etc.**  
  
Example:  
  
```python  
GetList("list")  
```  
  
### InList  
  
Method Signature:  
  
**Boolean InList(System.String, Int32)**  
  
Description:  
  
**Checks whether a list contains a given element.**  
  
Example:  
  
```python  
if InList("shmoo", 1):  
```  
  
### List  
  
Method Signature:  
  
**Int32 List(System.String)**  
  
Description:  
  
**Returns the number of entries in the list.**  
  
Example:  
  
```python  
if List("list") < 5:  
```  
  
### ListExists  
  
Method Signature:  
  
**Boolean ListExists(System.String)**  
  
Description:  
  
**Returns true if list exist, or false if not.**  
  
Example:  
  
```python  
if ListExists("list"):  
```  
  
### PushList  
  
Method Signature:  
  
**Void PushList(System.String, Int32)**  
  
Description:  
  
**Pushes a value to the end of the list, will create list if it doesn't exist.**  
  
Example:  
  
```python  
PushList("list", 1)  
```  
  
### RemoveList  
  
Method Signature:  
  
**Void RemoveList(System.String)**  
  
Description:  
  
**Removes the list with the given name.**  
  
Example:  
  
```python  
RemoveList("list")  
```  
  



## Macros  
### PlayMacro  
  
Method Signature:  
  
**Void PlayMacro(System.String)**  
  
Description:  
  
**Plays the given macro name.**  
  
Example:  
  
```python  
PlayMacro("beep")  
```  
  
### Replay  
  
Method Signature:  
  
**Void Replay()**  
  
Description:  
  
**Replay the current macro**  
  
Example:  
  
```python  
Replay()  
```  
  
### Stop  
  
Method Signature:  
  
**Void Stop()**  
  
Description:  
  
**Stops the current macro.**  
  
Example:  
  
```python  
Stop()  
```  
  



## Main  
### Hotkeys  
  
Method Signature:  
  
**Void Hotkeys()**  
  
Description:  
  
**Enable and disable hotkeys.**  
  
Example:  
  
```python  
Hotkeys()  
```  
  
### Info  
  
Method Signature:  
  
**Void Info(System.Object)**  
  
Description:  
  
**Show object inspector for supplied serial / alias, will prompt for target if no parameter given.**  
  
Example:  
  
```python  
Info("self")  
```  
  
### InvokeVirtue  
  
Method Signature:  
  
**Void InvokeVirtue(System.String)**  
  
Description:  
  
**Use a virtue by name.**  
  
Example:  
  
```python  
InvokeVirtue("Honor")  
```  
  
### MessageBox  
  
Method Signature:  
  
**Void MessageBox(System.String, System.String)**  
  
Description:  
  
**Show a simple message box with a custom title and body.**  
  
Example:  
  
```python  
MessageBox("title", "message")  
```  
  
### Pause  
  
Method Signature:  
  
**Void Pause(Int32)**  
  
Description:  
  
**Pauses execution for the given amount in milliseconds.**  
  
Example:  
  
```python  
Pause(1000)  
```  
  
### Playing  
  
Method Signature:  
  
**Boolean Playing(System.String)**  
  
Description:  
  
**Returns true if there is a macro, use in background macros.**  
  
Example:  
  
```python  
if Playing():  
```  
  
### Playing  
  
Method Signature:  
  
**Boolean Playing()**  
  
Description:  
  
**Returns true if there is a macro, use in background macros.**  
  
Example:  
  
```python  
if Playing():  
```  
  
### PlaySound  
  
Method Signature:  
  
**Void PlaySound(System.Object)**  
  
Description:  
  
**Play sound by id or system .wav file.**  
  
Example:  
  
```python  
PlaySound("Bike Horn.wav")  
```  
  
### Resync  
  
Method Signature:  
  
**Void Resync()**  
  
Description:  
  
**Sends Resync request to server.**  
  
Example:  
  
```python  
Resync()  
```  
  
### SetQuietMode  
  
Method Signature:  
  
**Void SetQuietMode(Boolean)**  
  
Description:  
  
**Set quiet mode True/False, True reduces the number of messages macro commands emit.**  
  
Example:  
  
```python  
SetQuietMode(True)  
```  
  
### SysMessage  
  
Method Signature:  
  
**Void SysMessage(System.String, Int32)**  
  
Description:  
  
**Send a text message.**  
  
Example:  
  
```python  
# default hue
SysMessage("Hello")
# specifying hue
SysMessage("Hello", 35)  
```  
  
### WarMode  
  
Method Signature:  
  
**Void WarMode(System.String)**  
  
Description:  
  
**Sets war mode status, parameter on, off, or toggle, defaults to toggle if no parameter given.**  
  
Example:  
  
```python  
WarMode("on")  
```  
  



## Messages  
### AllyMsg  
  
Method Signature:  
  
**Void AllyMsg(System.String)**  
  
Description:  
  
**Sends given message to alliance chat.**  
  
Example:  
  
```python  
AllyMsg("alert")  
```  
  
### CancelPrompt  
  
Method Signature:  
  
**Void CancelPrompt()**  
  
Description:  
  
**Cancels the current prompt.**  
  
Example:  
  
```python  
CancelPrompt()  
```  
  
### ChatMsg  
  
Method Signature:  
  
**Void ChatMsg(System.String)**  
  
Description:  
  
**Sends a chat message.**  
  
Example:  
  
```python  
ChatMsg("Mary had a little lamb")  
```  
  
### EmoteMsg  
  
Method Signature:  
  
**Void EmoteMsg(System.String)**  
  
Description:  
  
**Emotes the given message**  
  
Example:  
  
```python  
EmoteMsg("hi")  
```  
  
### GuildMsg  
  
Method Signature:  
  
**Void GuildMsg(System.String)**  
  
Description:  
  
**Sends given message to guild chat.**  
  
Example:  
  
```python  
GuildMsg("alert")  
```  
  
### HeadMsg  
  
Method Signature:  
  
**Void HeadMsg(System.String, System.Object, Int32)**  
  
Description:  
  
**Displays overhead message above given mobile / item.**  
  
Example:  
  
```python  
HeadMsg("hi", "backpack")  
```  
  
### Msg  
  
Method Signature:  
  
**Void Msg(System.String, Int32)**  
  
Description:  
  
**Speaks the given message, Optional hue**  
  
Example:  
  
```python  
Msg("hi")  
```  
  
### PartyMsg  
  
Method Signature:  
  
**Void PartyMsg(System.String)**  
  
Description:  
  
**Sends given message to party chat.**  
  
Example:  
  
```python  
PartyMsg("alert")  
```  
  
### PromptMsg  
  
Method Signature:  
  
**Void PromptMsg(System.String)**  
  
Description:  
  
**Sends the specified message as a prompt response**  
  
Example:  
  
```python  
PromptMsg("hello")  
```  
  
### WaitForPrompt  
  
Method Signature:  
  
**Boolean WaitForPrompt(Int32)**  
  
Description:  
  
**Wait the specified timeout for a prompt packet to be received**  
  
Example:  
  
```python  
WaitForPrompt(5000)  
```  
  
### WhisperMsg  
  
Method Signature:  
  
**Void WhisperMsg(System.String)**  
  
Description:  
  
**Whispers the given message**  
  
Example:  
  
```python  
WhisperMsg("hi")  
```  
  
### YellMsg  
  
Method Signature:  
  
**Void YellMsg(System.String)**  
  
Description:  
  
**Yells the given message**  
  
Example:  
  
```python  
YellMsg("hi")  
```  
  



## Movement  
### Run  
  
Method Signature:  
  
**Boolean Run(System.String)**  
  
Description:  
  
**Run in the given direction.**  
  
Example:  
  
```python  
Run("east")  
```  
  
### SetForceWalk  
  
Method Signature:  
  
**Void SetForceWalk(Boolean)**  
  
Description:  
  
**Set force walk, True or False**  
  
Example:  
  
```python  
SetForceWalk(True)  
```  
  
### ToggleForceWalk  
  
Method Signature:  
  
**Void ToggleForceWalk()**  
  
Description:  
  
**Toggle Force Walk**  
  
Example:  
  
```python  
ToggleForceWalk()  
```  
  
### Turn  
  
Method Signature:  
  
**Void Turn(System.String)**  
  
Description:  
  
**Turn in the given direction.**  
  
Example:  
  
```python  
Turn("east")  
```  
  
### Walk  
  
Method Signature:  
  
**Boolean Walk(System.String)**  
  
Description:  
  
**Walk in the given direction.**  
  
Example:  
  
```python  
Walk("east")  
```  
  



## Properties  
### Property  
  
Method Signature:  
  
**Boolean Property(System.Object, System.String)**  
  
Description:  
  
**Returns true if the given text appears in the items item properties.**  
  
Example:  
  
```python  
if Property("item", "Defense Chance Increase")  
```  
  
### PropertyValue  
  
Method Signature:  
  
**T PropertyValue[T](System.Object, System.String, Int32)**  
  
Description:  
  
**Returns the argument value of the given property name. Optional argument index.**  
  
Example:  
  
```python  
val = PropertyValue[int]("backpack", "Contents")  
```  
  
### WaitForProperties  
  
Method Signature:  
  
**Boolean WaitForProperties(System.Object, Int32)**  
  
Description:  
  
**Wait for item properties to be received for specified item.**  
  
Example:  
  
```python  
WaitForProperties("backpack", 5000)  
```  
  



## Skills  
### SetSkill  
  
Method Signature:  
  
**Void SetSkill(System.String, System.String)**  
  
Description:  
  
**Sets the lock state of the given skill, up, down or locked.**  
  
Example:  
  
```python  
SetSkill("hiding", "locked")  
```  
  
### Skill  
  
Method Signature:  
  
**Double Skill(System.String)**  
  
Description:  
  
**Returns the base value of the given skill name.**  
  
Example:  
  
```python  
if Skill("hiding") < 100:  
```  
  
### SkillState  
  
Method Signature:  
  
**System.String SkillState(System.String)**  
  
Description:  
  
**Returns the lock status of the given skill, up, down, or locked.**  
  
Example:  
  
```python  
if SkillState("hiding') == "locked":  
```  
  
### UseSkill  
  
Method Signature:  
  
**Void UseSkill(System.String)**  
  
Description:  
  
**Invokes the given skill name.**  
  
Example:  
  
```python  
UseSkill("Hiding")  
```  
  



## Spells  
### Cast  
  
Method Signature:  
  
**Void Cast(System.String)**  
  
Description:  
  
**Cast the given named spell and automatically target given object.**  
  
Example:  
  
```python  
Cast("Recall", "runebook")  
```  
  
### Cast  
  
Method Signature:  
  
**Boolean Cast(System.String, System.Object)**  
  
Description:  
  
**Cast the given named spell and automatically target given object.**  
  
Example:  
  
```python  
Cast("Recall", "runebook")  
```  
  



## Target  
### CancelTarget  
  
Method Signature:  
  
**Void CancelTarget()**  
  
Description:  
  
**Cancel an existing cursor/target.**  
  
Example:  
  
```python  
CancelTarget()  
```  
  
### ClearTargetQueue  
  
Method Signature:  
  
**Void ClearTargetQueue()**  
  
Description:  
  
**Clears the target queue when queue last target/target self is enabled.**  
  
Example:  
  
```python  
ClearTargetQueue()  
```  
  
### GetEnemy  
  
Method Signature:  
  
**Boolean GetEnemy(System.Collections.Generic.IEnumerable`1[System.String], System.String, System.String, System.String)**  
  
Description:  
  
**Get mobile and set enemy alias.**  
  
Example:  
  
```python  
GetEnemy(["Murderer"])  
```  
  
### GetFriend  
  
Method Signature:  
  
**Boolean GetFriend(System.Collections.Generic.IEnumerable`1[System.String], System.String, System.String, System.String)**  
  
Description:  
  
**Get mobile and set friend alias.**  
  
Example:  
  
```python  
GetFriend(["Murderer"])  
```  
  
### GetFriendListOnly  
  
Method Signature:  
  
**Boolean GetFriendListOnly(System.String, System.String, System.String)**  
  
Description:  
  
**Get friend that only exists in the friends list, parameter distance 'Closest'/'Nearest'/'Next'**  
  
Example:  
  
```python  
GetFriendListOnly(["Closest"])  
```  
  
### SetEnemy  
  
Method Signature:  
  
**Void SetEnemy(System.Object)**  
  
Description:  
  
**Sets the enemy to the given serial/alias.**  
  
Example:  
  
```python  
SetEnemy("mount")  
```  
  
### SetFriend  
  
Method Signature:  
  
**Void SetFriend(System.Object)**  
  
Description:  
  
**Sets the friend to the given serial/alias.**  
  
Example:  
  
```python  
SetFriend("mount")  
```  
  
### SetLastTarget  
  
Method Signature:  
  
**Void SetLastTarget(System.Object)**  
  
Description:  
  
**Sets the last target to the given serial/alias.**  
  
Example:  
  
```python  
SetLastTarget("mount")  
```  
  
### Target  
  
Method Signature:  
  
**Void Target(System.Object, Boolean, Boolean)**  
  
Description:  
  
**Targets the given object (parameter can be serial or alias).**  
  
Example:  
  
```python  
Target("self")  
```  
  
### TargetExists  
  
Method Signature:  
  
**Boolean TargetExists(System.String)**  
  
Description:  
  
**Returns true if a target cursor is displayed and the notoriety matches the supplied value, defaults to 'Any', options are 'Any', 'Beneficial', 'Harmful' or 'Neutral'**  
  
Example:  
  
```python  
if TargetExists("Harmful"):  
```  
  
### TargetGround  
  
Method Signature:  
  
**Void TargetGround(System.Object, Int32, Int32)**  
  
Description:  
  
**Target the specified type on the ground, optional parameters for hue and distance.**  
  
Example:  
  
```python  
TargetGround(0x190, -1, 10)  
```  
  
### TargetTileRelative  
  
Method Signature:  
  
**Void TargetTileRelative(System.Object, Int32, Boolean)**  
  
Description:  
  
**Target tile the given distance relative to the specified alias/serial, optional boolean for reverse mode.**  
  
Example:  
  
```python  
TargetTileRelative("self", 1, False)  
```  
  
### TargetType  
  
Method Signature:  
  
**Void TargetType(System.Object, Int32, Int32)**  
  
Description:  
  
**Use specified type in player backpack, optional parameters for hue and search level.**  
  
Example:  
  
```python  
UseType(0xff, 0, 3)  
```  
  
### WaitForTarget  
  
Method Signature:  
  
**Boolean WaitForTarget(Int32)**  
  
Description:  
  
**Wait for target packet from server, optional timeout parameter (default 5000 milliseconds).**  
  
Example:  
  
```python  
WaitForTarget(5000)  
```  
  
### WaitForTargetOrFizzle  
  
Method Signature:  
  
**Boolean WaitForTargetOrFizzle(Int32)**  
  
Description:  
  
**Waits the specified timeout for target cursor whilst returning false if the spell is fizzled / uncastable beforehand.**  
  
Example:  
  
```python  
WaitForTargetOrFizzle(5000)  
```  
  
### WaitingForTarget  
  
Method Signature:  
  
**Boolean WaitingForTarget()**  
  
Description:  
  
**Returns true whenever the core is internally waiting for a server target**  
  
Example:  
  
```python  
if WaitingForTarget():  
```  
  



## Timers  
### CreateTimer  
  
Method Signature:  
  
**Void CreateTimer(System.String)**  
  
Description:  
  
**Create a new named timer.**  
  
Example:  
  
```python  
CreateTimer("shmoo")  
```  
  
### RemoveTimer  
  
Method Signature:  
  
**Void RemoveTimer(System.String)**  
  
Description:  
  
**Removes the named timer.**  
  
Example:  
  
```python  
RemoveTimer("shmoo")  
```  
  
### SetTimer  
  
Method Signature:  
  
**Void SetTimer(System.String, Int32)**  
  
Description:  
  
**Set a timer value and create in case it does not exist.**  
  
Example:  
  
```python  
SetTimer("shmoo", 0)  
```  
  
### Timer  
  
Method Signature:  
  
**Int64 Timer(System.String)**  
  
Description:  
  
**Check for a named timer value.**  
  
Example:  
  
```python  
if Timer("shmoo") > 10000:  
```  
  
### TimerExists  
  
Method Signature:  
  
**Boolean TimerExists(System.String)**  
  
Description:  
  
**Returns true if the timer exists.**  
  
Example:  
  
```python  
if TimerExists("shmoo"):  
```  
  
### TimerMsg  
  
Method Signature:  
  
**Void TimerMsg(System.String)**  
  
Description:  
  
**Outputs the elapsed timer value as a SystemMessage**  
  
Example:  
  
```python  
TimerMsg("shmoo")  
```  
  



