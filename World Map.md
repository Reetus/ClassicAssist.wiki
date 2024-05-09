# ClassicAssist Macro Commands  
Generated on 5/9/2024 12:24:17 AM  
Version: 4.425.13+ec903d9ae47294d42ca94f5d8d0c3ab85e62d61c  
  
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
  



