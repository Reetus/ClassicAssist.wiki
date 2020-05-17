### Advanced Macro Examples

**Using Linq with Python to cycle through mobiles with a bunch of conditions...** 

```python
import clr
import System
clr.AddReference("System.Core")
clr.ImportExtensions(System.Linq)
from Assistant import Engine

mounts = [0x115, 0xb3]

mount = Engine.Mobiles.Where(lambda m: mounts.Contains(m.ID) 
                                        and m.Distance < 10 
					and not InFriendList(m.Serial) 
					and not InIgnoreList(m.Serial)).FirstOrDefault()

if (mount == None):
	ClearIgnoreList()
	SysMessage('No mount found')
	Stop()

SetEnemy(mount.Serial)
IgnoreObject(mount.Serial)
```
**Using the GumpParser the get the text of the entries in a runebook**



Gump ID / Element position maybe the shard specific.
```python
from Assistant import Engine

def GetRunebookEntries(serial):
	entries = []
	
	UseObject(serial)
	
	if WaitForGump(0x554b87f3, 5000):
		res,gump = Engine.Gumps.GetGump(0x554b87f3)
		
		y = 60
		
		while y <= 165:
			element = gump.Pages[1].GetElementByXY(145, y)
			if element != None and element.Hue != 0:
				entries.append(element.Text)

			y = y + 5
			
		y = 60

		while y <= 165:
			element = gump.Pages[1].GetElementByXY(305, y)
			if element != None and element.Hue != 0:
				entries.append(element.Text)
				
			y = y + 5
			
	return entries

entries = GetRunebookEntries(0x419cbac8)

for x in range(len(entries)):
	SysMessage(entries[x])
```