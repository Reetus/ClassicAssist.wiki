# Lista komend makr  
Utworzono na 24.06.2020 10:25:36  
Wersja: 0.2.118.188  
Aru (ŁCh)  
  
## Główne  
### Hotkeys  
  
Sygnatura metody:  
  
**Void Hotkeys()**  
  
Opis:  
  
**Włącza lub wyłacza skróty klawiszowe.**  
  
Przykład:  
  
```python  
Hotkeys()  
```  
  
### Info  
  
Sygnatura metody:  
  
**Void Info(System.Object)**  
  
#### Parametry  
* obj: An entity serial in integer or hex format, or an alias string such as "self". (Opcjonalny)  
  
Opis:  
  
**Pokazuje inspektora obiektów dla zadanego aliasu lub seriala. Poprosi o wskazanie jeśli brak parametru.**  
  
Przykład:  
  
```python  
Info("self")  
```  
  
### InvokeVirtue  
  
Sygnatura metody:  
  
**Void InvokeVirtue(System.String)**  
  
#### Parametry  
* virtue: String value - See description for usage. See Also: [Virtues](#Virtues)  
  
Opis:  
  
**Użyj virtue po nazwie.**  
  
Przykład:  
  
```python  
InvokeVirtue("Honor")  
```  
  
### MessageBox  
  
Sygnatura metody:  
  
**Void MessageBox(System.String, System.String)**  
  
#### Parametry  
* title: String value - See description for usage.  
* body: String value - See description for usage.  
  
Opis:  
  
**Pokazuje proste okno z wpisaną nazwą oraz tekstem.**  
  
Przykład:  
  
```python  
MessageBox("title", "message")  
```  
  
### Pause  
  
Sygnatura metody:  
  
**Void Pause(Int32)**  
  
#### Parametry  
* milliseconds: Timeout specified in milliseconds.  
  
Opis:  
  
**Zarzymuje wykonanie makra na podaną liczbę milisekund.**  
  
Przykład:  
  
```python  
Pause(1000)  
```  
  
### Playing  
  
Sygnatura metody:  
  
**Boolean Playing(System.String)**  
  
#### Parametry  
* macroname: Macro name.  
  
Opis:  
  
**Zwraca "true" jeśli makro jest uruchomione, do używania w makrach uruchomionych w tle.**  
  
Przykład:  
  
```python  
if Playing():  
```  
  
### Playing  
  
Sygnatura metody:  
  
**Boolean Playing()**  
  
Opis:  
  
**Zwraca "true" jeśli makro jest uruchomione, do używania w makrach uruchomionych w tle.**  
  
Przykład:  
  
```python  
if Playing():  
```  
  
### PlaySound  
  
Sygnatura metody:  
  
**Void PlaySound(System.Object)**  
  
Opis:  
  
**Odegraj dźwięk po id albo plik .wav**  
  
Przykład:  
  
```python  
PlaySound("Bike Horn.wav")  
```  
  
### Resync  
  
Sygnatura metody:  
  
**Void Resync()**  
  
Opis:  
  
**Wyślij żądanie resynchronizacji do serwera.**  
  
Przykład:  
  
```python  
Resync()  
```  
  
### SetQuietMode  
  
Sygnatura metody:  
  
**Void SetQuietMode(Boolean)**  
  
#### Parametry  
* onoff: "on" or "off".  
  
Opis:  
  
**Ustawia tryb cichy dla makra, dzięki któremu redukuje się liczba komunikatów na wyjścu z makra.**  
  
Przykład:  
  
```python  
SetQuietMode(True)  
```  
  
### SysMessage  
  
Sygnatura metody:  
  
**Void SysMessage(System.String, Int32)**  
  
#### Parametry  
* text: String value - See description for usage.  
* hue: Item Hue or -1 for any. (Opcjonalny)  
  
Opis:  
  
**Wyślij wiadomość tekstową.**  
  
Przykład:  
  
```python  
# default hue
SysMessage("Hello")
# specifying hue
SysMessage("Hello", 35)  
```  
  
### WarMode  
  
Sygnatura metody:  
  
**Void WarMode(System.String)**  
  
#### Parametry  
* onoff: "on" or "off". (Opcjonalny)  
  
Opis:  
  
**Ustawia status trybu walki. Dopuszczalne parametry: "on", "off". Domyślnie ustawione w trybie przełącznika.**  
  
Przykład:  
  
```python  
WarMode("on")  
```  
  



## Types  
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
  
