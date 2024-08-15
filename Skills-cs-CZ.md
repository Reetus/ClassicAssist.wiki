# Seznam příkazů ClassicAssist  
Generováno na 15.08.2024 11:26:04  
Verze: 4.425.17+32a55fcc3d9ea7808ec9821b23954c0668de07a6  
PoodyCZ(Dorchaide)  
  
## Dovednosti  
### SetSkill  
  
Podpis metody:  
  
**Void SetSkill(System.String, System.String)**  
  
#### Parametry  
* skill: Název dovednosti.  
* status: Stav zámku - "up", "down" nebo "locked". Viz také: [LockStatus](#LockStatus)  
  
Popis:  
  
**Nastaví zámek dané dovednosti, "up", "down", nebo "locked".**  
  
Příklad:  
  
```python  
SetSkill("hiding", "locked")  
```  
  
### SetStatus  
  
Podpis metody:  
  
**Void SetStatus(System.String, System.String)**  
  
#### Parametry  
* stat: Řetězec - viz popisek. Viz také: [StatType](#StatType)  
* lockstatus: Stav zámku - "up", "down" nebo "locked". Viz také: [LockStatus](#LockStatus)  
  
Popis:  
  
**Nastaví zámek statu, "up", "down" nebo "locked".**  
  
Příklad:  
  
```python  
SetStatus('str', 'locked')  
```  
  
### Skill  
  
Podpis metody:  
  
**Double Skill(System.String, Boolean)**  
  
#### Parametry  
* name: Název dovednosti.  
* baseskill: Nespecifikováno - viz popisek. (Volitelný)  
  
Popis:  
  
**Vrátí základní hodnotu dané dovednosti.**  
  
Příklad:  
  
```python  
if Skill("hiding") < 100:  
```  
  
### SkillCap  
  
Podpis metody:  
  
**Double SkillCap(System.String)**  
  
#### Parametry  
* name: Název dovednosti.  
  
Popis:  
  
**Vrátí skillcap dané dovednosti**  
  
Příklad:  
  
```python  
if SkillCap("Blacksmithy") == 120:  
```  
  
### SkillDelta  
  
Podpis metody:  
  
**Double SkillDelta(System.String)**  
  
#### Parametry  
* name: Název dovednosti.  
  
Popis:  
  
**Returns the skill value delta since last reset**  
  
Příklad:  
  
```python  
if SkillDelta('Hiding') > 0.5:
    Stop()  
```  
  
### SkillState  
  
Podpis metody:  
  
**System.String SkillState(System.String)**  
  
#### Parametry  
* name: Název dovednosti.  
  
Popis:  
  
**Vrátí stav zámku dané dovednosti, "up", "down", nebo "locked".**  
  
Příklad:  
  
```python  
if SkillState("hiding') == "locked":  
```  
  
### UseLastSkill  
  
Podpis metody:  
  
**Void UseLastSkill()**  
  
Popis:  
  
**Uses the last invoked skill**  
  
Příklad:  
  
```python  
UseLastSkill()  
```  
  
### UseSkill  
  
Podpis metody:  
  
**Void UseSkill(System.String)**  
  
#### Parametry  
* skill: Název dovednosti.  
  
Popis:  
  
**Vyvolá danou dovednost.**  
  
Příklad:  
  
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
  
