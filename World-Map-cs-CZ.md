# Seznam příkazů ClassicAssist  
Generováno na 23.02.2024 5:26:45  
Verze: 4.425.11+afa34d892cf6743fed29db4f5b9471b29a5d4b45  
PoodyCZ(Dorchaide)  
  
## Mapa světa  
### AddMapMarker  
  
Podpis metody:  
  
**Void AddMapMarker(System.String, Int32, Int32, Int32, Int32, System.String)**  
  
#### Parametry  
* name: Řetězec reprezentující název, např. "Snoopy".  
* x: Souřadnice X.  
* y: Souřadnice Y.  
* facet: Číslo - viz popisek.  
* zoomlevel: Číslo - viz popisek. (Volitelný)  
* iconname: Řetězec - viz popisek. (Volitelný)  
  
Popis:  
  
**Adds a marker on the world map**  
  
Příklad:  
  
```python  
AddMapMarker("Treasure", 1000, 1000, 0)  
```  
  
### ClearMapMarkers  
  
Podpis metody:  
  
**Void ClearMapMarkers()**  
  
Popis:  
  
**Clears all map markers**  
  
Příklad:  
  
```python  
ClearMapMarkers()  
```  
  
### RemoveMapMarker  
  
Podpis metody:  
  
**Void RemoveMapMarker(System.String)**  
  
#### Parametry  
* name: Řetězec - viz popisek.  
  
Popis:  
  
**Removes all map markers with the specified name from the world map**  
  
Příklad:  
  
```python  
RemoveMapMarker("Treasure")  
```  
  



