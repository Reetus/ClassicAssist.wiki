# Lista komend makr  
Utworzono na 23.02.2024 05:26:45  
Wersja: 4.425.11+afa34d892cf6743fed29db4f5b9471b29a5d4b45  
Aru (ŁCh)  
  
## Aliasy  
### FindAlias  
  
Sygnatura metody:  
  
**Boolean FindAlias(System.String)**  
  
#### Parametry  
* aliasname: Nazwa aliasu.  
  
Opis:  
  
**Zwraca "true" jeśli podany alias zostanie znaleziony na ekranie. Zwraca false w przypadku nie znalezienia.**  
  
Przykład:  
  
```python  
if FindAlias("mount"):  
```  
  
### GetAlias  
  
Sygnatura metody:  
  
**Int32 GetAlias(System.String)**  
  
#### Parametry  
* aliasname: Nazwa aliasu.  
  
Opis:  
  
**Zwraca wartość podanego aliasu.**  
  
Przykład:  
  
```python  
GetAlias("mount")  
```  
  
### PromptAlias  
  
Sygnatura metody:  
  
**Int32 PromptAlias(System.String)**  
  
#### Parametry  
* aliasname: Nazwa aliasu.  
  
Opis:  
  
**Wybiera za pomocą wbudowego w grę kursora szukania i przypisuje do podanego aliasu.**  
  
Przykład:  
  
```python  
PromptAlias("mount")  
```  
  
### PromptMacroAlias  
  
Sygnatura metody:  
  
**Int32 PromptMacroAlias(System.String)**  
  
#### Parametry  
* aliasname: Nazwa aliasu.  
  
Opis:  
  
**Prompt with an in-game target cursor to supply value for given alias name, alias is valid only in the current macro.**  
  
Przykład:  
  
```python  
PromptMacroAlias("mount")  
```  
  
### SetAlias  
  
Sygnatura metody:  
  
**Void SetAlias(System.String, System.Object)**  
  
#### Parametry  
* aliasname: Nazwa aliasu.  
* obj: identyfikator lub liczba lub hex albo alias np 'self'.  
  
Opis:  
  
**Ustawia wartość podanego aliasu.**  
  
Przykład:  
  
```python  
SetAlias("mount", 0x40000001)  
```  
  
### SetMacroAlias  
  
Sygnatura metody:  
  
**Void SetMacroAlias(System.String, System.Object)**  
  
#### Parametry  
* aliasname: Nazwa aliasu.  
* obj: identyfikator lub liczba lub hex albo alias np 'self'.  
  
Opis:  
  
**Ustawia wartość podanego aliasu w obrębie skryptu.**  
  
Przykład:  
  
```python  
SetMacroAlias("mount", 0x40000001)  
```  
  
### UnsetAlias  
  
Sygnatura metody:  
  
**Void UnsetAlias(System.String)**  
  
#### Parametry  
* aliasname: Nazwa aliasu.  
  
Opis:  
  
**Usuwa podany alias.**  
  
Przykład:  
  
```python  
UnsetAlias("mount")  
```  
  



