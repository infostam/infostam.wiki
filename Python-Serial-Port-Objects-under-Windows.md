
### How to list Ports and/or Modem under Windows?

The [Python Serial Port Extension for Win32, OSX, Linux, BSD, Jython, IronPython](https://github.com/pyserial/pyserial) encapsulates the access for the serial port.

<br>

The `serial.tools.list_ports` module can be executed to get a list of ports.

It also contains the `comports` functions which returns a list of `ListPortInfo` objects.

However, `comports` will return both `Ports` and `Modem` objects/items together in no particular order.

With a small additional code snippet it is possible to filter for `Ports` or `Modem` class only.

<br>

```python
from serial.tools.list_ports   import comports
from serial.tools              import list_ports_windows

# comports() considers 'Ports' and 'Modem' Classes
SetupDiClassGuidsFromName = list_ports_windows.SetupDiClassGuidsFromName

# List 'Ports' only
list_ports_windows.SetupDiClassGuidsFromName = lambda ClassName, ClassGuidList, ClassGuidListSize, RequiredSize : \
SetupDiClassGuidsFromName("" if ClassName == "Modem" else ClassName, ClassGuidList, ClassGuidListSize, RequiredSize)

ports = comports()
for port, desc, hwid in sorted(ports):
     print(" - {}: {} [{}]".format(port, desc, hwid))
```

Which results
```
 - COM8: SAMSUNG Mobile USB Serial Port  (COM8) [USB VID:PID=04E8:685D SER=RFCTA117BFE LOCATION=1-11.11]
 - COM9: SAMSUNG Mobile USB Serial Port  (COM9) [USB VID:PID=04E8:685D SER=RFCTA117BFE LOCATION=1-11.11]
```

The complete unfiltered list is
```
 - COM7: SAMSUNG Mobile USB Modem #3 [USB VID:PID=04E8:685D SER=RFCTA117BFE LOCATION=1-11.11]
 - COM8: SAMSUNG Mobile USB Serial Port  (COM8) [USB VID:PID=04E8:685D SER=RFCTA117BFE LOCATION=1-11.11]
 - COM9: SAMSUNG Mobile USB Serial Port  (COM9) [USB VID:PID=04E8:685D SER=RFCTA117BFE LOCATION=1-11.11]
```

<br>

<sup><b>Note:</b> A Samsung S22 Ultra mobile device was used for this example.</sup>

