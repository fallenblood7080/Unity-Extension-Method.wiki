# CameraExtension
Contains Extension related to Camera Stuffs
## Index

||||
|--|--|--|
|[WorldToScreenPoint](#WorldToScreenPoint)|[ScreenToWorldPoint](#ScreenToWorldPoint)|[WorldToViewportPoint](#WorldToViewportPoint)|
|[ViewportToScreenPoint](#ViewportToScreenPoint)|[ScreenToRay](#ScreenToRay)|[ViewportToWorldPoint](#ViewportToWorldPoint)|
|[ViewportToRay](#ViewportToRay)|||

### WorldToScreenPoint
Converts a world point to a screen point based on the specified camera's perspective.

**Example:**
```cs
Vector3 worldPoint; // A world point.
Camera mainCamera; // The camera for the conversion.
Vector3 screenPoint = worldPoint.WorldToScreenPoint(mainCamera);
```

**General Syntax:**
```cs
<WorldPoint>.WorldToScreenPoint(Camera)
```

| Parameter   | Data Type   | Description                                   |
|-------------|-------------|-----------------------------------------------|
| point       | Vector3/Vector2     | The world point to convert.                  |
| cam         | Camera      | The Camera used for the conversion.         |
| Returns     | Vector3/Vector2      | Screen point in pixels.

### ScreenToWorldPoint
Converts a screen point to a world point based on the specified camera's perspective.

**Example:**
```cs
Vector3 screenPoint; // A screen point.
Camera mainCamera; // The camera for the conversion.
Vector3 worldPoint = screenPoint.ScreenToWorldPoint(mainCamera);
```

**General Syntax:**
```cs
<ScreenPoint>.ScreenToWorldPoint(Camera)
```

| Parameter   | Data Type   | Description                                   |
|-------------|-------------|-----------------------------------------------|
| point       | Vector3/Vector2      | The screen point to convert.                 |
| cam         | Camera      | The Camera used for the conversion.         |
| Returns     | Vector3/Vector2      | World point in 3D space.

### WorldToViewportPoint
Converts a world point to a viewport point based on the specified camera's perspective.

**Example:**
```cs
Vector3 worldPoint; // A world point.
Camera mainCamera; // The camera for the conversion.
Vector3 viewportPoint = worldPoint.WorldToViewportPoint(mainCamera);
```

**General Syntax:**
```cs
<WorldPoint>.WorldToViewportPoint(Camera)
```

| Parameter   | Data Type   | Description                                   |
|-------------|-------------|-----------------------------------------------|
| point       | Vector3/Vector2     | The world point to convert.                  |
| cam         | Camera      | The Camera used for the conversion.         |
| Returns     | Vector3/Vector2      | Viewport point in normalized coordinates.

### ViewportToScreenPoint
Converts a viewport point to a screen point based on the specified camera's perspective.

**Example:**
```cs
Vector3 viewportPoint; // A viewport point.
Camera mainCamera; // The camera for the conversion.
Vector3 screenPoint = viewportPoint.ViewportToScreenPoint(mainCamera);
```

**General Syntax:**
```cs
<ViewportPoint>.ViewportToScreenPoint(Camera)
```

| Parameter   | Data Type   | Description                                   |
|-------------|-------------|-----------------------------------------------|
| point       | Vector3/Vector2 | The viewport point to convert.               |
| cam         | Camera      | The Camera used for the conversion.         |
| Returns     | Vector3/Vector2 | Screen point in pixels.

### ScreenToRay
Creates a ray from a screen point based on the specified camera's perspective.

**Example:**
```cs
Vector3 screenPoint; // A screen point.
Camera mainCamera; // The camera for the Ray creation.
Ray ray = screenPoint.ScreenToRay(mainCamera);
```

**General Syntax:**
```cs
<ScreenPoint>.ScreenToRay(Camera)
```

| Parameter   | Data Type   | Description                                   |
|-------------|-------------|-----------------------------------------------|
| point       | Vector3     | The screen point to originate the Ray.       |
| cam         | Camera      | The Camera used for the Ray creation.       |
| Returns     | Ray         | Ray originating from the screen point.

### ViewportToWorldPoint
Converts a viewport point to a world point based on the specified camera's perspective.

**Example:**
```cs
Vector3 viewportPoint; // A viewport point.
Camera mainCamera; // The camera for the conversion.
Vector3 worldPoint = viewportPoint.ViewportToWorldPoint(mainCamera);
```

**General Syntax:**
```cs
<ViewportPoint>.ViewportToWorldPoint(Camera)
```

| Parameter   | Data Type   | Description                                   |
|-------------|-------------|-----------------------------------------------|
| point       | Vector3/Vector2 | The viewport point to convert.               |
| cam         | Camera      | The Camera used for the conversion.         |
| Returns     | Vector3/Vector2 | World point in 3D space.

### ViewportToRay
Creates a ray from a viewport point based on the specified camera's perspective.

**Example:**
```cs
Vector3 viewportPoint; // A viewport point.
Camera mainCamera; // The camera for the Ray creation.
Ray ray = viewportPoint.ViewportToRay(mainCamera);
```

**General Syntax:**
```cs
<ViewportPoint>.ViewportToRay(Camera)
```

| Parameter   | Data Type   | Description                                   |
|-------------|-------------|-----------------------------------------------|
| point       | Vector3     | The viewport point to originate the Ray.     |
| cam         | Camera      | The Camera used for the Ray creation.       |
| Returns     | Ray         | Ray originating from the viewport point.