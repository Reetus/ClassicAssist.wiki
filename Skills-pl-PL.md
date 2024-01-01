# Lista komend makr  
Utworzono na 01.01.2024 09:15:54  
Wersja: 0.4.425-prerelease+13.05d6669675767b51088de6f48576f41c52927487  
Aru (ŁCh)  
  
## Skille  
### SetSkill  
  
Sygnatura metody:  
  
**Void SetSkill(System.String, System.String)**  
  
#### Parametry  
* skill: Nazwa skilla.  
* status: Status zablokowania skilla - "up", "down", "locked". Zobacz też: [LockStatus](#LockStatus)  
  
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
* stat: Zmienna typu string - zobacz opis, aby zobaczyć użycie. Zobacz też: [StatType](#StatType)  
* lockstatus: Status zablokowania skilla - "up", "down", "locked". Zobacz też: [LockStatus](#LockStatus)  
  
Opis:  
  
**Ustawia status przyrostu skilli. Możliwe wartości: "up", "down", "locked".**  
  
Przykład:  
  
```python  
SetStatus('str', 'locked')  
```  
  
### Skill  
  
Sygnatura metody:  
  
**Double Skill(System.String, Boolean)**  
  
#### Parametry  
* name: Nazwa skilla.  
* baseskill: Nie zdefiniowano - zobacz opis, aby zobaczyć użycie. (Opcjonalny)  
  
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
* name: Nazwa skilla.  
  
Opis:  
  
**Zwraca skill cap podanego skilla**  
  
Przykład:  
  
```python  
if SkillCap("Blacksmithy") == 120:  
```  
  
### SkillDelta  
  
Sygnatura metody:  
  
**Double SkillDelta(System.String)**  
  
#### Parametry  
* name: Nazwa skilla.  
  
Opis:  
  
**Returns the skill value delta since last reset**  
  
Przykład:  
  
```python  
if SkillDelta('Hiding') > 0.5:
    Stop()  
```  
  
### SkillState  
  
Sygnatura metody:  
  
**System.String SkillState(System.String)**  
  
#### Parametry  
* name: Nazwa skilla.  
  
Opis:  
  
**Zwraca obecny status trybu przyrostu umiejętności. Dopuszczalne wartości zwracane: "up", "down", "locked".**  
  
Przykład:  
  
```python  
if SkillState("hiding') == "locked":  
```  
  
### UseLastSkill  
  
Sygnatura metody:  
  
**Void UseLastSkill()**  
  
Opis:  
  
**Uses the last invoked skill**  
  
Przykład:  
  
```python  
UseLastSkill()  
```  
  
### UseSkill  
  
Sygnatura metody:  
  
**Void UseSkill(System.String)**  
  
#### Parametry  
* skill: Nazwa skilla.  
  
Opis:  
  
**Używa wybraną umiejętność.**  
  
Przykład:  
  
```python  
UseSkill("Hiding")  
```  
  



## Typy  
### LockStatus  
* Up  
* Down  
* Locked  
  
### StatType  
* Str  
* Dex  
* Int  
  
