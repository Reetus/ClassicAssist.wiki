# Lista Comandi per gli Script di ClassicAssist  
Generato il 20/06/2020 08:24:20  
Versione: 0.2.114.185  
Tradotto da riin4  
  
## Messaggi  
### AllyMsg  
  
Sintassi del comando:  
  
**Void AllyMsg(System.String)**  
  
#### Parameters  
* message: String value - See description for usage.  
  
Descrizione:  
  
**Invia un messaggio nella Chat Ally**  
  
Esempio:  
  
```python  
AllyMsg("alert")  
```  
  
### CancelPrompt  
  
Sintassi del comando:  
  
**Void CancelPrompt()**  
  
Descrizione:  
  
**Cancella un prompt aperto di sistema**  
  
Esempio:  
  
```python  
CancelPrompt()  
```  
  
### ChatMsg  
  
Sintassi del comando:  
  
**Void ChatMsg(System.String)**  
  
#### Parameters  
* message: String value - See description for usage.  
  
Descrizione:  
  
**Invia un messaggio in chat.**  
  
Esempio:  
  
```python  
ChatMsg("Mary had a little lamb")  
```  
  
### EmoteMsg  
  
Sintassi del comando:  
  
**Void EmoteMsg(System.String)**  
  
#### Parameters  
* message: String value - See description for usage.  
  
Descrizione:  
  
**Invia un messaggio Emote**  
  
Esempio:  
  
```python  
EmoteMsg("hi")  
```  
  
### GuildMsg  
  
Sintassi del comando:  
  
**Void GuildMsg(System.String)**  
  
#### Parameters  
* message: String value - See description for usage.  
  
Descrizione:  
  
**Invia un messaggio nella Chat Guild**  
  
Esempio:  
  
```python  
GuildMsg("alert")  
```  
  
### HeadMsg  
  
Sintassi del comando:  
  
**Void HeadMsg(System.String, System.Object, Int32)**  
  
#### Parameters  
* message: String value - See description for usage.  
* obj: An entity serial in integer or hex format, or an alias string such as "self". (Optional)  
* hue: Item Hue or -1 for any. (Optional)  
  
Descrizione:  
  
**Fai apparire del testo sopra un mobile / alias / seriale (gli altri player non lo vedranno)**  
  
Esempio:  
  
```python  
HeadMsg("hi", "backpack")  
```  
  
### Msg  
  
Sintassi del comando:  
  
**Void Msg(System.String, Int32)**  
  
#### Parameters  
* message: String value - See description for usage.  
* hue: Item Hue or -1 for any. (Optional)  
  
Descrizione:  
  
**Scrivi in game**  
  
Esempio:  
  
```python  
Msg("hi")  
```  
  
### PartyMsg  
  
Sintassi del comando:  
  
**Void PartyMsg(System.String)**  
  
#### Parameters  
* message: String value - See description for usage.  
  
Descrizione:  
  
**Invia un messaggio nella Chat Party**  
  
Esempio:  
  
```python  
PartyMsg("alert")  
```  
  
### PromptMsg  
  
Sintassi del comando:  
  
**Void PromptMsg(System.String)**  
  
#### Parameters  
* message: String value - See description for usage.  
  
Descrizione:  
  
**Rispondi automaticamente alle domande di sistema (per esempio: "Enter a new rune name..")**  
  
Esempio:  
  
```python  
PromptMsg("hello")  
```  
  
### WaitForPrompt  
  
Sintassi del comando:  
  
**Boolean WaitForPrompt(Int32)**  
  
#### Parameters  
* timeout: Timeout specified in milliseconds.  
  
Descrizione:  
  
**Attendi che una domanda di sistema venga posta**  
  
Esempio:  
  
```python  
WaitForPrompt(5000)  
```  
  
### WhisperMsg  
  
Sintassi del comando:  
  
**Void WhisperMsg(System.String)**  
  
#### Parameters  
* message: String value - See description for usage.  
  
Descrizione:  
  
**Invia un messaggio Whisper**  
  
Esempio:  
  
```python  
WhisperMsg("hi")  
```  
  
### YellMsg  
  
Sintassi del comando:  
  
**Void YellMsg(System.String)**  
  
#### Parameters  
* message: String value - See description for usage.  
  
Descrizione:  
  
**Invia un messaggio Yell**  
  
Esempio:  
  
```python  
YellMsg("hi")  
```  
  



