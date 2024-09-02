# Lista Comandi per gli Script di ClassicAssist  
Generato il 02/09/2024 22:46:13  
Versione: 4.425.19+0c26057dbb7e7e285dbbb7378d1639f9d9112e29  
Tradotto da riin4  
  
## Alias  
### FindAlias  
  
Sintassi del comando:  
  
**Boolean FindAlias(System.String)**  
  
#### Parametri  
* aliasname: Nome Alias.  
  
Descrizione:  
  
**Riporta se un dato alias puo' essere trovato sullo schermo**  
  
Esempio:  
  
```python  
if FindAlias("mount"):  
```  
  
### GetAlias  
  
Sintassi del comando:  
  
**Int32 GetAlias(System.String)**  
  
#### Parametri  
* aliasname: Nome Alias.  
  
Descrizione:  
  
**Aggancia l'alias desiderato**  
  
Esempio:  
  
```python  
GetAlias("mount")  
```  
  
### GetPlayerAlias  
  
Sintassi del comando:  
  
**Int32 GetPlayerAlias(System.String)**  
  
#### Parametri  
* aliasname: Nome Alias.  
  
Descrizione:  
  
**Gets the value of the given alias name, for the current player.**  
  
Esempio:  
  
```python  
GetPlayerAlias("mount")  
```  
  
### PromptAlias  
  
Sintassi del comando:  
  
**Int32 PromptAlias(System.String)**  
  
#### Parametri  
* aliasname: Nome Alias.  
  
Descrizione:  
  
**Richiedi con un cursore target nel gioco per creare/sostituire un alias**  
  
Esempio:  
  
```python  
PromptAlias("mount")  
```  
  
### PromptMacroAlias  
  
Sintassi del comando:  
  
**Int32 PromptMacroAlias(System.String)**  
  
#### Parametri  
* aliasname: Nome Alias.  
  
Descrizione:  
  
**Apri un target in game per fornire il nome di un Alias, l'Alias sara valido solo per la macro corrente.**  
  
Esempio:  
  
```python  
PromptMacroAlias("mount")  
```  
  
### PromptPlayerAlias  
  
Sintassi del comando:  
  
**Int32 PromptPlayerAlias(System.String)**  
  
#### Parametri  
* aliasname: Nome Alias.  
  
Descrizione:  
  
**Prompt with an in-game target cursor to supply value for given alias name, for the current player.**  
  
Esempio:  
  
```python  
PromptPlayerAlias("mount")  
```  
  
### SetAlias  
  
Sintassi del comando:  
  
**Void SetAlias(System.String, System.Object)**  
  
#### Parametri  
* aliasname: Nome Alias.  
* obj: Un'entità seriale in formato intero o esadecimale o una stringa alias come "self".  
  
Descrizione:  
  
**Crea/sostituisci un alias con un seriale specifico**  
  
Esempio:  
  
```python  
SetAlias("mount", 0x40000001")  
```  
  
### SetMacroAlias  
  
Sintassi del comando:  
  
**Void SetMacroAlias(System.String, System.Object)**  
  
#### Parametri  
* aliasname: Nome Alias.  
* obj: Un'entità seriale in formato intero o esadecimale o una stringa alias come "self".  
  
Descrizione:  
  
**Crea/sostituisci un alias con un seriale specifico, l'alias è valido solo per lo script corrente**  
  
Esempio:  
  
```python  
SetMacroAlias("mount", 0x40000001")  
```  
  
### SetPlayerAlias  
  
Sintassi del comando:  
  
**Void SetPlayerAlias(System.String, System.Object)**  
  
#### Parametri  
* aliasname: Nome Alias.  
* obj: Un'entità seriale in formato intero o esadecimale o una stringa alias come "self".  
  
Descrizione:  
  
**Sets the value of the given alias name, for the current player.**  
  
Esempio:  
  
```python  
SetPlayerAlias("mount", 0x40000001)  
```  
  
### UnsetAlias  
  
Sintassi del comando:  
  
**Void UnsetAlias(System.String)**  
  
#### Parametri  
* aliasname: Nome Alias.  
  
Descrizione:  
  
**Rimuovi un alias**  
  
Esempio:  
  
```python  
UnsetAlias("mount")  
```  
  
### UnsetPlayerAlias  
  
Sintassi del comando:  
  
**Void UnsetPlayerAlias(System.String)**  
  
#### Parametri  
* aliasname: Nome Alias.  
  
Descrizione:  
  
**Removes the alias name given, for the current player.**  
  
Esempio:  
  
```python  
UnsetPlayerAlias("mount")  
```  
  



