# Seznam příkazů ClassicAssist  
Generováno na 11.10.2026 19:51:01  
Verze: 5.0.6+96f220b408dc395962286743be8b64f80ce2fd9a  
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
  



