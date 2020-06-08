# Lista Comandi per gli Script di ClassicAssist  
Generato il 08/06/2020 06:01:28  
Versione: 0.2.102.172  
Tradotto da riin4  
  
## Abilità  
### ClearAbility  
  
Sintassi del comando:  
  
**Void ClearAbility()**  
  
Descrizione:  
  
**Disabilita Weapon Ability**  
  
Esempio:  
  
```python  
ClearAbility()  
```  
  
### Fly  
  
Sintassi del comando:  
  
**Void Fly()**  
  
Descrizione:  
  
**Gargoyle vola se non sta già volando**  
  
Esempio:  
  
```python  
Fly()  
```  
  
### Flying  
  
Sintassi del comando:  
  
**Boolean Flying(System.Object)**  
  
#### Parameters  
* obj: An entity serial in integer or hex format, or an alias string such as "self".  
  
Descrizione:  
  
**Se stai volando**  
  
Esempio:  
  
```python  
if Flying("self"):  
```  
  
### Land  
  
Sintassi del comando:  
  
**Void Land()**  
  
Descrizione:  
  
**Gargoyle smette di volare se sta volando**  
  
Esempio:  
  
```python  
Land()  
```  
  
### SetAbility  
  
Sintassi del comando:  
  
**Void SetAbility(System.String, System.String)**  
  
#### Parameters  
* ability: The name of the ability, "primary", "secondary", "stun" or "disarm".  
* onoff: "on" or "off". (Optional)  
  
Descrizione:  
  
**Attiva Weapon Ability Primaria/Secondaria**  
  
Esempio:  
  
```python  
SetAbility("primary")  
```  
  



## Agenti  
### Counter  
  
Sintassi del comando:  
  
**Int32 Counter(System.String)**  
  
#### Parameters  
* name: Agent entry name.  
  
Descrizione:  
  
**Conta il numero di oggetti di uno specifico Agente Contatore**  
  
Esempio:  
  
```python  
Counter("bm")  
```  
  
### Dress  
  
Sintassi del comando:  
  
**Void Dress(System.String)**  
  
#### Parameters  
* name: Agent entry name. (Optional)  
  
Descrizione:  
  
**Vesti tutti gli oggetti presenti in un Agente di Dress**  
  
Esempio:  
  
```python  
Dress("Dress-1")  
```  
  
### DressConfig  
  
Sintassi del comando:  
  
**Void DressConfig()**  
  
Descrizione:  
  
**Aggiunge tutti gli elementi equipaggiati a un elenco temporaneo che non è persistito alla chiusura del client**  
  
Esempio:  
  
```python  
DressConfig()  
```  
  
### Dressing  
  
Sintassi del comando:  
  
**Boolean Dressing()**  
  
Descrizione:  
  
**Risulta se un Agente di Dress sta correntemente vestendo o svestendo qualcosa**  
  
Esempio:  
  
```python  
if Dressing():  
```  
  
### Organizer  
  
Sintassi del comando:  
  
**Void Organizer(System.String, System.Object, System.Object)**  
  
#### Parameters  
* name: Agent entry name.  
* sourcecontainer: An entity serial in integer or hex format, or an alias string such as "self". (Optional)  
* destinationcontainer: An entity serial in integer or hex format, or an alias string such as "self". (Optional)  
  
Descrizione:  
  
**Esegui un Agente Organizzatore**  
  
Esempio:  
  
```python  
Organize("Organizer-1")  
```  
  
### Organizing  
  
Sintassi del comando:  
  
**Boolean Organizing()**  
  
Descrizione:  
  
**Risulta se un Agente Organizzatore sta correntemente spostanto oggetti**  
  
Esempio:  
  
```python  
if Organizing():  
```  
  
### SetAutolootContainer  
  
Sintassi del comando:  
  
**Void SetAutolootContainer(System.Object)**  
  
#### Parameters  
* obj: An entity serial in integer or hex format, or an alias string such as "self".  
  
Descrizione:  
  
**Imposta il contenitore per l'Autoloot Agent, dove mettere gli oggetti lotati.**  
  
Esempio:  
  
```python  
SetAutolootContainer("backpack")  
```  
  
### Undress  
  
Sintassi del comando:  
  
**Void Undress(System.String)**  
  
#### Parameters  
* name: Agent entry name.  
  
Descrizione:  
  
**Svesti tutti gli oggetti presenti in un Agente di Dress**  
  
Esempio:  
  
```python  
Undress("Dress-1")  
```  
  



## Alias  
### FindAlias  
  
Sintassi del comando:  
  
**Boolean FindAlias(System.String)**  
  
#### Parameters  
* aliasname: Alias name.  
  
Descrizione:  
  
**Risulta se un dato alias puo' essere trovato sullo schermo**  
  
Esempio:  
  
```python  
if FindAlias("mount"):  
```  
  
### GetAlias  
  
Sintassi del comando:  
  
**Int32 GetAlias(System.String)**  
  
#### Parameters  
* aliasname: Alias name.  
  
Descrizione:  
  
**Aggancia l'alias desiderato**  
  
Esempio:  
  
```python  
GetAlias("mount")  
```  
  
### PromptAlias  
  
Sintassi del comando:  
  
**Int32 PromptAlias(System.String)**  
  
#### Parameters  
* aliasname: Alias name.  
  
Descrizione:  
  
**Richiedi con un cursore target nel gioco per creare/sostituire un alias**  
  
Esempio:  
  
```python  
PromptAlias("mount")  
```  
  
### SetAlias  
  
Sintassi del comando:  
  
**Void SetAlias(System.String, System.Object)**  
  
#### Parameters  
* aliasname: Alias name.  
* obj: An entity serial in integer or hex format, or an alias string such as "self".  
  
Descrizione:  
  
**Crea/sostituisci un alias con un seriale specifico**  
  
Esempio:  
  
```python  
SetAlias("mount", 0x40000001")  
```  
  
### SetMacroAlias  
  
Sintassi del comando:  
  
**Void SetMacroAlias(System.String, System.Object)**  
  
#### Parameters  
* aliasname: Alias name.  
* obj: An entity serial in integer or hex format, or an alias string such as "self".  
  
Descrizione:  
  
**Crea/sostituisci un alias con un seriale specifico, l'alias è valido solo per lo script corrente**  
  
Esempio:  
  
```python  
SetMacroAlias("mount", 0x40000001")  
```  
  
### UnsetAlias  
  
Sintassi del comando:  
  
**Void UnsetAlias(System.String)**  
  
#### Parameters  
* aliasname: Alias name.  
  
Descrizione:  
  
**Rimuovi un alias**  
  
Esempio:  
  
```python  
UnsetAlias("mount")  
```  
  



## Azioni  
### Attack  
  
Sintassi del comando:  
  
**Void Attack(System.Object)**  
  
#### Parameters  
* obj: An entity serial in integer or hex format, or an alias string such as "self".  
  
Descrizione:  
  
**Attacca (seriale o alias)**  
  
Esempio:  
  
```python  
Attack("last")  
```  
  
### BandageSelf  
  
Sintassi del comando:  
  
**Boolean BandageSelf()**  
  
Descrizione:  
  
**Applica le bende su di se'**  
  
Esempio:  
  
```python  
BandageSelf()  
```  
  
### ClearHands  
  
Sintassi del comando:  
  
**Void ClearHands(System.String)**  
  
#### Parameters  
* hand: Hand - "left", "right", or "both". (Optional)  
  
Descrizione:  
  
**Sposta nello zaino quello che si impugna (Left, Right, o Both)**  
  
Esempio:  
  
```python  
ClearHands("both")  
```  
  
### ClearUseOnce  
  
Sintassi del comando:  
  
**Void ClearUseOnce()**  
  
Descrizione:  
  
**Pulisci oggetti registrati nella lista UsaUnaVolta**  
  
Esempio:  
  
```python  
ClearUseOnce()  
```  
  
### ClickObject  
  
Sintassi del comando:  
  
**Void ClickObject(System.Object)**  
  
#### Parameters  
* obj: An entity serial in integer or hex format, or an alias string such as "self".  
  
Descrizione:  
  
**Clicca una volta su di un oggetto (seriale o alias)**  
  
Esempio:  
  
```python  
ClickObject("last")  
```  
  
### Contents  
  
Sintassi del comando:  
  
**Int32 Contents(System.Object)**  
  
#### Parameters  
* obj: An entity serial in integer or hex format, or an alias string such as "self".  
  
Descrizione:  
  
**Risulta se in un contenitore ci sono un Tot di oggetti (seriale o alias)**  
  
Esempio:  
  
```python  
if Contents("backpack") > 120:  
```  
  
### ContextMenu  
  
Sintassi del comando:  
  
**Void ContextMenu(System.Object, Int32)**  
  
#### Parameters  
* obj: An entity serial in integer or hex format, or an alias string such as "self".  
* entry: Context menu entry index number.  
  
Descrizione:  
  
**Seleziona un opzione in un menu contestuale**  
  
Esempio:  
  
```python  
ContextMenu(0x00aabbcc, 1)  
```  
  
### EquipItem  
  
Sintassi del comando:  
  
**Void EquipItem(System.Object, System.Object)**  
  
#### Parameters  
* obj: An entity serial in integer or hex format, or an alias string such as "self".  
* layer: String representing a layer, such as "OneHanded" or "Talisman" etc. See Also: [Layer](#Layer)  
  
Descrizione:  
  
**Dressa un oggetto specifico in un layer specifico. Usa il comando Ispeziona Oggetto per determinare il valore del layer**  
  
Esempio:  
  
```python  
EquipItem("axe", "TwoHanded")  
```  
  
### EquipLastWeapon  
  
Sintassi del comando:  
  
**Void EquipLastWeapon()**  
  
Descrizione:  
  
**Dressa l'arma che si aveva in mano precedentemente istantaneamente (probabilmente non supportato sui server pre-Aos)**  
  
Esempio:  
  
```python  
EquipLastWeapon()  
```  
  
### EquipType  
  
Sintassi del comando:  
  
**Void EquipType(Int32, System.Object)**  
  
#### Parameters  
* id: ItemID / Graphic such as  0x3db.  
* layer: String representing a layer, such as "OneHanded" or "Talisman" etc. See Also: [Layer](#Layer)  
  
Descrizione:  
  
**Dressa un Type specifico in un layer specifico. Usa il comando Ispeziona Oggetto per determinare il valore del layer**  
  
Esempio:  
  
```python  
EquipType(0xff, "TwoHanded")  
```  
  
### Feed  
  
Sintassi del comando:  
  
**Void Feed(System.Object, Int32, Int32, Int32)**  
  
#### Parameters  
* obj: An entity serial in integer or hex format, or an alias string such as "self".  
* graphic: ItemID / Graphic such as  0x3db.  
* amount: Integer representing an amount, ie 10. (Optional)  
* hue: Item Hue or -1 for any. (Optional)  
  
Descrizione:  
  
**Nutri (seriale o alias)**  
  
Esempio:  
  
```python  
Feed("mount", 0xff)  
```  
  
### FindLayer  
  
Sintassi del comando:  
  
**Boolean FindLayer(System.Object, System.Object)**  
  
#### Parameters  
* layer: String representing a layer, such as "OneHanded" or "Talisman" etc. See Also: [Layer](#Layer)  
* obj: An entity serial in integer or hex format, or an alias string such as "self". (Optional)  
  
Descrizione:  
  
**Risulta e aggiorna l'alias trovato se esiste un elemento nel layer specificato, opzione seriale / alias per il controllo da mobile.**  
  
Esempio:  
  
```python  
if FindLayer("OneHanded"):  
```  
  
### InRegion  
  
Sintassi del comando:  
  
**Boolean InRegion(System.String, System.Object)**  
  
#### Parameters  
* attribute: String value - See description for usage. See Also: [RegionAttributes](#RegionAttributes)  
* obj: An entity serial in integer or hex format, or an alias string such as "self".  
  
Descrizione:  
  
**Risulta se la zona del oggetto/mobile è in quella richiesta**  
  
Esempio:  
  
```python  
if InRegion("Guarded", "self")  
```  
  
### Ping  
  
Sintassi del comando:  
  
**Int64 Ping()**  
  
Descrizione:  
  
**Ping approssimato con il server. -1 in caso di fallimento.**  
  
Esempio:  
  
```python  
Ping()  
```  
  
### Rename  
  
Sintassi del comando:  
  
**Void Rename(System.Object, System.String)**  
  
#### Parameters  
* obj: An entity serial in integer or hex format, or an alias string such as "self".  
* name: String representing a name, ie "Snoopy".  
  
Descrizione:  
  
**Rinomina un alias rinominabile (tipo, un pet)**  
  
Esempio:  
  
```python  
Rename("mount", "Snoopy")  
```  
  
### ShowNames  
  
Sintassi del comando:  
  
**Void ShowNames(System.String)**  
  
#### Parameters  
* showtype: Show type - "mobiles" or "corpses". See Also: [ShowNamesType](#ShowNamesType)  
  
Descrizione:  
  
**Visualizza i nomi dei cadaveri e/o degli elementi mobili (mobiles, corpses)**  
  
Esempio:  
  
```python  
ShowNames("corpses")  
```  
  
### ToggleMounted  
  
Sintassi del comando:  
  
**Void ToggleMounted()**  
  
Descrizione:  
  
**Smonta se montato, o monta se smontato. Richiede di impostare la mount se non è gia presente un alias chiamato "mount"**  
  
Esempio:  
  
```python  
ToggleMounted()  
```  
  
### UseObject  
  
Sintassi del comando:  
  
**Void UseObject(System.Object, Boolean)**  
  
#### Parameters  
* obj: An entity serial in integer or hex format, or an alias string such as "self".  
* skipqueue: Not specified - See description for usage. (Optional)  
  
Descrizione:  
  
**Utilizza un oggetto (seriale o alias)**  
  
Esempio:  
  
```python  
UseObject("mount")  
```  
  
### UseOnce  
  
Sintassi del comando:  
  
**Boolean UseOnce(Int32, Int32)**  
  
#### Parameters  
* graphic: ItemID / Graphic such as  0x3db.  
* hue: Item Hue or -1 for any. (Optional)  
  
Descrizione:  
  
**Usa una singola volta un tipo specifico di oggetti (seriale grafico) dallo zaino**  
  
Esempio:  
  
```python  
UseOnce(0xff)  
```  
  
### UseType  
  
Sintassi del comando:  
  
**Void UseType(System.Object, Int32, System.Object)**  
  
#### Parameters  
* type: An entity serial in integer or hex format, or an alias string such as "self".  
* hue: Item Hue or -1 for any. (Optional)  
* container: An entity serial in integer or hex format, or an alias string such as "self". (Optional)  
  
Descrizione:  
  
**Usa un tipo specifico di oggetti (seriale grafico), parametri opzionali come contenitore e / o colore si possono scegliere (predefinito: zaino) (parametri possono essere seriali o alias).**  
  
Esempio:  
  
```python  
UseType(0xff)  
```  
  
### WaitForContents  
  
Sintassi del comando:  
  
**Boolean WaitForContents(System.Object, Int32)**  
  
#### Parameters  
* obj: An entity serial in integer or hex format, or an alias string such as "self".  
* timeout: Timeout specified in milliseconds. (Optional)  
  
Descrizione:  
  
**Attendere che il contenuto del contenitore per un determinato contenitore sia caricato correttamente**  
  
Esempio:  
  
```python  
WaitForContents("backpack", 5000)  
```  
  
### WaitForContext  
  
Sintassi del comando:  
  
**Boolean WaitForContext(System.Object, Int32, Int32)**  
  
#### Parameters  
* obj: An entity serial in integer or hex format, or an alias string such as "self".  
* entry: Context menu entry index number.  
* timeout: Timeout specified in milliseconds.  
  
Descrizione:  
  
**Attendere che il contenuto del del menu contestuale sia caricato correttamente**  
  
Esempio:  
  
```python  
WaitForContext(0x00aabbcc, 1, 5000)  
```  
  



## Elemento  
### AddFriend  
  
Sintassi del comando:  
  
**Void AddFriend(System.Object)**  
  
#### Parameters  
* obj: An entity serial in integer or hex format, or an alias string such as "self". (Optional)  
  
Descrizione:  
  
**Aggiunge un mobile all'elenco amici, verra richiesto un target se nessun seriale è inserito**  
  
Esempio:  
  
```python  
AddFriend()  
```  
  
### Ally  
  
Sintassi del comando:  
  
**Boolean Ally(System.Object)**  
  
#### Parameters  
* obj: An entity serial in integer or hex format, or an alias string such as "self".  
  
Descrizione:  
  
**Risulta se la notorietà del mobile è Ally**  
  
Esempio:  
  
```python  
if Criminal("mount"):  
```  
  
### BuffExists  
  
Sintassi del comando:  
  
**Boolean BuffExists(System.String)**  
  
#### Parameters  
* name: Buff name.  
  
Descrizione:  
  
**Risulta se un buff/debuff è presente**  
  
Esempio:  
  
```python  
if BuffExists("Blood Oath"):  
```  
  
### BuffTime  
  
Sintassi del comando:  
  
**Double BuffTime(System.String)**  
  
#### Parameters  
* name: Buff name.  
  
Descrizione:  
  
**Returns milliseconds remaining for given buff name, or 0 if expired/not enabled.**  
  
Esempio:  
  
```python  
if not BuffExists('Enemy Of One') or BuffTime('Enemy Of One') < 5000:
    Cast('Enemy Of One')
  
```  
  
### ClearIgnoreList  
  
Sintassi del comando:  
  
**Void ClearIgnoreList()**  
  
Descrizione:  
  
**Pulisci la IgnoreList**  
  
Esempio:  
  
```python  
ClearIgnoreList()  
```  
  
### CountType  
  
Sintassi del comando:  
  
**Int32 CountType(Int32, System.Object, Int32)**  
  
#### Parameters  
* graphic: ItemID / Graphic such as  0x3db.  
* source: An entity serial in integer or hex format, or an alias string such as "self". (Optional)  
* hue: Item Hue or -1 for any. (Optional)  
  
Descrizione:  
  
**Conta gli oggetti in un continer (seriale grafico)**  
  
Esempio:  
  
```python  
CountType(0xff, "backpack")  
```  
  
### CountTypeGround  
  
Sintassi del comando:  
  
**Int32 CountTypeGround(Int32, Int32, Int32)**  
  
#### Parameters  
* graphic: ItemID / Graphic such as  0x3db.  
* hue: Item Hue or -1 for any. (Optional)  
* range: Range, ie 10. (Optional)  
  
Descrizione:  
  
**Conta gli oggetti a terra o mobili in schermo**  
  
Esempio:  
  
```python  
if CountGround(0xff, 0, 10) < 1:  
```  
  
### Criminal  
  
Sintassi del comando:  
  
**Boolean Criminal(System.Object)**  
  
#### Parameters  
* obj: An entity serial in integer or hex format, or an alias string such as "self".  
  
Descrizione:  
  
**Risulta se la notorietà del mobile è Criminal**  
  
Esempio:  
  
```python  
if Criminal("mount"):  
```  
  
### Dead  
  
Sintassi del comando:  
  
**Boolean Dead(System.Object)**  
  
#### Parameters  
* obj: An entity serial in integer or hex format, or an alias string such as "self". (Optional)  
  
Descrizione:  
  
**Risulta se l'alias è morto (predefinito: self)**  
  
Esempio:  
  
```python  
if Dead("self"):  
```  
  
### Dex  
  
Sintassi del comando:  
  
**Int32 Dex()**  
  
Descrizione:  
  
**Risulta in base alla destrezza**  
  
Esempio:  
  
```python  
if Str() < 100:  
```  
  
### DiffHits  
  
Sintassi del comando:  
  
**Int32 DiffHits(System.Object)**  
  
#### Parameters  
* obj: An entity serial in integer or hex format, or an alias string such as "self". (Optional)  
  
Descrizione:  
  
**Risulta la differenza tra HP massimi e HP correnti**  
  
Esempio:  
  
```python  
if DiffHits("self") > 50:  
```  
  
### DiffWeight  
  
Sintassi del comando:  
  
**Int32 DiffWeight()**  
  
Descrizione:  
  
**Risulta la differenza tra peso e peso massimo**  
  
Esempio:  
  
```python  
if DiffWeight() > 50:  
```  
  
### DirectionTo  
  
Sintassi del comando:  
  
**System.String DirectionTo(System.Object)**  
  
#### Parameters  
* obj: An entity serial in integer or hex format, or an alias string such as "self".  
  
Descrizione:  
  
**Rivolge l'orientamento del giocatore verso l'alias desiderato**  
  
Esempio:  
  
```python  
Run(DirectionTo("enemy"))  
```  
  
### Distance  
  
Sintassi del comando:  
  
**Int32 Distance(System.Object)**  
  
#### Parameters  
* obj: An entity serial in integer or hex format, or an alias string such as "self". (Optional)  
  
Descrizione:  
  
**Risulta la distanza di un alias (se in schermata)**  
  
Esempio:  
  
```python  
if Distance("mount") < 4:  
```  
  
### Enemy  
  
Sintassi del comando:  
  
**Boolean Enemy(System.Object)**  
  
#### Parameters  
* obj: An entity serial in integer or hex format, or an alias string such as "self".  
  
Descrizione:  
  
**Risulta se la notorietà del mobile è Enemy**  
  
Esempio:  
  
```python  
if Criminal("mount"):  
```  
  
### EquipWand  
  
Sintassi del comando:  
  
**Boolean EquipWand(System.String, Int32)**  
  
#### Parameters  
* wandname: Wand name. See Also: [WandTypes](#WandTypes)  
* minimumcharges: Integer value - See description for usage. (Optional)  
  
Descrizione:  
  
**Cerca una Wand nel tuo Zaino e la Equippa**  
  
Esempio:  
  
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
  
Sintassi del comando:  
  
**Boolean FindObject(System.Object, Int32, System.Object)**  
  
#### Parameters  
* obj: An entity serial in integer or hex format, or an alias string such as "self".  
* range: Range, ie 10. (Optional)  
* findlocation: An entity serial in integer or hex format, or an alias string such as "self". (Optional)  
  
Descrizione:  
  
**Cerca per un alias o un seriale e lo imposta come found. Cerca in schermata, se nessuna origine è indicata **  
  
Esempio:  
  
```python  
# Find on ground
FindObject("mount")

# Find on ground with range
FindObject("mount", 10)

# Find in container, must specify search level or -1
FindObject("weapon", -1, "backpack")    
```  
  
### FindType  
  
Sintassi del comando:  
  
**Boolean FindType(Int32, Int32, System.Object, Int32)**  
  
#### Parameters  
* graphic: ItemID / Graphic such as  0x3db.  
* range: Range, ie 10. (Optional)  
* findlocation: An entity serial in integer or hex format, or an alias string such as "self". (Optional)  
* hue: Item Hue or -1 for any. (Optional)  
  
Descrizione:  
  
**Cerca per un seriale grafico e lo imposta come found. Cerca in schermata, se nessuna origine è indicata **  
  
Esempio:  
  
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
  
Sintassi del comando:  
  
**Boolean FindWand(System.String, System.Object, Int32)**  
  
#### Parameters  
* wandname: Wand name. See Also: [WandTypes](#WandTypes)  
* containersource: An entity serial in integer or hex format, or an alias string such as "self". (Optional)  
* minimumcharges: Integer value - See description for usage. (Optional)  
  
Descrizione:  
  
**Cerca una Want e la imposta come Alias "found"**  
  
Esempio:  
  
```python  
FindWand("fireball", "backpack", 10)  
```  
  
### Followers  
  
Sintassi del comando:  
  
**Int32 Followers()**  
  
Descrizione:  
  
**Risulta il numero di Followers**  
  
Esempio:  
  
```python  
if Followers() < 1:  
```  
  
### Gold  
  
Sintassi del comando:  
  
**Int32 Gold()**  
  
Descrizione:  
  
**Risulta il Gold presente nello zaino**  
  
Esempio:  
  
```python  
if Gold() < 2000:  
```  
  
### Graphic  
  
Sintassi del comando:  
  
**Int32 Graphic(System.Object)**  
  
#### Parameters  
* obj: An entity serial in integer or hex format, or an alias string such as "self". (Optional)  
  
Descrizione:  
  
**Risulta seriale grafico di un oggetto (alias o seriale)**  
  
Esempio:  
  
```python  
Graphic("mount")  
```  
  
### Gray  
  
Sintassi del comando:  
  
**Boolean Gray(System.Object)**  
  
#### Parameters  
* obj: An entity serial in integer or hex format, or an alias string such as "self".  
  
Descrizione:  
  
**Risulta se notorietà del mobile è attaccabile senza diventare criminal**  
  
Esempio:  
  
```python  
if Criminal("mount"):  
```  
  
### Hidden  
  
Sintassi del comando:  
  
**Boolean Hidden(System.Object)**  
  
#### Parameters  
* obj: An entity serial in integer or hex format, or an alias string such as "self". (Optional)  
  
Descrizione:  
  
**Risulta se sei hiddato (se non specificato, predefinito: self)**  
  
Esempio:  
  
```python  
if Hidden("self"):  
```  
  
### Hits  
  
Sintassi del comando:  
  
**Int32 Hits(System.Object)**  
  
#### Parameters  
* obj: An entity serial in integer or hex format, or an alias string such as "self". (Optional)  
  
Descrizione:  
  
**Risulta gli HP di un alias (se non specificato, predefinito: self)**  
  
Esempio:  
  
```python  
hits = Hits("self")  
```  
  
### Hue  
  
Sintassi del comando:  
  
**Int32 Hue(System.Object)**  
  
#### Parameters  
* obj: An entity serial in integer or hex format, or an alias string such as "self". (Optional)  
  
Descrizione:  
  
**Risulta il colore di un oggetto (alias o seriale)**  
  
Esempio:  
  
```python  
if Hue("mount") == 0:  
```  
  
### IgnoreObject  
  
Sintassi del comando:  
  
**Void IgnoreObject(System.Object)**  
  
#### Parameters  
* obj: An entity serial in integer or hex format, or an alias string such as "self".  
  
Descrizione:  
  
**Inserisci nella IgnoreList un oggetto. Non verra più considerato.**  
  
Esempio:  
  
```python  
IgnoreObject("self")  
```  
  
### InFriendList  
  
Sintassi del comando:  
  
**Boolean InFriendList(System.Object)**  
  
#### Parameters  
* obj: An entity serial in integer or hex format, or an alias string such as "self".  
  
Descrizione:  
  
**Risulta se il mobile è presente in FriendList**  
  
Esempio:  
  
```python  
if InFriendList("last"):  
```  
  
### InIgnoreList  
  
Sintassi del comando:  
  
**Boolean InIgnoreList(System.Object)**  
  
#### Parameters  
* obj: An entity serial in integer or hex format, or an alias string such as "self".  
  
Descrizione:  
  
**Controlla se un Serial o un Alias è presente nella Ignore List**  
  
Esempio:  
  
```python  
if InIgnoreList("mount"):  
```  
  
### Innocent  
  
Sintassi del comando:  
  
**Boolean Innocent(System.Object)**  
  
#### Parameters  
* obj: An entity serial in integer or hex format, or an alias string such as "self".  
  
Descrizione:  
  
**Risulta se la notorietà del mobile è Innocent**  
  
Esempio:  
  
```python  
if Criminal("mount"):  
```  
  
### InParty  
  
Sintassi del comando:  
  
**Boolean InParty(System.Object)**  
  
#### Parameters  
* obj: An entity serial in integer or hex format, or an alias string such as "self".  
  
Descrizione:  
  
**Risulta se il mobile è presente in Party**  
  
Esempio:  
  
```python  
if InParty("friend"):  
```  
  
### InRange  
  
Sintassi del comando:  
  
**Boolean InRange(System.Object, Int32)**  
  
#### Parameters  
* obj: An entity serial in integer or hex format, or an alias string such as "self".  
* distance: Distance.  
  
Descrizione:  
  
**Calcola la portata tra il tuo personaggio e un altro mobile od oggetto**  
  
Esempio:  
  
```python  
if InRange("enemy", 10):  
```  
  
### Int  
  
Sintassi del comando:  
  
**Int32 Int()**  
  
Descrizione:  
  
**Risulta in base all'intelligenza**  
  
Esempio:  
  
```python  
if Str() < 100:  
```  
  
### Invulnerable  
  
Sintassi del comando:  
  
**Boolean Invulnerable(System.Object)**  
  
#### Parameters  
* obj: An entity serial in integer or hex format, or an alias string such as "self".  
  
Descrizione:  
  
**Risulta  se la notorietà del mobile è Invulnerable**  
  
Esempio:  
  
```python  
if Criminal("mount"):  
```  
  
### Luck  
  
Sintassi del comando:  
  
**Int32 Luck()**  
  
Descrizione:  
  
**Risulta il valore di Luck**  
  
Esempio:  
  
```python  
if Luck() < 800:  
```  
  
### Mana  
  
Sintassi del comando:  
  
**Int32 Mana(System.Object)**  
  
#### Parameters  
* obj: An entity serial in integer or hex format, or an alias string such as "self". (Optional)  
  
Descrizione:  
  
**Risulta l'ammontare di mana di un mobile**  
  
Esempio:  
  
```python  
if Mana("self") < 25:  
```  
  
### MaxFollowers  
  
Sintassi del comando:  
  
**Int32 MaxFollowers()**  
  
Descrizione:  
  
**Risulta se i Follower sono al massimo**  
  
Esempio:  
  
```python  
if Followers() == MaxFollowers():  
```  
  
### MaxHits  
  
Sintassi del comando:  
  
**Int32 MaxHits(System.Object)**  
  
#### Parameters  
* obj: An entity serial in integer or hex format, or an alias string such as "self". (Optional)  
  
Descrizione:  
  
**Risulta se gli HP del mobile sono al massimo**  
  
Esempio:  
  
```python  
hits = MaxHits("self")  
```  
  
### MaxMana  
  
Sintassi del comando:  
  
**Int32 MaxMana(System.Object)**  
  
#### Parameters  
* obj: An entity serial in integer or hex format, or an alias string such as "self". (Optional)  
  
Descrizione:  
  
**Risulta se il mana del mobile è al massimo**  
  
Esempio:  
  
```python  
mana = MaxMana("self")  
```  
  
### MaxStam  
  
Sintassi del comando:  
  
**Int32 MaxStam(System.Object)**  
  
#### Parameters  
* obj: An entity serial in integer or hex format, or an alias string such as "self". (Optional)  
  
Descrizione:  
  
**Risulta se la stamina del mobile è al massimo**  
  
Esempio:  
  
```python  
stam = MaxStam("self")  
```  
  
### MaxWeight  
  
Sintassi del comando:  
  
**Int32 MaxWeight()**  
  
Descrizione:  
  
**Risulta il peso massimo**  
  
Esempio:  
  
```python  
if MaxWeight() < 300:  
```  
  
### Mounted  
  
Sintassi del comando:  
  
**Boolean Mounted(System.Object)**  
  
#### Parameters  
* obj: An entity serial in integer or hex format, or an alias string such as "self".  
  
Descrizione:  
  
**Risulta se il mobile è montato**  
  
Esempio:  
  
```python  
if Mounted("self"):  
```  
  
### MoveItem  
  
Sintassi del comando:  
  
**Void MoveItem(System.Object, System.Object, Int32, Int32, Int32)**  
  
#### Parameters  
* item: An entity serial in integer or hex format, or an alias string such as "self".  
* destination: An entity serial in integer or hex format, or an alias string such as "self".  
* amount: Integer representing an amount, ie 10. (Optional)  
* x: X Coordinate. (Optional)  
* y: Y Coordinate. (Optional)  
  
Descrizione:  
  
**Muovi un oggetto in un contenitore (alias o seriale)**  
  
Esempio:  
  
```python  
MoveItem("source", "destination")  
```  
  
### MoveItemOffset  
  
Sintassi del comando:  
  
**Void MoveItemOffset(System.Object, Int32, Int32, Int32, Int32)**  
  
#### Parameters  
* obj: An entity serial in integer or hex format, or an alias string such as "self".  
* xoffset: X Coordinate offset.  
* yoffset: Y Coordinate offset.  
* zoffset: Z Coordinate offset.  
* amount: Integer representing an amount, ie 10. (Optional)  
  
Descrizione:  
  
**Muovi un alias/seriale in una posizione x,y,z specifica attorno a te.  Se nessuna (o -1) quantità è specificata, verra spostata l'intero stock dell'oggetto**  
  
Esempio:  
  
```python  
MoveItemOffset("trashitem", 0, 1, 0, -1)  
```  
  
### MoveType  
  
Sintassi del comando:  
  
**Void MoveType(Int32, System.Object, System.Object, Int32, Int32, Int32, Int32, Int32)**  
  
#### Parameters  
* id: ItemID / Graphic such as  0x3db.  
* sourcecontainer: An entity serial in integer or hex format, or an alias string such as "self".  
* destinationcontainer: An entity serial in integer or hex format, or an alias string such as "self".  
* x: X Coordinate. (Optional)  
* y: Y Coordinate. (Optional)  
* z: Z Coordinate. (Optional)  
* hue: Item Hue or -1 for any. (Optional)  
* amount: Integer representing an amount, ie 10. (Optional)  
  
Descrizione:  
  
**Muovi un seriale grafico da contenitore di origine ad uno di destinazione (seriale o alias)**  
  
Esempio:  
  
```python  
#To move a type to another container...

MoveType(0x170f, "backpack", "bank")

#Destination can be the ground by specifying destination container to -1 and specifying the coordinates...

MoveType(0x170f, "backpack", -1, 1928, 2526, 0)

#Optional parameters exist for Hue and Amount, to move 10 maximum with the a Hue of 50...
MoveType(0x170f, "backpack", "bank", -1, -1, 0, 50, 10)  
```  
  
### MoveTypeOffset  
  
Sintassi del comando:  
  
**Boolean MoveTypeOffset(Int32, System.Object, Int32, Int32, Int32, Int32)**  
  
#### Parameters  
* id: ItemID / Graphic such as  0x3db.  
* findlocation: An entity serial in integer or hex format, or an alias string such as "self".  
* xoffset: X Coordinate offset.  
* yoffset: Y Coordinate offset.  
* zoffset: Z Coordinate offset.  
* amount: Integer representing an amount, ie 10. (Optional)  
  
Descrizione:  
  
**Muovi un seriale grafico in una posizione x,y,z specifica attorno a te.  Se nessuna (o -1) quantità è specificata, verra spostata l'intero stock dell'oggetto**  
  
Esempio:  
  
```python  
MoveTypeOffset(0xf0e, "backpack", 0, 1, 0, -1)  
```  
  
### Murderer  
  
Sintassi del comando:  
  
**Boolean Murderer(System.Object)**  
  
#### Parameters  
* obj: An entity serial in integer or hex format, or an alias string such as "self".  
  
Descrizione:  
  
**Risulta se la notorietà di un mobile è Murderer**  
  
Esempio:  
  
```python  
if Criminal("mount"):  
```  
  
### Name  
  
Sintassi del comando:  
  
**System.String Name(System.Object)**  
  
#### Parameters  
* obj: An entity serial in integer or hex format, or an alias string such as "self". (Optional)  
  
Descrizione:  
  
**Risulta il nome di un mobile**  
  
Esempio:  
  
```python  
if Name("self") == "Shmoo":  
```  
  
### Paralyzed  
  
Sintassi del comando:  
  
**Boolean Paralyzed(System.Object)**  
  
#### Parameters  
* obj: An entity serial in integer or hex format, or an alias string such as "self".  
  
Descrizione:  
  
**Risulta se un mobile è frozen**  
  
Esempio:  
  
```python  
if Paralyzed("self"):  
```  
  
### Poisoned  
  
Sintassi del comando:  
  
**Boolean Poisoned(System.Object)**  
  
#### Parameters  
* obj: An entity serial in integer or hex format, or an alias string such as "self".  
  
Descrizione:  
  
**Risulta se un mobile è poisoned**  
  
Esempio:  
  
```python  
if Poisoned("self"):  
```  
  
### Rehue  
  
Sintassi del comando:  
  
**Void Rehue(System.Object, Int32)**  
  
#### Parameters  
* obj: An entity serial in integer or hex format, or an alias string such as "self".  
* hue: Item Hue or -1 for any.  
  
Descrizione:  
  
**Rehue an item/mobile the specified hue value, set to 0 to remove. (Experimental)**  
  
Esempio:  
  
```python  
Rehue("mount", 1176)  
```  
  
### RemoveFriend  
  
Sintassi del comando:  
  
**Void RemoveFriend(System.Object)**  
  
#### Parameters  
* obj: An entity serial in integer or hex format, or an alias string such as "self". (Optional)  
  
Descrizione:  
  
**Rimuovi un mobile dalla FriendList, mosta il target se non specificato**  
  
Esempio:  
  
```python  
RemoveFriend()  
```  
  
### SpecialMoveExists  
  
Sintassi del comando:  
  
**Boolean SpecialMoveExists(System.String)**  
  
#### Parameters  
* name: Special move name.  
  
Descrizione:  
  
**Risulta se una Special Ability è attivata**  
  
Esempio:  
  
```python  
if SpecialMoveExists("Death Strike"):  
```  
  
### Stam  
  
Sintassi del comando:  
  
**Int32 Stam(System.Object)**  
  
#### Parameters  
* obj: An entity serial in integer or hex format, or an alias string such as "self". (Optional)  
  
Descrizione:  
  
**Risulta la quantità di stamina di un mobile**  
  
Esempio:  
  
```python  
if Stam("self") < 25:  
```  
  
### Str  
  
Sintassi del comando:  
  
**Int32 Str()**  
  
Descrizione:  
  
**Risulta in base la forza**  
  
Esempio:  
  
```python  
if Str() < 100:  
```  
  
### TithingPoints  
  
Sintassi del comando:  
  
**Int32 TithingPoints()**  
  
Descrizione:  
  
**Risulta i TithingPoints correnti**  
  
Esempio:  
  
```python  
if TithingPoints() < 1000:  
```  
  
### War  
  
Sintassi del comando:  
  
**Boolean War(System.Object)**  
  
#### Parameters  
* obj: An entity serial in integer or hex format, or an alias string such as "self".  
  
Descrizione:  
  
**Risulta se in War**  
  
Esempio:  
  
```python  
if War("self"):  
```  
  
### Weight  
  
Sintassi del comando:  
  
**Int32 Weight()**  
  
Descrizione:  
  
**Risulta il peso corrente**  
  
Esempio:  
  
```python  
if Weight() > 300:  
```  
  
### X  
  
Sintassi del comando:  
  
**Int32 X(System.Object)**  
  
#### Parameters  
* obj: An entity serial in integer or hex format, or an alias string such as "self". (Optional)  
  
Descrizione:  
  
**Risulta le cordinate X di un oggetto (alias o seriale)**  
  
Esempio:  
  
```python  
x = X("self")  
```  
  
### Y  
  
Sintassi del comando:  
  
**Int32 Y(System.Object)**  
  
#### Parameters  
* obj: An entity serial in integer or hex format, or an alias string such as "self". (Optional)  
  
Descrizione:  
  
**Risulta le cordinate Y di un oggetto (alias o seriale)**  
  
Esempio:  
  
```python  
y = Y("self")  
```  
  
### YellowHits  
  
Sintassi del comando:  
  
**Boolean YellowHits(System.Object)**  
  
#### Parameters  
* obj: An entity serial in integer or hex format, or an alias string such as "self".  
  
Descrizione:  
  
**Risulta se il mobile ha YellowHits**  
  
Esempio:  
  
```python  
if YellowHits("self"):  
```  
  
### Z  
  
Sintassi del comando:  
  
**Int32 Z(System.Object)**  
  
#### Parameters  
* obj: An entity serial in integer or hex format, or an alias string such as "self". (Optional)  
  
Descrizione:  
  
**Risulta le cordinate Z di un oggetto (alias o seriale)**  
  
Esempio:  
  
```python  
y = Y("self")  
```  
  



## Gumps  
### CloseGump  
  
Sintassi del comando:  
  
**Void CloseGump(Int32)**  
  
#### Parameters  
* serial: An entity serial such as 0xf00ff00f.  
  
Descrizione:  
  
**Chiudi un gump (seriale)**  
  
Esempio:  
  
```python  
CloseGump(0x454ddef)  
```  
  
### GumpExists  
  
Sintassi del comando:  
  
**Boolean GumpExists(UInt32)**  
  
Descrizione:  
  
**Controlla se un Gump esiste (seriale)**  
  
Esempio:  
  
```python  
if GumpExists(0xff):  
```  
  
### InGump  
  
Sintassi del comando:  
  
**Boolean InGump(UInt32, System.String)**  
  
#### Parameters  
* gumpid: An entity serial in integer or hex format, or an alias string such as "self".  
* text: String value - See description for usage.  
  
Descrizione:  
  
**Cerca un determinato testo in un Gump**  
  
Esempio:  
  
```python  
if InGump(0xf00f, "lethal darts"):  
```  
  
### OpenGuildGump  
  
Sintassi del comando:  
  
**Void OpenGuildGump()**  
  
Descrizione:  
  
**Opens the Guild gump**  
  
Esempio:  
  
```python  
OpenGuildGump()  
```  
  
### OpenQuestsGump  
  
Sintassi del comando:  
  
**Void OpenQuestsGump()**  
  
Descrizione:  
  
**Opens the Quests gump**  
  
Esempio:  
  
```python  
OpenQuestsGump()  
```  
  
### OpenVirtueGump  
  
Sintassi del comando:  
  
**Void OpenVirtueGump(System.Object)**  
  
#### Parameters  
* obj: An entity serial in integer or hex format, or an alias string such as "self". (Optional)  
  
Descrizione:  
  
**Opens the Virtue gump of the given serial/alias (defaults to current player)**  
  
Esempio:  
  
```python  
OpenVirtueGump("enemy")  
```  
  
### ReplyGump  
  
Sintassi del comando:  
  
**Void ReplyGump(UInt32, Int32, Int32[])**  
  
#### Parameters  
* gumpid: ItemID / Graphic such as  0x3db.  
* buttonid: Gump button ID.  
* switches: Integer value - See description for usage. (Optional)  
  
Descrizione:  
  
**Seleziona un opzione nel Gump, i parametri sono gumpID e buttonID**  
  
Esempio:  
  
```python  
ReplyGump(0xff, 0)  
```  
  
### WaitForGump  
  
Sintassi del comando:  
  
**Boolean WaitForGump(UInt32, Int32)**  
  
#### Parameters  
* gumpid: ItemID / Graphic such as  0x3db. (Optional)  
* timeout: Timeout specified in milliseconds. (Optional)  
  
Descrizione:  
  
**Attendi finche le propietà del Gump vengono caricate completamente**  
  
Esempio:  
  
```python  
WaitForGump(0xff, 5000)  
```  
  



## Journal  
### ClearJournal  
  
Sintassi del comando:  
  
**Void ClearJournal()**  
  
Descrizione:  
  
**Pulisci il Journal dal testo presente**  
  
Esempio:  
  
```python  
ClearJournal()  
```  
  
### InJournal  
  
Sintassi del comando:  
  
**Boolean InJournal(System.String, System.String, Int32)**  
  
Descrizione:  
  
**Cerca del testo all'interno del Journal, il tipo di fonte del testo è opzionale (system, nome pg..)**  
  
Esempio:  
  
```python  
if InJournal("town guards", "system"):  
```  
  
### WaitForJournal  
  
Sintassi del comando:  
  
**Boolean WaitForJournal(System.String, Int32, System.String)**  
  
Descrizione:  
  
**Attendi per un dato ammontare di tempo che si presenti nel Journal il testo desiderato**  
  
Esempio:  
  
```python  
if WaitForJournal("town guards", 5000, "system"):  
```  
  



## Liste  
### ClearList  
  
Sintassi del comando:  
  
**Void ClearList(System.String)**  
  
#### Parameters  
* listname: List name.  
  
Descrizione:  
  
**Pulisci la lista desiderata**  
  
Esempio:  
  
```python  
ClearList("list")  
```  
  
### CreateList  
  
Sintassi del comando:  
  
**Void CreateList(System.String)**  
  
#### Parameters  
* listname: List name.  
  
Descrizione:  
  
**Crea una lista. Se già esiste, viene sovrascritta**  
  
Esempio:  
  
```python  
CreateList("list")  
```  
  
### GetList  
  
Sintassi del comando:  
  
**Int32[] GetList(System.String)**  
  
#### Parameters  
* listname: List name.  
  
Descrizione:  
  
**Risulta la matrice di tutte le voci di una lista, da utilizzare con For, Loop, etc.**  
  
Esempio:  
  
```python  
GetList("list")  
```  
  
### InList  
  
Sintassi del comando:  
  
**Boolean InList(System.String, Int32)**  
  
#### Parameters  
* listname: List name.  
* value: Integer value - See description for usage.  
  
Descrizione:  
  
**Controlla se in una lista è presente un dato elemento**  
  
Esempio:  
  
```python  
if InList("shmoo", 1):  
```  
  
### List  
  
Sintassi del comando:  
  
**Int32 List(System.String)**  
  
#### Parameters  
* listname: List name.  
  
Descrizione:  
  
**Risulta il numero degli elementi presenti in una lista**  
  
Esempio:  
  
```python  
if List("list") < 5:  
```  
  
### ListExists  
  
Sintassi del comando:  
  
**Boolean ListExists(System.String)**  
  
#### Parameters  
* listname: List name.  
  
Descrizione:  
  
**Risulta se una lista esiste**  
  
Esempio:  
  
```python  
if ListExists("list"):  
```  
  
### PushList  
  
Sintassi del comando:  
  
**Void PushList(System.String, Int32)**  
  
#### Parameters  
* listname: List name.  
* value: Integer value - See description for usage.  
  
Descrizione:  
  
**Inserisce un valore alla fine di una lista, crea la lista se non esiste**  
  
Esempio:  
  
```python  
PushList("list", 1)  
```  
  
### RemoveList  
  
Sintassi del comando:  
  
**Void RemoveList(System.String)**  
  
#### Parameters  
* listname: List name.  
  
Descrizione:  
  
**Rimuove la lista desiderata**  
  
Esempio:  
  
```python  
RemoveList("list")  
```  
  



## Messaggi  
### AllyMsg  
  
Sintassi del comando:  
  
**Void AllyMsg(System.String)**  
  
#### Parameters  
* message: String value - See description for usage.  
  
Descrizione:  
  
**Invia un messaggio nella Chat Ally**  
  
Esempio:  
  
```python  
AllyMsg("alert")  
```  
  
### CancelPrompt  
  
Sintassi del comando:  
  
**Void CancelPrompt()**  
  
Descrizione:  
  
**Cancella un prompt aperto di sistema**  
  
Esempio:  
  
```python  
CancelPrompt()  
```  
  
### ChatMsg  
  
Sintassi del comando:  
  
**Void ChatMsg(System.String)**  
  
#### Parameters  
* message: String value - See description for usage.  
  
Descrizione:  
  
**Invia un messaggio in chat.**  
  
Esempio:  
  
```python  
ChatMsg("Mary had a little lamb")  
```  
  
### EmoteMsg  
  
Sintassi del comando:  
  
**Void EmoteMsg(System.String)**  
  
#### Parameters  
* message: String value - See description for usage.  
  
Descrizione:  
  
**Invia un messaggio Emote**  
  
Esempio:  
  
```python  
EmoteMsg("hi")  
```  
  
### GuildMsg  
  
Sintassi del comando:  
  
**Void GuildMsg(System.String)**  
  
#### Parameters  
* message: String value - See description for usage.  
  
Descrizione:  
  
**Invia un messaggio nella Chat Guild**  
  
Esempio:  
  
```python  
GuildMsg("alert")  
```  
  
### HeadMsg  
  
Sintassi del comando:  
  
**Void HeadMsg(System.String, System.Object, Int32)**  
  
#### Parameters  
* message: String value - See description for usage.  
* obj: An entity serial in integer or hex format, or an alias string such as "self". (Optional)  
* hue: Item Hue or -1 for any. (Optional)  
  
Descrizione:  
  
**Fai apparire del testo sopra un mobile / alias / seriale (gli altri player non lo vedranno)**  
  
Esempio:  
  
```python  
HeadMsg("hi", "backpack")  
```  
  
### Msg  
  
Sintassi del comando:  
  
**Void Msg(System.String, Int32)**  
  
#### Parameters  
* message: String value - See description for usage.  
* hue: Item Hue or -1 for any. (Optional)  
  
Descrizione:  
  
**Scrivi in game**  
  
Esempio:  
  
```python  
Msg("hi")  
```  
  
### PartyMsg  
  
Sintassi del comando:  
  
**Void PartyMsg(System.String)**  
  
#### Parameters  
* message: String value - See description for usage.  
  
Descrizione:  
  
**Invia un messaggio nella Chat Party**  
  
Esempio:  
  
```python  
PartyMsg("alert")  
```  
  
### PromptMsg  
  
Sintassi del comando:  
  
**Void PromptMsg(System.String)**  
  
#### Parameters  
* message: String value - See description for usage.  
  
Descrizione:  
  
**Rispondi automaticamente alle domande di sistema (per esempio: "Enter a new rune name..")**  
  
Esempio:  
  
```python  
PromptMsg("hello")  
```  
  
### WaitForPrompt  
  
Sintassi del comando:  
  
**Boolean WaitForPrompt(Int32)**  
  
#### Parameters  
* timeout: Timeout specified in milliseconds.  
  
Descrizione:  
  
**Attendi che una domanda di sistema venga posta**  
  
Esempio:  
  
```python  
WaitForPrompt(5000)  
```  
  
### WhisperMsg  
  
Sintassi del comando:  
  
**Void WhisperMsg(System.String)**  
  
#### Parameters  
* message: String value - See description for usage.  
  
Descrizione:  
  
**Invia un messaggio Whisper**  
  
Esempio:  
  
```python  
WhisperMsg("hi")  
```  
  
### YellMsg  
  
Sintassi del comando:  
  
**Void YellMsg(System.String)**  
  
#### Parameters  
* message: String value - See description for usage.  
  
Descrizione:  
  
**Invia un messaggio Yell**  
  
Esempio:  
  
```python  
YellMsg("hi")  
```  
  



## Movimento  
### Run  
  
Sintassi del comando:  
  
**Boolean Run(System.String)**  
  
#### Parameters  
* direction: Direction, ie "West". See Also: [Direction](#Direction)  
  
Descrizione:  
  
**Corri nella direzione desiderata**  
  
Esempio:  
  
```python  
Run("east")  
```  
  
### SetForceWalk  
  
Sintassi del comando:  
  
**Void SetForceWalk(Boolean)**  
  
Descrizione:  
  
**Imposta Camminata Forzata (True o False)**  
  
Esempio:  
  
```python  
SetForceWalk(True)  
```  
  
### ToggleForceWalk  
  
Sintassi del comando:  
  
**Void ToggleForceWalk()**  
  
Descrizione:  
  
**Abilita/Disabilita Camminata Forzata**  
  
Esempio:  
  
```python  
ToggleForceWalk()  
```  
  
### Turn  
  
Sintassi del comando:  
  
**Void Turn(System.String)**  
  
#### Parameters  
* direction: Direction, ie "West". See Also: [Direction](#Direction)  
  
Descrizione:  
  
**Girati nella direzione desiderata**  
  
Esempio:  
  
```python  
Turn("east")  
```  
  
### Walk  
  
Sintassi del comando:  
  
**Boolean Walk(System.String)**  
  
#### Parameters  
* direction: Direction, ie "West".  
  
Descrizione:  
  
**Cammina nella direzione desiderata**  
  
Esempio:  
  
```python  
Walk("east")  
```  
  



## Principale  
### Hotkeys  
  
Sintassi del comando:  
  
**Void Hotkeys()**  
  
Descrizione:  
  
**Abilita/Disabilita i Tasti Rapidi**  
  
Esempio:  
  
```python  
Hotkeys()  
```  
  
### Info  
  
Sintassi del comando:  
  
**Void Info(System.Object)**  
  
#### Parameters  
* obj: An entity serial in integer or hex format, or an alias string such as "self". (Optional)  
  
Descrizione:  
  
**Ispeziona Oggetto (seriale o alias. Altrimenti apre un Target)**  
  
Esempio:  
  
```python  
Info("self")  
```  
  
### InvokeVirtue  
  
Sintassi del comando:  
  
**Void InvokeVirtue(System.String)**  
  
#### Parameters  
* virtue: String value - See description for usage. See Also: [Virtues](#Virtues)  
  
Descrizione:  
  
**Utilizza una Virtù**  
  
Esempio:  
  
```python  
InvokeVirtue("Honor")  
```  
  
### MessageBox  
  
Sintassi del comando:  
  
**Void MessageBox(System.String, System.String)**  
  
#### Parameters  
* title: String value - See description for usage.  
* body: String value - See description for usage.  
  
Descrizione:  
  
**Fai apparire un Box di avviso con titolo, testo, e tasto ok**  
  
Esempio:  
  
```python  
MessageBox("title", "message")  
```  
  
### Pause  
  
Sintassi del comando:  
  
**Void Pause(Int32)**  
  
#### Parameters  
* milliseconds: Timeout specified in milliseconds.  
  
Descrizione:  
  
**Pausa. In millisecondi**  
  
Esempio:  
  
```python  
Pause(1000)  
```  
  
### Playing  
  
Sintassi del comando:  
  
**Boolean Playing()**  
  
Descrizione:  
  
**Risulta se un altro Script è in svolgimento. Utile per non far sovrapporre Scripts negli script in background**  
  
Esempio:  
  
```python  
if Playing():  
```  
  
### Playing  
  
Sintassi del comando:  
  
**Boolean Playing(System.String)**  
  
#### Parameters  
* macroname: Macro name.  
  
Descrizione:  
  
**Risulta se un altro Script è in svolgimento. Utile per non far sovrapporre Scripts negli script in background**  
  
Esempio:  
  
```python  
if Playing():  
```  
  
### PlaySound  
  
Sintassi del comando:  
  
**Void PlaySound(System.Object)**  
  
Descrizione:  
  
**Riproduci un suono. In base a ID o file .wav di sistema**  
  
Esempio:  
  
```python  
PlaySound("Bike Horn.wav")  
```  
  
### Resync  
  
Sintassi del comando:  
  
**Void Resync()**  
  
Descrizione:  
  
**Risincronizza il client con il server**  
  
Esempio:  
  
```python  
Resync()  
```  
  
### SetQuietMode  
  
Sintassi del comando:  
  
**Void SetQuietMode(Boolean)**  
  
#### Parameters  
* onoff: "on" or "off".  
  
Descrizione:  
  
**Abilita/Disabilita la modalita Script Silenziosi (riduce la quantita di avvisi che gli script producono)**  
  
Esempio:  
  
```python  
SetQuietMode(True)  
```  
  
### SysMessage  
  
Sintassi del comando:  
  
**Void SysMessage(System.String, Int32)**  
  
#### Parameters  
* text: String value - See description for usage.  
* hue: Item Hue or -1 for any. (Optional)  
  
Descrizione:  
  
**Invia un messaggio come fosse di sistema**  
  
Esempio:  
  
```python  
# default hue
SysMessage("Hello")
# specifying hue
SysMessage("Hello", 35)  
```  
  
### WarMode  
  
Sintassi del comando:  
  
**Void WarMode(System.String)**  
  
#### Parameters  
* onoff: "on" or "off". (Optional)  
  
Descrizione:  
  
**War ON/OFF. Attiva/Disattiva se nessun parametro è fornito**  
  
Esempio:  
  
```python  
WarMode("on")  
```  
  



## Proprietà Oggetti  
### Property  
  
Sintassi del comando:  
  
**Boolean Property(System.Object, System.String)**  
  
#### Parameters  
* obj: An entity serial in integer or hex format, or an alias string such as "self".  
* value: String value - See description for usage.  
  
Descrizione:  
  
**Risulta se la propietà desiderata è presente in un oggetto (alias)**  
  
Esempio:  
  
```python  
if Property("item", "Defense Chance Increase")  
```  
  
### PropertyValue  
  
Sintassi del comando:  
  
**T PropertyValue[T](System.Object, System.String, Int32)**  
  
#### Parameters  
* obj: An entity serial in integer or hex format, or an alias string such as "self".  
* property: String value - See description for usage.  
* argument: Integer value - See description for usage. (Optional)  
  
Descrizione:  
  
**Risulta il valore della proprietà desiderata. Indice argomento opzionale (int, str).**  
  
Esempio:  
  
```python  
val = PropertyValue[int]("backpack", "Contents")  
```  
  
### WaitForProperties  
  
Sintassi del comando:  
  
**Boolean WaitForProperties(System.Object, Int32)**  
  
#### Parameters  
* obj: An entity serial in integer or hex format, or an alias string such as "self".  
* timeout: Timeout specified in milliseconds.  
  
Descrizione:  
  
**Attendi che le propietà di un oggetto siano completamente caricate**  
  
Esempio:  
  
```python  
WaitForProperties("backpack", 5000)  
```  
  



## Scripts  
### PlayMacro  
  
Sintassi del comando:  
  
**Void PlayMacro(System.String)**  
  
#### Parameters  
* name: Macro name.  
  
Descrizione:  
  
**Avvia lo Script desiderato**  
  
Esempio:  
  
```python  
PlayMacro("beep")  
```  
  
### Replay  
  
Sintassi del comando:  
  
**Void Replay()**  
  
Descrizione:  
  
**Ripeti lo Script corrente**  
  
Esempio:  
  
```python  
Replay()  
```  
  
### Stop  
  
Sintassi del comando:  
  
**Void Stop()**  
  
Descrizione:  
  
**Ferma lo Script corrente**  
  
Esempio:  
  
```python  
Stop()  
```  
  
### StopAll  
  
Sintassi del comando:  
  
**Void StopAll()**  
  
Descrizione:  
  
**Stops all running macros including background macros.**  
  
Esempio:  
  
```python  
StopAll()  
```  
  



## Skills  
### SetSkill  
  
Sintassi del comando:  
  
**Void SetSkill(System.String, System.String)**  
  
#### Parameters  
* skill: Skill name.  
* status: Lock Status - "up", "down", or "locked". See Also: [LockStatus](#LockStatus)  
  
Descrizione:  
  
**Imposta lo stato di una Skill (locked, up, down)**  
  
Esempio:  
  
```python  
SetSkill("hiding", "locked")  
```  
  
### SetStatus  
  
Sintassi del comando:  
  
**Void SetStatus(System.String, System.String)**  
  
#### Parameters  
* stat: String value - See description for usage. See Also: [StatType](#StatType)  
* lockstatus: Lock Status - "up", "down", or "locked". See Also: [LockStatus](#LockStatus)  
  
Descrizione:  
  
**Sets the lock state of the given stat, up, down or locked.**  
  
Esempio:  
  
```python  
SetStatus('str', 'locked')  
```  
  
### Skill  
  
Sintassi del comando:  
  
**Double Skill(System.String)**  
  
#### Parameters  
* name: Skill name.  
  
Descrizione:  
  
**Risulta il valore di una Skill**  
  
Esempio:  
  
```python  
if Skill("hiding") < 100:  
```  
  
### SkillState  
  
Sintassi del comando:  
  
**System.String SkillState(System.String)**  
  
#### Parameters  
* name: Skill name.  
  
Descrizione:  
  
**Risulta lo stato di una Skill (locked, up, down)**  
  
Esempio:  
  
```python  
if SkillState("hiding') == "locked":  
```  
  
### UseSkill  
  
Sintassi del comando:  
  
**Void UseSkill(System.String)**  
  
#### Parameters  
* skill: Skill name.  
  
Descrizione:  
  
**Attiva una Skill**  
  
Esempio:  
  
```python  
UseSkill("Hiding")  
```  
  



## Spells  
### Cast  
  
Sintassi del comando:  
  
**Void Cast(System.String)**  
  
#### Parameters  
* name: Spell name.  
  
Descrizione:  
  
**Casta una Spell su di un alias**  
  
Esempio:  
  
```python  
Cast("Recall", "runebook")  
```  
  
### Cast  
  
Sintassi del comando:  
  
**Boolean Cast(System.String, System.Object)**  
  
#### Parameters  
* name: Spell name.  
* obj: An entity serial in integer or hex format, or an alias string such as "self".  
  
Descrizione:  
  
**Casta una Spell su di un alias**  
  
Esempio:  
  
```python  
Cast("Recall", "runebook")  
```  
  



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
  
**Void TargetTileOffset(Int32, Int32, Int32)**  
  
#### Parameters  
* xoffset: X Coordinate offset.  
* yoffset: Y Coordinate offset.  
* zoffset: Y Coordinate offset.  
  
Descrizione:  
  
**Targets the tile at the given offsets relative to the player**  
  
Esempio:  
  
```python  
#Targets the tile at the current Y coordinate + 1
TargetTileOffset(0, 1, 0)  
```  
  
### TargetTileRelative  
  
Sintassi del comando:  
  
**Void TargetTileRelative(System.Object, Int32, Boolean)**  
  
#### Parameters  
* obj: An entity serial in integer or hex format, or an alias string such as "self".  
* distance: Not specified - See description for usage.  
* reverse: Not specified - See description for usage. (Optional)  
  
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
UseType(0xff, 0, 3)  
```  
  
### TargetXYZ  
  
Sintassi del comando:  
  
**Void TargetXYZ(Int32, Int32, Int32)**  
  
#### Parameters  
* x: X Coordinate.  
* y: Y Coordinate.  
* z: Z Coordinate.  
  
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
  



## Timers  
### CreateTimer  
  
Sintassi del comando:  
  
**Void CreateTimer(System.String)**  
  
#### Parameters  
* name: Timer name.  
  
Descrizione:  
  
**Crea un timer**  
  
Esempio:  
  
```python  
CreateTimer("shmoo")  
```  
  
### RemoveTimer  
  
Sintassi del comando:  
  
**Void RemoveTimer(System.String)**  
  
#### Parameters  
* name: Timer name.  
  
Descrizione:  
  
**Rimuovi un timer**  
  
Esempio:  
  
```python  
RemoveTimer("shmoo")  
```  
  
### SetTimer  
  
Sintassi del comando:  
  
**Void SetTimer(System.String, Int32)**  
  
#### Parameters  
* name: An entity serial in integer or hex format, or an alias string such as "self".  
* milliseconds: Integer value - See description for usage. (Optional)  
  
Descrizione:  
  
**Imposta il valore di un timer (millisecondi)**  
  
Esempio:  
  
```python  
SetTimer("shmoo", 0)  
```  
  
### Timer  
  
Sintassi del comando:  
  
**Int64 Timer(System.String)**  
  
#### Parameters  
* name: Timer name.  
  
Descrizione:  
  
**Ritorna il valore di un timer (millisecondi)**  
  
Esempio:  
  
```python  
if Timer("shmoo") > 10000:  
```  
  
### TimerExists  
  
Sintassi del comando:  
  
**Boolean TimerExists(System.String)**  
  
#### Parameters  
* name: Timer name.  
  
Descrizione:  
  
**Ritorna se un timer esiste**  
  
Esempio:  
  
```python  
if TimerExists("shmoo"):  
```  
  
### TimerMsg  
  
Sintassi del comando:  
  
**Void TimerMsg(System.String)**  
  
#### Parameters  
* name: Timer name.  
  
Descrizione:  
  
**Mostra il valore di un timer come messaggio di sistema**  
  
Esempio:  
  
```python  
TimerMsg("shmoo")  
```  
  



## Types  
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
  
### LockStatus  
* Up  
* Down  
* Locked  
  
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
  
### StatType  
* Str  
* Dex  
* Int  
  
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
  
### Virtues  
* None  
* Honor  
* Sacrafice  
* Valor  
* Compassion  
* Honesty  
* Humility  
* Justice  
* Spirituality  
  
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
  
