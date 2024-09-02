# ClassicAssist Macro Commands  
Generated on 9/2/2024 10:46:49 PM  
Version: 4.425.19+0c26057dbb7e7e285dbbb7378d1639f9d9112e29  
  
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
  



