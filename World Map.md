# ClassicAssist Macro Commands  
Generated on 3/19/2024 8:33:42 AM  
Version: 4.425.12+e316b4a55f92be39a79e5d1c1b442db036c0f1bc  
  
## World Map  
### AddMapMarker  
  
Method Signature:  
  
**Void AddMapMarker(System.String, Int32, Int32, Int32, Int32, System.String)**  
  
#### Parameters  
* name: String representing a name, ie "Snoopy".  
* x: X Coordinate.  
* y: Y Coordinate.  
* facet: Integer value - See description for usage.  
* zoomlevel: Integer value - See description for usage. (Optional)  
* iconname: String value - See description for usage. (Optional)  
  
Description:  
  
**Adds a marker on the world map**  
  
Example:  
  
```python  
AddMapMarker("Treasure", 1000, 1000, 0)  
```  
  
### ClearMapMarkers  
  
Method Signature:  
  
**Void ClearMapMarkers()**  
  
Description:  
  
**Clears all map markers**  
  
Example:  
  
```python  
ClearMapMarkers()  
```  
  
### RemoveMapMarker  
  
Method Signature:  
  
**Void RemoveMapMarker(System.String)**  
  
#### Parameters  
* name: String value - See description for usage.  
  
Description:  
  
**Removes all map markers with the specified name from the world map**  
  
Example:  
  
```python  
RemoveMapMarker("Treasure")  
```  
  



