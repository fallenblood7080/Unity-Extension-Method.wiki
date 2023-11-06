# CommonExtensionMethod

This class contains some commonly used methods or simply says, I am not sure in which category I should put them. Well, it will contain some general methods of **unity** and **c-sharp**.
***
## Index
* [GetRandomItems](#GetRandomItems)

***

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
