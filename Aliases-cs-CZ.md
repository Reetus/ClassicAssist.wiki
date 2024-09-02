# Seznam příkazů ClassicAssist  
Generováno na 02.09.2024 22:46:13  
Verze: 4.425.19+0c26057dbb7e7e285dbbb7378d1639f9d9112e29  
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
  
### GetPlayerAlias  
  
Podpis metody:  
  
**Int32 GetPlayerAlias(System.String)**  
  
#### Parametry  
* aliasname: Název aliasu.  
  
Popis:  
  
**Gets the value of the given alias name, for the current player.**  
  
Příklad:  
  
```python  
GetPlayerAlias("mount")  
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
  
### PromptPlayerAlias  
  
Podpis metody:  
  
**Int32 PromptPlayerAlias(System.String)**  
  
#### Parametry  
* aliasname: Název aliasu.  
  
Popis:  
  
**Prompt with an in-game target cursor to supply value for given alias name, for the current player.**  
  
Příklad:  
  
```python  
PromptPlayerAlias("mount")  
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
  
### SetPlayerAlias  
  
Podpis metody:  
  
**Void SetPlayerAlias(System.String, System.Object)**  
  
#### Parametry  
* aliasname: Název aliasu.  
* obj: Serial entinty jako číslo nebo hex, nebo alias jako např. "self".  
  
Popis:  
  
**Sets the value of the given alias name, for the current player.**  
  
Příklad:  
  
```python  
SetPlayerAlias("mount", 0x40000001)  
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
  
### UnsetPlayerAlias  
  
Podpis metody:  
  
**Void UnsetPlayerAlias(System.String)**  
  
#### Parametry  
* aliasname: Název aliasu.  
  
Popis:  
  
**Removes the alias name given, for the current player.**  
  
Příklad:  
  
```python  
UnsetPlayerAlias("mount")  
```  
  



