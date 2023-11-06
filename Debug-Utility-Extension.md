# DebugUtilityExtension
This class contains a set of extension methods for visualizing and debugging various 2D and 3D shapes in Unity using the Unity Debug system.
## Index
| | ||
|--|--|--|
|[Log](#Log)|[DrawPolygon](#DrawPolygon)|[DrawLineTo](#DrawLineTo)|
|[DrawSphere](#DrawSphere)| [VisualizeRay](#VisualizeRay) |[DrawLineFromPoints](#DrawLineFromPoints)|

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

### DrawPolygon
Draws the outline of a polygon (e.g., triangles, squares, hexagons) and circle(*even if it's not a polygon😅*) in  3D space. You can specify the center, radius, orientation, colour, number of vertices, and duration for which the polygon is visible.

Draw the blue triangle for 1 second of 5 radius 
```cs
centerVector.DrawPolygon(5, Quaternion.Euler(0, 0, 0), Color.blue,3,1f);
```
Draw the red hexagon for 1 second of 2 radius 
```cs
centerVector.DrawPolygon(2, Quaternion.Euler(0, 0, 0), Color.blue,5,1f);
```
Draw the green circle for 1 second 10 radius (*well as you increase vertices circle will form, 32 vertices are enough to form a circle*)
```cs
centerVector.DrawPolygon(10, Quaternion.Euler(0, 0, 0), Color.blue,32,1f);
```
(*What's the Quaternion.Euler? well, its the orientation of shapes in 3D space! ....
 psssh... gameobject rotation is also Quaternion*)

**General Syntax**
```cs
<CenterPositionInVector>.DrawPolygon(radius, orientation, color, [vertices], [duration])
```
|Parameter    |  Datatype  |             Desc               |
|-------------|------------| -------------------------------|
| radius      | float      |Distance from center to vertex|
| orientation | Quaternion | Orientation of shape in 3D space |
| color       | Color      | What's the color of your shape?|
| vertices    | int        | no. of vertices in polygon (5-pentagon, 8- octagon... ) |
| duration    | float      | How long will the shape appear |

*Note: as you increase the vertices you will get a circle*


### VisualizeRay (2D and 3D)
Visualizes a ray by drawing a line from the specified origin to the point where it hits an object.

**2D Example:**
```cs
RaycastHit2D hitInfo; // Obtained from a 2D raycast.
originPoint.VisualizeRay(hitInfo, Color.red, 0.1f);
```

**3D Example:**
```cs
RaycastHit hitInfo; // Obtained from a 3D raycast.
originPoint.VisualizeRay(hitInfo, Color.green, 0.1f);
```

**General Syntax (2D and 3D):**
```cs
<OriginPoint>.VisualizeRay(ray, color, [duration])
```

| Parameter   | Data Type   | Description                                   |
|-------------|-------------|-----------------------------------------------|
| ray         | RaycastHit2D (2D) or RaycastHit (3D) | Result representing the intersection of the ray with an object. |
| origin      | Vector2 (2D) or Vector3 (3D) | Starting point of the ray in 2D or 3D space. |
| color       | Color       | Color of the visualization line.             |
| duration    | float       | Duration for which the visualization line should appear in seconds. |

### DrawLineTo
Draws a straight line from the specified 'origin' point to the 'end' point with the given color.

**Example:**
```cs
originPoint.DrawLineTo(endPoint, Color.blue, 0.1f);
```

**General Syntax:**
```cs
<OriginPoint>.DrawLineTo(endPoint, color, [duration])
```

| Parameter   | Data Type   | Description                                   |
|-------------|-------------|-----------------------------------------------|
| origin      | Vector3     | Starting point of the line in 3D space.     |
| end         | Vector3     | Ending point of the line in 3D space.       |
| color       | Color       | Color of the drawn line.                     |
| duration    | float       | Duration for which the line should be visible in seconds. |

### DrawLineFromPoints (Array and List)
Draws a series of lines connecting the points in the provided array or List, creating a continuous path.

**Array Example:**
```cs
Vector3[] pathPoints; // An array of Vector3 points.
pathPoints.DrawLineFromPoints(Color.yellow, 0.1f);
```

**List Example:**
```cs
List<Vector3> pathPoints; // A List of Vector3 points.
pathPoints.DrawLineFromPoints(Color.magenta, 0.1f);
```

**General Syntax (Array and List):**
```cs
<Points>.DrawLineFromPoints(color, [duration])
```

| Parameter   | Data Type   | Description                                   |
|-------------|-------------|-----------------------------------------------|
| points      | Vector3[] (Array) or List<Vector3> (List) | Array or List of Vector3 points representing the path to be drawn. |
| color       | Color       | Color of the drawn lines.                    |
| duration    | float       | Duration for which the lines should be visible in seconds. |

### DrawSphere
Draws a 3D sphere with the specified center, radius, orientation, color, and level of detail (segments).

**Example:**
```cs
centerVector.DrawSphere(5, Quaternion.Euler(0, 0, 0), Color.cyan, 16, 0.1f);
```

**General Syntax:**
```cs
<CenterPositionInVector>.DrawSphere(radius, orientation, color, [segments], [duration])
```

| Parameter   | Data Type   | Description                                   |
|-------------|-------------|-----------------------------------------------|
| center      | Vector3     | The center of the sphere in 3D space.       |
| radius      | float       | The radius of the sphere, determines its size. |
| orientation | Quaternion  | The orientation of the sphere in 3D space.   |
| color       | Color       | Color of the sphere's outline.              |
| segments    | int         | The number of segments used to approximate the sphere's surface (for smoother rendering). |
| duration    | float       | Duration for which the sphere should appear in seconds. |