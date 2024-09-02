# Seznam příkazů ClassicAssist  
Generováno na 02.09.2024 22:46:13  
Verze: 4.425.19+0c26057dbb7e7e285dbbb7378d1639f9d9112e29  
PoodyCZ(Dorchaide)  
  
## Zprávy  
### AllyMsg  
  
Podpis metody:  
  
**Void AllyMsg(System.String)**  
  
#### Parametry  
* message: Řetězec - viz popisek.  
  
Popis:  
  
**Odešle zprávu do chatu aliance.**  
  
Příklad:  
  
```python  
AllyMsg("alert")  
```  
  
### CancelPrompt  
  
Podpis metody:  
  
**Void CancelPrompt()**  
  
Popis:  
  
**Zruší aktuální dotaz kurzorem.**  
  
Příklad:  
  
```python  
CancelPrompt()  
```  
  
### EmoteMsg  
  
Podpis metody:  
  
**Void EmoteMsg(System.String)**  
  
#### Parametry  
* message: Řetězec - viz popisek.  
  
Popis:  
  
**Odešle zprávu jako emote.**  
  
Příklad:  
  
```python  
EmoteMsg("hi")  
```  
  
### GetText  
  
Podpis metody:  
  
**System.ValueTuple`2[System.Boolean,System.String] GetText(System.String, Int32)**  
  
#### Parametry  
* prompt: Řetězec - viz popisek.  
* timeout: Časový limit v milisekundách. (Volitelný)  
  
Popis:  
  
**Odešle dotaz na zadání textu ve hře a vrátí zadaný text**  
  
Příklad:  
  
```python  
res, name = GetText("Jméno?", 10000)

if res:
 Rename(0xc1b, name)  
```  
  
### GuildMsg  
  
Podpis metody:  
  
**Void GuildMsg(System.String)**  
  
#### Parametry  
* message: Řetězec - viz popisek.  
  
Popis:  
  
**Odešle zprávu do chatu cechu.**  
  
Příklad:  
  
```python  
GuildMsg("alert")  
```  
  
### HeadMsg  
  
Podpis metody:  
  
**Void HeadMsg(System.String, System.Object, Int32)**  
  
#### Parametry  
* message: Řetězec - viz popisek.  
* obj: Serial entinty jako číslo nebo hex, nebo alias jako např. "self". (Volitelný)  
* hue: Barva předmětu nebo -1 pro libovolnou. (Volitelný)  
  
Popis:  
  
**Zobrazí zprávu nad danou postavou nebo předmětem.**  
  
Příklad:  
  
```python  
HeadMsg("hi", "backpack")  
```  
  
### ChatMsg  
  
Podpis metody:  
  
**Void ChatMsg(System.String)**  
  
#### Parametry  
* message: Řetězec - viz popisek.  
  
Popis:  
  
**Odešle zprávu do chatu.**  
  
Příklad:  
  
```python  
ChatMsg("Mary had a little lamb")  
```  
  
### Msg  
  
Podpis metody:  
  
**Void Msg(System.String, Int32)**  
  
#### Parametry  
* message: Řetězec - viz popisek.  
* hue: Barva předmětu nebo -1 pro libovolnou. (Volitelný)  
  
Popis:  
  
**Odešle zprávu jako řeč.**  
  
Příklad:  
  
```python  
Msg("hi")  
```  
  
### PartyMsg  
  
Podpis metody:  
  
**Void PartyMsg(System.String)**  
  
#### Parametry  
* message: Řetězec - viz popisek.  
  
Popis:  
  
**Odešle zprávu do chatu družiny.**  
  
Příklad:  
  
```python  
PartyMsg("alert")  
```  
  
### PromptMsg  
  
Podpis metody:  
  
**Void PromptMsg(System.String)**  
  
#### Parametry  
* message: Řetězec - viz popisek.  
  
Popis:  
  
**Odešle zprávu jako odpověď na dotaz.**  
  
Příklad:  
  
```python  
PromptMsg("hello")  
```  
  
### WaitForPrompt  
  
Podpis metody:  
  
**Boolean WaitForPrompt(Int32)**  
  
#### Parametry  
* timeout: Časový limit v milisekundách.  
  
Popis:  
  
**Vyčká danou dobu na dotaz.**  
  
Příklad:  
  
```python  
WaitForPrompt(5000)  
```  
  
### WhisperMsg  
  
Podpis metody:  
  
**Void WhisperMsg(System.String)**  
  
#### Parametry  
* message: Řetězec - viz popisek.  
  
Popis:  
  
**Odešle zprávu jako šepot.**  
  
Příklad:  
  
```python  
WhisperMsg("hi")  
```  
  
### YellMsg  
  
Podpis metody:  
  
**Void YellMsg(System.String)**  
  
#### Parametry  
* message: Řetězec - viz popisek.  
  
Popis:  
  
**Odešle zprávu jako křik.**  
  
Příklad:  
  
```python  
YellMsg("hi")  
```  
  



