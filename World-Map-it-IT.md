# Lista Comandi per gli Script di ClassicAssist  
Generato il 28/07/2026 13:59:43  
Versione: 5.0.3+69e86c4ecfd935702fb8300e3b119a1f13a3e7ef  
Tradotto da riin4  
  
## Mappa del mondo  
### AddMapMarker  
  
Sintassi del comando:  
  
**Void AddMapMarker(System.String, Int32, Int32, Int32, Int32, System.String)**  
  
#### Parametri  
* name: Stringa che rappresenta un nome. Per esempio "Snoopy".  
* x: X Coordinate.  
* y: Y Coordinate.  
* facet: Valore intero: vedere la descrizione per l'utilizzo.  
* zoomlevel: Valore intero: vedere la descrizione per l'utilizzo. (Opzionale)  
* iconname: Valore stringa: vedere la descrizione per l'utilizzo. (Opzionale)  
  
Descrizione:  
  
**Adds a marker on the world map**  
  
Esempio:  
  
```python  
AddMapMarker("Treasure", 1000, 1000, 0)  
```  
  
### ClearMapMarkers  
  
Sintassi del comando:  
  
**Void ClearMapMarkers()**  
  
Descrizione:  
  
**Clears all map markers**  
  
Esempio:  
  
```python  
ClearMapMarkers()  
```  
  
### RemoveMapMarker  
  
Sintassi del comando:  
  
**Void RemoveMapMarker(System.String)**  
  
#### Parametri  
* name: Valore stringa: vedere la descrizione per l'utilizzo.  
  
Descrizione:  
  
**Removes all map markers with the specified name from the world map**  
  
Esempio:  
  
```python  
RemoveMapMarker("Treasure")  
```  
  



