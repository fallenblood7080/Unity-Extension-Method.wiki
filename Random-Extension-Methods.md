# RandomExtensions
Contains Extension related to generated Random Data
***
## Index
* [GetRandomItems](#GetRandomItems)
* [GetRandomPointInCircle](#GetRandomPointInCircle)
* [GetRandomPointInSphere](#GetRandomPointInSphere)
***

### GetRandomItems
This feature comes in handy when retrieving one or more unique random items from a list/array. **For instance, think of a scenario where you open a lucky chest and it rewards you with two or more random items.**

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
T[] <RandomArray> = <Array>.GetRandomItems(count); 
```
|Parameter| Datatype| Desc |
|--|--| --|
| count| int|How many random items you want|

|Return Datatype|  Desc |
|--|--|
| List/Array | return of the list of random items|

*Note:- This method also work on array(just feeling lazy to add more  example)*


***
### GetRandomPointInCircle
Gives a random 2D point within a circular area defined by a center and radius.

The following code gives a random point in a 5-unit circle!
```cs
Vector2 randomPoint = centerPointInVector2.GetRandomPointInCircle(5f);
```
**General Syntax**
```cs
Vector2 <randomVector2Name> = <Vector2>.GetRandomInCircle(radius);
```
|Parameter| Datatype| Desc |
|--|--| --|
| radius| float|radius of circle|

|Return Datatype|  Desc |
|--|--|
| Vector2 | return the random Vector2 inside circle of given radius|

***
### GetRandomPointInSphere
Gives a random 3D point within a sphere of a given radius.

The following code gives a random point in5-unit sphere!
```cs
Vector3 randomPoint = centerPointInVector3.GetRandomPointInSphere(5f);
```
**General Syntax**
```cs
Vector3 <randomVector3Name> = <Vector3>.GetRandomInSphere(radius);
```
|Parameter| Datatype| Desc |
|--|--| --|
| radius| float|radius of sphere|

|Return Datatype|  Desc |
|--|--|
| Vector2 | return the random Vector3 inside sphere of given radius|