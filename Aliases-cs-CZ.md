# Seznam příkazů ClassicAssist  
Generováno na 01.01.2024 10:00:19  
Verze: 4.424.0+e5b4002513f442e5527e2d5c09d5411bde38be6e  
PoodyCZ(Dorchaide)  
  
## Aliasy  
### FindAlias  
  
Podpis metody:  
  
**Boolean FindAlias(System.String)**  
  
#### Parametry  
* aliasname: Název aliasu.  
  
Popis:  
  
**Vrátí True pokud se alias nebo serial nachází na herní obrazovce.**  
  
Příklad:  
  
```python  
if FindAlias("mount"):  
```  
  
### GetAlias  
  
Podpis metody:  
  
**Int32 GetAlias(System.String)**  
  
#### Parametry  
* aliasname: Název aliasu.  
  
Popis:  
  
**Získá hodnotu daného aliasu.**  
  
Příklad:  
  
```python  
GetAlias("mount")  
```  
  
### PromptAlias  
  
Podpis metody:  
  
**Int32 PromptAlias(System.String)**  
  
#### Parametry  
* aliasname: Název aliasu.  
  
Popis:  
  
**Vyzve ve hře kurzorem výběr hodnoty pro daný alias.**  
  
Příklad:  
  
```python  
PromptAlias("mount")  
```  
  
### PromptMacroAlias  
  
Podpis metody:  
  
**Int32 PromptMacroAlias(System.String)**  
  
#### Parametry  
* aliasname: Název aliasu.  
  
Popis:  
  
**Vyzve ve hře kurzorem výběr hodnoty pro daný alias, který bude platný pouze v tomto makru.**  
  
Příklad:  
  
```python  
PromptMacroAlias("mount")  
```  
  
### SetAlias  
  
Podpis metody:  
  
**Void SetAlias(System.String, System.Object)**  
  
#### Parametry  
* aliasname: Název aliasu.  
* obj: Serial entinty jako číslo nebo hex, nebo alias jako např. "self".  
  
Popis:  
  
**Nastaví hodnotu pro daný alias.**  
  
Příklad:  
  
```python  
SetAlias("mount", 0x40000001)  
```  
  
### SetMacroAlias  
  
Podpis metody:  
  
**Void SetMacroAlias(System.String, System.Object)**  
  
#### Parametry  
* aliasname: Název aliasu.  
* obj: Serial entinty jako číslo nebo hex, nebo alias jako např. "self".  
  
Popis:  
  
**Nastaví hodnotu pro daný alias, ta je platná pouze pro toto makro.**  
  
Příklad:  
  
```python  
SetMacroAlias("mount", 0x40000001)  
```  
  
### UnsetAlias  
  
Podpis metody:  
  
**Void UnsetAlias(System.String)**  
  
#### Parametry  
* aliasname: Název aliasu.  
  
Popis:  
  
**Odstraní hodnotu daného aliasu.**  
  
Příklad:  
  
```python  
UnsetAlias("mount")  
```  
  



