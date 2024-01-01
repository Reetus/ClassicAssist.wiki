# Seznam příkazů ClassicAssist  
Generováno na 01.01.2024 9:45:01  
Verze: 0.4.425-prerelease+13.05d6669675767b51088de6f48576f41c52927487  
PoodyCZ(Dorchaide)  
  
## Hlavní  
### BringClientWindowToFront  
  
Podpis metody:  
  
**Void BringClientWindowToFront()**  
  
Popis:  
  
**Bring client window to front**  
  
Příklad:  
  
```python  
BringClientWindowToFront()  
```  
  
### DisplayQuestPointer  
  
Podpis metody:  
  
**Void DisplayQuestPointer(Int32, Int32, Boolean)**  
  
#### Parametry  
* x: Souřadnice X.  
* y: Souřadnice Y.  
* enabled: True/False hodnota, viz popis. (Volitelný)  
  
Popis:  
  
**Zobrazí směrovou šipku k daným souřadnicím**  
  
Příklad:  
  
```python  
# Přidá šipku
DisplayQuestPointer(1000, 1000, True)
Pause(2000)
# Odebere šipku
DisplayQuestPointer(1000, 1000, False)  
```  
  
### HideEntity  
  
Podpis metody:  
  
**Void HideEntity(System.Object)**  
  
#### Parametry  
* obj: Serial entinty jako číslo nebo hex, nebo alias jako např. "self".  
  
Popis:  
  
**Odstraní předmět / postavu z obrazovky**  
  
Příklad:  
  
```python  
ClearIgnoreList()
# Skryje všechny mrtvoly na obrazovce
while FindType(0x2006):
 HideEntity('found')
 IgnoreObject('found')  
```  
  
### Hotkeys  
  
Podpis metody:  
  
**Void Hotkeys(System.String)**  
  
#### Parametry  
* onoff: "on" nebo "off". (Volitelný)  
  
Popis:  
  
**Zapne nebo vypne klávesové zkratky.**  
  
Příklad:  
  
```python  
Hotkeys()  
```  
  
### Info  
  
Podpis metody:  
  
**Void Info(System.Object)**  
  
#### Parametry  
* obj: Serial entinty jako číslo nebo hex, nebo alias jako např. "self". (Volitelný)  
  
Popis:  
  
**Zobrazí inspektora objektů pro daný serial / alias, vyzve k výběru ve hře pokud není žádný předán.**  
  
Příklad:  
  
```python  
Info("self")  
```  
  
### InvokeVirtue  
  
Podpis metody:  
  
**Void InvokeVirtue(System.String)**  
  
#### Parametry  
* virtue: Řetězec - viz popisek. Viz také: [Virtues](#Virtues)  
  
Popis:  
  
**Použije danou virtue.**  
  
Příklad:  
  
```python  
InvokeVirtue("Honor")  
```  
  
### Logout  
  
Podpis metody:  
  
**Void Logout()**  
  
Popis:  
  
**Odpojí tě od serveru a vrátí na přihlašovací obrazovku**  
  
Příklad:  
  
```python  
Logout()  
```  
  
### MessageBox  
  
Podpis metody:  
  
**Void MessageBox(System.String, System.String)**  
  
#### Parametry  
* title: Řetězec - viz popisek.  
* body: Řetězec - viz popisek.  
  
Popis:  
  
**Zobrazí jednoduché okno se nadpisem a zprávou.**  
  
Příklad:  
  
```python  
MessageBox("title", "message")  
```  
  
### OpenECV  
  
Podpis metody:  
  
**Void OpenECV(System.Object)**  
  
#### Parametry  
* obj: Serial entinty jako číslo nebo hex, nebo alias jako např. "self".  
  
Popis:  
  
**Open entity collection viewer for specified container serial/alias**  
  
Příklad:  
  
```python  
OpenECV('backpack')  
```  
  
### Pause  
  
Podpis metody:  
  
**Void Pause(Int32)**  
  
#### Parametry  
* milliseconds: Časový limit v milisekundách.  
  
Popis:  
  
**Pozastaví provádění makra po dobu danou v milisekundách.**  
  
Příklad:  
  
```python  
Pause(1000)  
```  
  
### Playing  
  
Podpis metody:  
  
**Boolean Playing(System.String)**  
  
#### Parametry  
* macroname: Název makra.  
  
Popis:  
  
**Vrátí True pokud makro běží, zejména pro makra na pozadí.**  
  
Příklad:  
  
```python  
if Playing():  
```  
  
### Playing  
  
Podpis metody:  
  
**Boolean Playing()**  
  
Popis:  
  
**Vrátí True pokud makro běží, zejména pro makra na pozadí.**  
  
Příklad:  
  
```python  
if Playing():  
```  
  
### PlaySound  
  
Podpis metody:  
  
**Void PlaySound(System.Object, Boolean)**  
  
Popis:  
  
**Přehraje zvuk podle ID nebo názvu .wav souboru.**  
  
Příklad:  
  
```python  
PlaySound("Bike Horn.wav")  
```  
  
### Quit  
  
Podpis metody:  
  
**Void Quit()**  
  
Popis:  
  
**Zavře klienta**  
  
Příklad:  
  
```python  
Quit()  
```  
  
### Resync  
  
Podpis metody:  
  
**Void Resync()**  
  
Popis:  
  
**Odešle serveru žádost o resynchronizaci.**  
  
Příklad:  
  
```python  
Resync()  
```  
  
### SetAutologin  
  
Podpis metody:  
  
**Void SetAutologin(Boolean, System.String, Int32, Int32)**  
  
Popis:  
  
**Configures autologin settings**  
  
Příklad:  
  
```python  
SetAutologin(False)  
```  
  
### SetQuietMode  
  
Podpis metody:  
  
**Void SetQuietMode(Boolean)**  
  
#### Parametry  
* onoff: "on" nebo "off".  
  
Popis:  
  
**Nastaví tichý mód na True/False, True sníží množství systémových zpráv makra na minimum.**  
  
Příklad:  
  
```python  
SetQuietMode(True)  
```  
  
### Snapshot  
  
Podpis metody:  
  
**System.ValueTuple`2[System.Boolean,System.String] Snapshot(Int32, System.Nullable`1[System.Boolean], System.String)**  
  
#### Parametry  
* delay: Číslo - viz popisek. (Volitelný)  
* fullscreen: True/False hodnota, viz popis. (Volitelný)  
* filename: Řetězec - viz popisek. (Volitelný)  
  
Popis:  
  
**Udělá screenshot okna**  
  
Příklad:  
  
```python  
# Jen herní okno, žádná prodleva, výchozí název souboru
Snapshot()

# Celé okno klienta, 3 sekundy prodleva, výchozí název souboru
Snapshot(3000, True)

# Jen herní okno, žádná prodleva, vlastní název souboru
Snapshot(0, False, "screenshot.png")  
```  
  
### SysMessage  
  
Podpis metody:  
  
**Void SysMessage(System.String, Int32)**  
  
#### Parametry  
* text: Řetězec - viz popisek.  
* hue: Barva předmětu nebo -1 pro libovolnou. (Volitelný)  
  
Popis:  
  
**Odešle systémovou zprávu.**  
  
Příklad:  
  
```python  
# výchozí barva
SysMessage("Hello")
# upřesnění barvy
SysMessage("Hello", 35)  
```  
  
### WarMode  
  
Podpis metody:  
  
**Void WarMode(System.String)**  
  
#### Parametry  
* onoff: "on" nebo "off". (Volitelný)  
  
Popis:  
  
**Nastaví bojový mód, parametry "on", "off" a "toggle", výchozí "toggle" pokud není žádný předán.**  
  
Příklad:  
  
```python  
WarMode("on")  
```  
  



## Typy  
### Virtues  
* None  
* Honor  
* Sacrafice  
* Valor  
* Compassion  
* Honesty  
* Humility  
* Justice  
* Spirituality  
  
