# Lista Comandi per gli Script di ClassicAssist  
Generato il 31/10/2025 04:10:15  
Versione: 4.5.8+9ab889a12597535fb1bfb50e9ba0b3d512883482  
Tradotto da riin4  
  
## Spells  
### Cast  
  
Sintassi del comando:  
  
**Boolean Cast(System.String, System.Object)**  
  
#### Parametri  
* name: Nome Spell.  
* obj: Un'entità seriale in formato intero o esadecimale o una stringa alias come "self".  
  
Descrizione:  
  
**Casta una Spell su di un alias**  
  
Esempio:  
  
```python  
Cast("Recall", "runebook")  
```  
  
### Cast  
  
Sintassi del comando:  
  
**Void Cast(System.String)**  
  
#### Parametri  
* name: Nome Spell.  
  
Descrizione:  
  
**Casta una Spell su di un alias**  
  
Esempio:  
  
```python  
Cast("Recall", "runebook")  
```  
  
### InterruptSpell  
  
Sintassi del comando:  
  
**Void InterruptSpell()**  
  
Descrizione:  
  
**Prova ad interrompere il cast di una spell sollevando un oggetto per un attimo**  
  
Esempio:  
  
```python  
InterruptSpell()  
```  
  



