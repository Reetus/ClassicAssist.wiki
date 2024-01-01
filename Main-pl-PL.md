# Lista komend makr  
Utworzono na 01.01.2024 09:15:54  
Wersja: 0.4.425-prerelease+13.05d6669675767b51088de6f48576f41c52927487  
Aru (ŁCh)  
  
## Główne  
### BringClientWindowToFront  
  
Sygnatura metody:  
  
**Void BringClientWindowToFront()**  
  
Opis:  
  
**Bring client window to front**  
  
Przykład:  
  
```python  
BringClientWindowToFront()  
```  
  
### DisplayQuestPointer  
  
Sygnatura metody:  
  
**Void DisplayQuestPointer(Int32, Int32, Boolean)**  
  
#### Parametry  
* x: Koordynata X.  
* y: Koordynata Y.  
* enabled: Wartość True/False - zobacz opis, aby zobaczyć użycie. (Opcjonalny)  
  
Opis:  
  
**Pokaż wskaźnik dla podanych koordynatów**  
  
Przykład:  
  
```python  
# add pointer
DisplayQuestPointer(1000, 1000, True)
Pause(2000)
# remove pointer
DisplayQuestPointer(1000, 1000, False)  
```  
  
### HideEntity  
  
Sygnatura metody:  
  
**Void HideEntity(System.Object)**  
  
#### Parametry  
* obj: identyfikator lub liczba lub hex albo alias np 'self'.  
  
Opis:  
  
**Usuwa przedmiot/obiekt mobile z ekranu**  
  
Przykład:  
  
```python  
ClearIgnoreList()
#Ukrycie wszystkich zwłok na ekranie
while FindType(0x2006):
 HideEntity('found')
 IgnoreObject('found')  
```  
  
### Hotkeys  
  
Sygnatura metody:  
  
**Void Hotkeys(System.String)**  
  
#### Parametry  
* onoff: "on" lub "off". (Opcjonalny)  
  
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
* obj: identyfikator lub liczba lub hex albo alias np 'self'. (Opcjonalny)  
  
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
* virtue: Zmienna typu string - zobacz opis, aby zobaczyć użycie. Zobacz też: [Virtues](#Virtues)  
  
Opis:  
  
**Użyj virtue po nazwie.**  
  
Przykład:  
  
```python  
InvokeVirtue("Honor")  
```  
  
### Logout  
  
Sygnatura metody:  
  
**Void Logout()**  
  
Opis:  
  
**Odłacza od serwera (zamknięcie połączenia) oraz wraca do ekranu logowania**  
  
Przykład:  
  
```python  
Logout()  
```  
  
### MessageBox  
  
Sygnatura metody:  
  
**Void MessageBox(System.String, System.String)**  
  
#### Parametry  
* title: Zmienna typu string - zobacz opis, aby zobaczyć użycie.  
* body: Zmienna typu string - zobacz opis, aby zobaczyć użycie.  
  
Opis:  
  
**Pokazuje proste okno z wpisaną nazwą oraz tekstem.**  
  
Przykład:  
  
```python  
MessageBox("title", "message")  
```  
  
### OpenECV  
  
Sygnatura metody:  
  
**Void OpenECV(System.Object)**  
  
#### Parametry  
* obj: identyfikator lub liczba lub hex albo alias np 'self'.  
  
Opis:  
  
**Open entity collection viewer for specified container serial/alias**  
  
Przykład:  
  
```python  
OpenECV('backpack')  
```  
  
### Pause  
  
Sygnatura metody:  
  
**Void Pause(Int32)**  
  
#### Parametry  
* milliseconds: Timeout w milisekundach.  
  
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
* macroname: Nazwa makra.  
  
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
  
**Void PlaySound(System.Object, Boolean)**  
  
Opis:  
  
**Odegraj dźwięk po id albo plik .wav**  
  
Przykład:  
  
```python  
PlaySound("Bike Horn.wav")  
```  
  
### Quit  
  
Sygnatura metody:  
  
**Void Quit()**  
  
Opis:  
  
**Zamyka klienta**  
  
Przykład:  
  
```python  
Quit()  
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
  
### SetAutologin  
  
Sygnatura metody:  
  
**Void SetAutologin(Boolean, System.String, Int32, Int32)**  
  
Opis:  
  
**Configures autologin settings**  
  
Przykład:  
  
```python  
SetAutologin(False)  
```  
  
### SetQuietMode  
  
Sygnatura metody:  
  
**Void SetQuietMode(Boolean)**  
  
#### Parametry  
* onoff: "on" lub "off".  
  
Opis:  
  
**Ustawia tryb cichy dla makra, dzięki któremu redukuje się liczba komunikatów na wyjścu z makra.**  
  
Przykład:  
  
```python  
SetQuietMode(True)  
```  
  
### Snapshot  
  
Sygnatura metody:  
  
**System.ValueTuple`2[System.Boolean,System.String] Snapshot(Int32, System.Nullable`1[System.Boolean], System.String)**  
  
#### Parametry  
* delay: Zmianna typu integer - zobacz opis, aby zobaczyć użycie. (Opcjonalny)  
* fullscreen: Wartość True/False - zobacz opis, aby zobaczyć użycie. (Opcjonalny)  
* filename: Zmienna typu string - zobacz opis, aby zobaczyć użycie. (Opcjonalny)  
  
Opis:  
  
**Zrób zrzut ekranu**  
  
Przykład:  
  
```python  
#Wykonanie zrzutu samego klienta, brak opóźnienia, domyślna nazwa pliku
Snapshot()

#Wykonanie zrzutu pełnego ekranu, 3 sekundy opóźnienia, domyślna nazwa pliku
Snapshot(3000, True)

#Wykonanie zrzutu samego klienta, brak opóźnienia, zdefiniowana nazwa pliku
Snapshot(0, False, "screenshot.png")  
```  
  
### SysMessage  
  
Sygnatura metody:  
  
**Void SysMessage(System.String, Int32)**  
  
#### Parametry  
* text: Zmienna typu string - zobacz opis, aby zobaczyć użycie.  
* hue: Kolor przedmiotu (-1 jeśli jakikolwiek). (Opcjonalny)  
  
Opis:  
  
**Wyślij wiadomość tekstową.**  
  
Przykład:  
  
```python  
# domyślny kolor 
SysMessage("Hello")
# zdefiniowany kolor
SysMessage("Hello", 35)  
```  
  
### WarMode  
  
Sygnatura metody:  
  
**Void WarMode(System.String)**  
  
#### Parametry  
* onoff: "on" lub "off". (Opcjonalny)  
  
Opis:  
  
**Ustawia status trybu walki. Dopuszczalne parametry: "on", "off". Domyślnie ustawione w trybie przełącznika.**  
  
Przykład:  
  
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
  
