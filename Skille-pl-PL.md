# Lista komend makr  
Utworzono na 26.06.2020 13:31:52  
Wersja: 0.2.120.190  
Aru (ŁCh)  
  
## Skille  
### SetSkill  
  
Sygnatura metody:  
  
**Void SetSkill(System.String, System.String)**  
  
#### Parametry  
* skill: Skill name.  
* status: Lock Status - "up", "down", or "locked". See Also: [LockStatus](#LockStatus)  
  
Opis:  
  
**Ustawia tryb przyrostu danej umiejętności. Dopuszczalne wartości: "up", "down", "locked".**  
  
Przykład:  
  
```python  
SetSkill("hiding", "locked")  
```  
  
### SetStatus  
  
Sygnatura metody:  
  
**Void SetStatus(System.String, System.String)**  
  
#### Parametry  
* stat: String value - See description for usage. See Also: [StatType](#StatType)  
* lockstatus: Lock Status - "up", "down", or "locked". See Also: [LockStatus](#LockStatus)  
  
Opis:  
  
**Ustawia status przyrostu skilli. Możliwe wartości: "up", "down", "locked".**  
  
Przykład:  
  
```python  
SetStatus('str', 'locked')  
```  
  
### Skill  
  
Sygnatura metody:  
  
**Double Skill(System.String)**  
  
#### Parametry  
* name: Skill name.  
  
Opis:  
  
**Zwraca bazową wartość umiejętności.**  
  
Przykład:  
  
```python  
if Skill("hiding") < 100:  
```  
  
### SkillCap  
  
Sygnatura metody:  
  
**Double SkillCap(System.String)**  
  
#### Parametry  
* name: Skill name.  
  
Opis:  
  
**Returns the skill cap for the specified skill**  
  
Przykład:  
  
```python  
if SkillCap("Blacksmithy") == 120:  
```  
  
### SkillState  
  
Sygnatura metody:  
  
**System.String SkillState(System.String)**  
  
#### Parametry  
* name: Skill name.  
  
Opis:  
  
**Zwraca obecny status trybu przyrostu umiejętności. Dopuszczalne wartości zwracane: "up", "down", "locked".**  
  
Przykład:  
  
```python  
if SkillState("hiding') == "locked":  
```  
  
### UseSkill  
  
Sygnatura metody:  
  
**Void UseSkill(System.String)**  
  
#### Parametry  
* skill: Skill name.  
  
Opis:  
  
**Używa wybraną umiejętność.**  
  
Przykład:  
  
```python  
UseSkill("Hiding")  
```  
  



## Types  
### LockStatus  
* Up  
* Down  
* Locked  
  
### StatType  
* Str  
* Dex  
* Int  
  
