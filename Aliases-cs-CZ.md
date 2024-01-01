# Seznam příkazů ClassicAssist  
Generováno na 01.01.2024 9:15:54  
Verze: 0.4.425-prerelease+13.05d6669675767b51088de6f48576f41c52927487  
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
  



