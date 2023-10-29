# CommonExtensionMethod

This class contains some commonly used methods or simply says, I am not sure in which category I should put them. Well, it will contain some general methods of **unity** and **c-sharp**.
***
## Index
* [Log](#Log)
* [GetRandomItems](#GetRandomItems)

***
### Log
Write the log(string message) in the unity console. Equivalent to Debug.Log() but with some easy formatting. It's the extension of string data type.
Useful when you need to quickly want to print some msg in different color or size.
```cs
"SomeWeirdMsg".Log();
```
![SomeWeirdMsg_InConsole](https://github.com/fallenblood7080/Unity-Extension-Method/blob/master/Assets/Extensions/Extension%20Example/Asset_Example/log/log1.jpg)
```cs
"ScaryRedText".Log(logColorCode: "ff0000")
```
![ScaryRedText_InConsole](https://github.com/fallenblood7080/Unity-Extension-Method/blob/master/Assets/Extensions/Extension%20Example/Asset_Example/log/log2.jpg)
```cs
"ScaryBigRedText".Log(logColorCode: "ff0000",fontsize:28)
```
![ScaryBigRedText_InConsole](https://github.com/fallenblood7080/Unity-Extension-Method/blob/master/Assets/Extensions/Extension%20Example/Asset_Example/log/log3.jpg)

**General Syntax:**
```cs
<YourSomeStringMessage>.Log([color],[fontsize]);
```
|Parameter| Datatype| Desc |
|--|--| --|
| logColorCode| string|Color code in hexdecimal value|
| fontSize | int | how big or small you want to msg to be |


*Note: Log only work on string object whereas `Debug.Log()` can work on any object, so to print int or float values first convert them into string by using `ToString()` method.*

### GetRandomItems