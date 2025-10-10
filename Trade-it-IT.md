# Lista Comandi per gli Script di ClassicAssist  
Generato il 10/10/2025 06:17:57  
Versione: 4.5.7+305d227d479037f01fed4ad117f8ab18eee84b80  
Tradotto da riin4  
  
## Trade  
### TradeAccept  
  
Sintassi del comando:  
  
**Void TradeAccept()**  
  
Descrizione:  
  
**Accetta la finestra di Trade**  
  
Esempio:  
  
```python  
TradeAccept()  
```  
  
### TradeClose  
  
Sintassi del comando:  
  
**Void TradeClose()**  
  
Descrizione:  
  
**Chiudi la finestra di Trade**  
  
Esempio:  
  
```python  
TradeClose()  
```  
  
### TradeCurrency  
  
Sintassi del comando:  
  
**Void TradeCurrency(Int32, Int32)**  
  
Descrizione:  
  
**Imposta un ammontare di oro e platino nella finestra di Trade (per Shard supportati)**  
  
Esempio:  
  
```python  
TradeCurrency(60000, 1)  
```  
  
### TradeReject  
  
Sintassi del comando:  
  
**Void TradeReject()**  
  
Descrizione:  
  
**Rifiuta (spunta) la finestra di Trade**  
  
Esempio:  
  
```python  
TradeReject()  
```  
  
### WaitForTradeWindow  
  
Sintassi del comando:  
  
**Boolean WaitForTradeWindow(Int32)**  
  
#### Parametri  
* timeout: Timeout specificato in millisecondi. (Opzionale)  
  
Descrizione:  
  
**Attendi per un dato ammontare di tempo la finestra di Trade. -1 per attesa infinita**  
  
Esempio:  
  
```python  
WaitForTradeWindow(5000)  
```  
  



