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
This feature comes in handy when you need to retrieve one or more unique random items from a list. **For instance, think of a scenario where you open a lucky chest and it rewards you with two or more random items.**

Here's an example of how you can use the `GetRandomItems` method with a string type, but keep in mind that you can customize it for your specific data types:
```cs
List<string> LuckyChestItems = new List<string>(){
	"UselessItemA","UselessItemB","UselessItemC"s,
	"CommonItemA","CommonItemB","CommonItemC",
	"RareItemA","RareItemB","RareItemC",
	"EpicItemA","EpicItemB","EpicItemC",
	"LEGENDARYITEM","SUPERLENGENDARY"
};
```

 - Getting one Random item

```cs
List<string> itemObtained = LuckyChestItems.GetRandomItems<string>();
```

 - Getting two Random items

```cs
List<string> itemObtained = LuckyChestItems.GetRandomItems<string>(2);
```

 - Getting five Random items

```cs
List<string> itemObtained = LuckyChestItems.GetRandomItems<string>(5);
```

**General Syntax**
```cs
List<T> <randomlistName> = <List>.GetRandomItems<T>(count);
```
|Parameter| Datatype| Desc |
|--|--| --|
| count| int|How many random items you want|

|Return Datatype|  Desc |
|--|--|
| List | return of the list of random items|

*Note: The following method change the position/index of original list, but your value will remain same only their index changed.*
