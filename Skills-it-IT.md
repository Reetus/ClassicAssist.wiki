# Lista Comandi per gli Script di ClassicAssist  
Generato il 01/01/2024 09:15:54  
Versione: 0.4.425-prerelease+13.05d6669675767b51088de6f48576f41c52927487  
Tradotto da riin4  
  
## Skills  
### SetSkill  
  
Sintassi del comando:  
  
**Void SetSkill(System.String, System.String)**  
  
#### Parametri  
* skill: Nome Skill.  
* status: Blocca Stato - "up", "down", o "locked". Guarda anche: [LockStatus](#LockStatus)  
  
Descrizione:  
  
**Imposta lo stato di una Skill (locked, up, down)**  
  
Esempio:  
  
```python  
SetSkill("hiding", "locked")  
```  
  
### SetStatus  
  
Sintassi del comando:  
  
**Void SetStatus(System.String, System.String)**  
  
#### Parametri  
* stat: Valore stringa: vedere la descrizione per l'utilizzo. Guarda anche: [StatType](#StatType)  
* lockstatus: Blocca Stato - "up", "down", o "locked". Guarda anche: [LockStatus](#LockStatus)  
  
Descrizione:  
  
**Imposta lo stato di una Stat, su, giù o bloccata.**  
  
Esempio:  
  
```python  
SetStatus('str', 'locked')  
```  
  
### Skill  
  
Sintassi del comando:  
  
**Double Skill(System.String, Boolean)**  
  
#### Parametri  
* name: Nome Skill.  
* baseskill: Non specificato: vedere la descrizione per l'utilizzo. (Opzionale)  
  
Descrizione:  
  
**Riporta il valore di una Skill**  
  
Esempio:  
  
```python  
if Skill("hiding") < 100:  
```  
  
### SkillCap  
  
Sintassi del comando:  
  
**Double SkillCap(System.String)**  
  
#### Parametri  
* name: Nome Skill.  
  
Descrizione:  
  
**Riporta lo SkillCap di una skill**  
  
Esempio:  
  
```python  
if SkillCap("Blacksmithy") == 120:  
```  
  
### SkillDelta  
  
Sintassi del comando:  
  
**Double SkillDelta(System.String)**  
  
#### Parametri  
* name: Nome Skill.  
  
Descrizione:  
  
**Riporta il valore delta di una skill dall'ultimo grain**  
  
Esempio:  
  
```python  
if SkillDelta('Hiding') > 0.5:
    Stop()  
```  
  
### SkillState  
  
Sintassi del comando:  
  
**System.String SkillState(System.String)**  
  
#### Parametri  
* name: Nome Skill.  
  
Descrizione:  
  
**Riporta lo stato di una Skill (locked, up, down)**  
  
Esempio:  
  
```python  
if SkillState("hiding') == "locked":  
```  
  
### UseLastSkill  
  
Sintassi del comando:  
  
**Void UseLastSkill()**  
  
Descrizione:  
  
**Usa l'ultima skill utilizzata**  
  
Esempio:  
  
```python  
UseLastSkill()  
```  
  
### UseSkill  
  
Sintassi del comando:  
  
**Void UseSkill(System.String)**  
  
#### Parametri  
* skill: Nome Skill.  
  
Descrizione:  
  
**Attiva una Skill**  
  
Esempio:  
  
```python  
UseSkill("Hiding")  
```  
  



## Tipi  
### LockStatus  
* Up  
* Down  
* Locked  
  
### StatType  
* Str  
* Dex  
* Int  
  
