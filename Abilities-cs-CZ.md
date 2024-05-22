# Seznam příkazů ClassicAssist  
Generováno na 22.05.2024 3:25:44  
Verze: 4.425.14+02b955c5531d2f6dd7293c86530c03ee445a23e7  
PoodyCZ(Dorchaide)  
  
## Schopnosti  
### ActiveAbility  
  
Podpis metody:  
  
**Boolean ActiveAbility()**  
  
Popis:  
  
**Vrátí True pokud je primární a sekundární schopnost nastavena**  
  
Příklad:  
  
```python  
if not ActiveAbility():
 SetAbility("primary", "on")  
```  
  
### ClearAbility  
  
Podpis metody:  
  
**Void ClearAbility()**  
  
Popis:  
  
**Zrušit schopnost zbraně.**  
  
Příklad:  
  
```python  
ClearAbility()  
```  
  
### Fly  
  
Podpis metody:  
  
**Void Fly()**  
  
Popis:  
  
**(Gargoyle) Začít létat pokud už nelétáš.**  
  
Příklad:  
  
```python  
Fly()  
```  
  
### Flying  
  
Podpis metody:  
  
**Boolean Flying(System.Object)**  
  
#### Parametry  
* obj: Serial entinty jako číslo nebo hex, nebo alias jako např. "self".  
  
Popis:  
  
**Vrátí True pokud postava létá.**  
  
Příklad:  
  
```python  
if Flying("self"):  
```  
  
### Land  
  
Podpis metody:  
  
**Void Land()**  
  
Popis:  
  
**(Gargoyle) Přestane létat pokud létáš.**  
  
Příklad:  
  
```python  
Land()  
```  
  
### SetAbility  
  
Podpis metody:  
  
**Void SetAbility(System.String, System.String)**  
  
#### Parametry  
* ability: Název schopnosti, "primary", "secondary", "stun" nebo "disarm".  
* onoff: "on" nebo "off". (Volitelný)  
  
Popis:  
  
**Nastav schopnost zbraně, parametr "primary" / "secondary".**  
  
Příklad:  
  
```python  
SetAbility("primary")  
```  
  



