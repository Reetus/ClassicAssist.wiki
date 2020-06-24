# Lista Comandi per gli Script di ClassicAssist  
Generato il 24/06/2020 10:25:36  
Versione: 0.2.118.188  
Tradotto da riin4  
  
## Target  
### CancelTarget  
  
Sintassi del comando:  
  
**Void CancelTarget()**  
  
Descrizione:  
  
**Cancella il Target aperto corrente**  
  
Esempio:  
  
```python  
CancelTarget()  
```  
  
### ClearTargetQueue  
  
Sintassi del comando:  
  
**Void ClearTargetQueue()**  
  
Descrizione:  
  
**Pulisti la Coda Target quando la Coda Target è abilitata**  
  
Esempio:  
  
```python  
ClearTargetQueue()  
```  
  
### GetEnemy  
  
Sintassi del comando:  
  
**Boolean GetEnemy(System.Collections.Generic.IEnumerable`1[System.String], System.String, System.String, System.String)**  
  
#### Parameters  
* notorieties:  . See Also: [TargetNotoriety](#TargetNotoriety)  
* bodytype:  . (Optional) See Also: [TargetBodyType](#TargetBodyType)  
* distance:  . (Optional) See Also: [TargetDistance](#TargetDistance)  
* infliction:  . (Optional) See Also: [TargetInfliction](#TargetInfliction)  
  
Descrizione:  
  
**Acquisisci un mobile e impostalo come Enemy**  
  
Esempio:  
  
```python  
#get murderer
GetEnemy(['Murderer'])
#get closest murderer, any body type
GetEnemy(['Murderer'], 'Any', 'Closest')
#get next any notoriety, humanoid or transformation - unmounted
GetEnemy(['Any'], 'Both', 'Next', 'Unmounted')  
```  
  
### GetFriend  
  
Sintassi del comando:  
  
**Boolean GetFriend(System.Collections.Generic.IEnumerable`1[System.String], System.String, System.String, System.String)**  
  
#### Parameters  
* notorieties:  . See Also: [TargetNotoriety](#TargetNotoriety)  
* bodytype:  . (Optional) See Also: [TargetBodyType](#TargetBodyType)  
* distance:  . (Optional) See Also: [TargetDistance](#TargetDistance)  
* infliction:  . (Optional) See Also: [TargetInfliction](#TargetInfliction)  
  
Descrizione:  
  
**Acquisisci un mobile e impostalo come Friend**  
  
Esempio:  
  
```python  
GetFriend(["Murderer"])  
```  
  
### GetFriendListOnly  
  
Sintassi del comando:  
  
**Boolean GetFriendListOnly(System.String, System.String, System.String)**  
  
#### Parameters  
* distance:  . (Optional) See Also: [TargetDistance](#TargetDistance)  
* targetinfliction:  . (Optional) See Also: [TargetInfliction](#TargetInfliction)  
* bodytype:  . (Optional) See Also: [TargetBodyType](#TargetBodyType)  
  
Descrizione:  
  
**Acquisisci un Friend che è presente nella solo nella FriendList, parametri di distanza: 'Closest'/'Nearest'/'Next'**  
  
Esempio:  
  
```python  
GetFriendListOnly("Closest")  
```  
  
### SetEnemy  
  
Sintassi del comando:  
  
**Void SetEnemy(System.Object)**  
  
#### Parameters  
* obj: An entity serial in integer or hex format, or an alias string such as "self".  
  
Descrizione:  
  
**Imposta come Enemy un Serial o un Alias**  
  
Esempio:  
  
```python  
SetEnemy("mount")  
```  
  
### SetFriend  
  
Sintassi del comando:  
  
**Void SetFriend(System.Object)**  
  
#### Parameters  
* obj: An entity serial in integer or hex format, or an alias string such as "self".  
  
Descrizione:  
  
**Imposta come Friend un Serial o un Alias**  
  
Esempio:  
  
```python  
SetFriend("mount")  
```  
  
### SetLastTarget  
  
Sintassi del comando:  
  
**Void SetLastTarget(System.Object)**  
  
#### Parameters  
* obj: An entity serial in integer or hex format, or an alias string such as "self".  
  
Descrizione:  
  
**Imposta come Last Target un Serial o un Alias**  
  
Esempio:  
  
```python  
SetLastTarget("mount")  
```  
  
### Target  
  
Sintassi del comando:  
  
**Void Target(System.Object, Boolean, Boolean)**  
  
#### Parameters  
* obj: An entity serial in integer or hex format, or an alias string such as "self".  
* checkrange: Not specified - See description for usage. (Optional)  
* usequeue: Not specified - See description for usage. (Optional)  
  
Descrizione:  
  
**Targetta un oggetto/mobile (seriale o alias)**  
  
Esempio:  
  
```python  
Target("self")  
```  
  
### TargetByResource  
  
Sintassi del comando:  
  
**Void TargetByResource(System.Object, System.String)**  
  
#### Parameters  
* toolobj: An entity serial in integer or hex format, or an alias string such as "self".  
* resourcetype: String value - See description for usage. See Also: [TargetResourceType](#TargetResourceType)  
  
Descrizione:  
  
**Uses tool and targets specified resource type (Requires server support (OSI / ServUO))**  
  
Esempio:  
  
```python  
TargetByResource('pickaxe', 'Ore')  
```  
  
### TargetExists  
  
Sintassi del comando:  
  
**Boolean TargetExists(System.String)**  
  
#### Parameters  
* targetexiststype: Target type - "harmful", "beneficial", or "neutral". (Optional) See Also: [TargetExistsType](#TargetExistsType)  
  
Descrizione:  
  
**Risulta se il Target è aperto. E' possibile specificare il tipo di target, se 'Any', 'Beneficial', 'Harmful' o 'Neutral'**  
  
Esempio:  
  
```python  
if TargetExists("Harmful"):  
```  
  
### TargetGround  
  
Sintassi del comando:  
  
**Void TargetGround(System.Object, Int32, Int32)**  
  
#### Parameters  
* obj: An entity serial in integer or hex format, or an alias string such as "self".  
* hue: Item Hue or -1 for any. (Optional)  
* range: Range, ie 10. (Optional)  
  
Descrizione:  
  
**Targetta un seriale grafico in schermata, parametri opzionali per colore e distanza**  
  
Esempio:  
  
```python  
TargetGround(0x190, -1, 10)  
```  
  
### TargetTileOffset  
  
Sintassi del comando:  
  
**Void TargetTileOffset(Int32, Int32, Int32, Int32)**  
  
#### Parameters  
* xoffset: X Coordinate offset.  
* yoffset: Y Coordinate offset.  
* zoffset: Y Coordinate offset.  
* itemid: ItemID / Graphic such as  0x3db. (Optional)  
  
Descrizione:  
  
**Targets the tile at the given offsets relative to the player**  
  
Esempio:  
  
```python  
#Targets the tile at the current Y coordinate + 1
TargetTileOffset(0, 1, 0)  
```  
  
### TargetTileRelative  
  
Sintassi del comando:  
  
**Void TargetTileRelative(System.Object, Int32, Boolean, Int32)**  
  
#### Parameters  
* obj: An entity serial in integer or hex format, or an alias string such as "self".  
* distance: Integer value - See description for usage.  
* reverse: True/False value, see description for usage. (Optional)  
* itemid: ItemID / Graphic such as  0x3db. (Optional)  
  
Descrizione:  
  
**Targetta un tile ad una distanza desiderata, relativa ad un alias o seriale. Boolean opzionale per modalità inversa.**  
  
Esempio:  
  
```python  
TargetTileRelative("self", 1, False)  
```  
  
### TargetType  
  
Sintassi del comando:  
  
**Void TargetType(System.Object, Int32, Int32)**  
  
#### Parameters  
* obj: An entity serial in integer or hex format, or an alias string such as "self".  
* hue: Item Hue or -1 for any. (Optional)  
* range: Range, ie 10. (Optional)  
  
Descrizione:  
  
**Usa un seriale grafico dallo zaino. Parametri opzionali per colore e livello**  
  
Esempio:  
  
```python  
TargetType(0xff, 0, 3)  
```  
  
### TargetXYZ  
  
Sintassi del comando:  
  
**Void TargetXYZ(Int32, Int32, Int32, Int32)**  
  
#### Parameters  
* x: X Coordinate.  
* y: Y Coordinate.  
* z: Z Coordinate.  
* itemid: ItemID / Graphic such as  0x3db. (Optional)  
  
Descrizione:  
  
**Targets the ground at the given coordinates.**  
  
Esempio:  
  
```python  
TargetXYZ(1000, 1000, 0)  
```  
  
### WaitForTarget  
  
Sintassi del comando:  
  
**Boolean WaitForTarget(Int32)**  
  
#### Parameters  
* timeout: Timeout specified in milliseconds. (Optional)  
  
Descrizione:  
  
**Attendi finche un Target aperto è disponibile (se non specificato, è a 5000)**  
  
Esempio:  
  
```python  
WaitForTarget(5000)  
```  
  
### WaitForTargetOrFizzle  
  
Sintassi del comando:  
  
**Boolean WaitForTargetOrFizzle(Int32)**  
  
#### Parameters  
* timeout: Timeout specified in milliseconds.  
  
Descrizione:  
  
**Attende un ammontare di tempo specifico che il Target si apra, interrompendo l'attesa in caso di flizz / impossibilità di cast.**  
  
Esempio:  
  
```python  
WaitForTargetOrFizzle(5000)  
```  
  
### WaitingForTarget  
  
Sintassi del comando:  
  
**Boolean WaitingForTarget()**  
  
Descrizione:  
  
**Risulta se stai aspettando che un Target aperto è disponibile**  
  
Esempio:  
  
```python  
if WaitingForTarget():  
```  
  



## Types  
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
  
