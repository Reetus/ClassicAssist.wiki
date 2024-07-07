# Seznam příkazů ClassicAssist  
Generováno na 07.07.2024 6:11:28  
Verze: 4.425.15+8ee2b137429a554263e456a2b3b4250ffae649f7  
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
  



