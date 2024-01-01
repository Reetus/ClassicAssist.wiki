# Lista Comandi per gli Script di ClassicAssist  
Generato il 01/01/2024 09:15:54  
Versione: 0.4.425-prerelease+13.05d6669675767b51088de6f48576f41c52927487  
Tradotto da riin4  
  
## World Map  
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
  



