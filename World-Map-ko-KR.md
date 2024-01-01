# 클래식어시스트 매크로 명령어  
생성된 2024-01-01 오전 9:45:01  
버전: 0.4.425-prerelease+13.05d6669675767b51088de6f48576f41c52927487  
Translated by Mark Hunt & Andy H.  
  
## World Map  
### AddMapMarker  
  
메서드 시그니처:  
  
**Void AddMapMarker(System.String, Int32, Int32, Int32, Int32, System.String)**  
  
#### 파라미터  
* name: 이름을 나타내는 문자열, 예시) "Snoopy".  
* x: X 좌표.  
* y: Y 좌표.  
* facet: 정수 값 - 사용 방법에 대한 설명을 보세요.  
* zoomlevel: 정수 값 - 사용 방법에 대한 설명을 보세요. (옵션)  
* iconname: 문자열 값 - 사용 방법에 대한 설명을 보세요. (옵션)  
  
설명:  
  
**Adds a marker on the world map**  
  
예시:  
  
```python  
AddMapMarker("Treasure", 1000, 1000, 0)  
```  
  
### ClearMapMarkers  
  
메서드 시그니처:  
  
**Void ClearMapMarkers()**  
  
설명:  
  
**Clears all map markers**  
  
예시:  
  
```python  
ClearMapMarkers()  
```  
  
### RemoveMapMarker  
  
메서드 시그니처:  
  
**Void RemoveMapMarker(System.String)**  
  
#### 파라미터  
* name: 문자열 값 - 사용 방법에 대한 설명을 보세요.  
  
설명:  
  
**Removes all map markers with the specified name from the world map**  
  
예시:  
  
```python  
RemoveMapMarker("Treasure")  
```  
  



