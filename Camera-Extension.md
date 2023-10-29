# CameraExtension
Contains Extension related to Camera Stuffs
## Index
|||||
|-------------------------|--------------------------|--------------------------|---------------------------|
 [WorldToScreenPoint (2D)](#WorldToScreenPoint (2D)) | [WorldToScreenPoint (3D)](#WorldToScreenPoint (3D)) | [WorldToViewportPoint (2D)](#WorldToViewportPoint (2D) )| [WorldToViewportPoint (3D)](#WorldToViewportPoint (3D)) |
| [ScreenToWorldPoint (3D)](#ScreenToWorldPoint (3D)) | [ScreenToWorldPoint (2D)](#ScreenToWorldPoint (2D)) | [ScreenToViewportPoint (3D)](#ScreenToViewportPoint (3D)) | [ScreenToViewportPoint (2D)](#ScreenToViewportPoint (2D)) |
| [ViewportToScreenPoint (3D)](#ViewportToScreenPoint (3D))| [ViewportToScreenPoint (2D)](#ViewportToScreenPoint (2D))| [ViewportToWorldPoint (3D)](#ViewportToWorldPoint (3D)) | [ViewportToWorldPoint (2D)](#ViewportToWorldPoint (2D)) |
| [ViewportToRay](#ViewportToRay)| [ScreenToRay](#ScreenToRay)|







### WorldToScreenPoint (2D)
Converts a 2D world point to a screen point based on the specified camera's perspective.

**Example:**
```cs
Vector2 worldPoint; // A 2D world point.
Camera mainCamera; // The camera for the conversion.
Vector2 screenPoint = worldPoint.WorldToScreenPoint(mainCamera);
```

**General Syntax (2D):**
```cs
<WorldPoint>.WorldToScreenPoint(Camera)
```

| Parameter   | Data Type   | Description                                   |
|-------------|-------------|-----------------------------------------------|
| point       | Vector2     | The 2D world point to convert.               |
| cam         | Camera      | The Camera used for the conversion.         |
| Returns     | Vector2     | Screen point in pixels.                     |

### WorldToScreenPoint (3D)
Converts a 3D world point to a screen point based on the specified camera's perspective.

**Example:**
```cs
Vector3 worldPoint; // A 3D world point.
Camera mainCamera; // The camera for the conversion.
Vector3 screenPoint = worldPoint.WorldToScreenPoint(mainCamera);
```

**General Syntax (3D):**
```cs
<WorldPoint>.WorldToScreenPoint(Camera)
```

| Parameter   | Data Type   | Description                                   |
|-------------|-------------|-----------------------------------------------|
| point       | Vector3     | The 3D world point to convert.               |
| cam         | Camera      | The Camera used for the conversion.         |
| Returns     | Vector3     | Screen point in pixels.                     |

### WorldToViewportPoint (2D)
Converts a 2D world point to a viewport point based on the specified camera's perspective.

**Example:**
```cs
Vector2 worldPoint; // A 2D world point.
Camera mainCamera; // The camera for the conversion.
Vector2 viewportPoint = worldPoint.WorldToViewportPoint(mainCamera);
```

**General Syntax (2D):**
```cs
<WorldPoint>.WorldToViewportPoint(Camera)
```

| Parameter   | Data Type   | Description                                   |
|-------------|-------------|-----------------------------------------------|
| point       | Vector2     | The 2D world point to convert.               |
| cam         | Camera      | The Camera used for the conversion.         |
| Returns     | Vector2     | Viewport point in normalized coordinates.   |

### WorldToViewportPoint (3D)
Converts a 3D world point to a viewport point based on the specified camera's perspective.

**Example:**
```cs
Vector3 worldPoint; // A 3D world point.
Camera mainCamera; // The camera for the conversion.
Vector3 viewportPoint = worldPoint.WorldToViewportPoint(mainCamera);
```

**General Syntax (3D):**
```cs
<WorldPoint>.WorldToViewportPoint(Camera)
```

| Parameter   | Data Type   | Description                                   |
|-------------|-------------|-----------------------------------------------|
| point       | Vector3     | The 3D world point to convert.               |
| cam         | Camera      | The Camera used for the conversion.         |
| Returns     | Vector3     | Viewport point in normalized coordinates.   |

### ScreenToWorldPoint (3D)
Converts a 3D screen point to a world point in the 3D scene based on the specified camera's perspective.

**Example:**
```cs
Vector3 screenPoint; // A 3D screen point.
Camera mainCamera; // The camera for the conversion.
Vector3 worldPoint = screenPoint.ScreenToWorldPoint(mainCamera);
```

**General Syntax (3D):**
```cs
<ScreenPoint>.ScreenToWorldPoint(Camera)
```

| Parameter   | Data Type   | Description                                   |
|-------------|-------------|-----------------------------------------------|
| point       | Vector3     | The 3D screen point to convert.              |
| cam         | Camera      | The Camera used for the conversion.         |
| Returns     | Vector3     | World point in 3D space.                    |

### ScreenToWorldPoint (2D)
Converts a 2D screen point to a world point in the 2D scene based on the specified camera's perspective.

**Example:**
```cs
Vector2 screenPoint; // A 2D screen point.
Camera mainCamera; // The camera for the conversion.
Vector2 worldPoint = screenPoint.ScreenToWorldPoint(mainCamera);
```

**General Syntax (2D):**
```cs
<ScreenPoint>.ScreenToWorldPoint(Camera)
```

| Parameter   | Data Type   | Description                                   |
|-------------|-------------|-----------------------------------------------|
| point       | Vector2     | The 2D screen point to convert.              |
| cam         | Camera      | The Camera used for the conversion.         |
| Returns     | Vector2     | World point in 2D space.                    |

### ScreenToViewportPoint (3D)
Converts a 3D screen point to a viewport point in normalized coordinates based on the specified camera's perspective.

**Example:**
```cs
Vector3 screenPoint; // A 3D screen point.
Camera mainCamera; // The camera for the conversion.
Vector3 viewportPoint = screenPoint.ScreenToViewportPoint(mainCamera);
```

**General Syntax (3D):**
```cs
<ScreenPoint>.ScreenToViewportPoint(Camera)
```

| Parameter   | Data Type   | Description                                   |
|-------------|-------------|-----------------------------------------------|
| point       | Vector3     | The 3D screen point to convert.              |
| cam         | Camera      | The Camera used for the conversion.         |
| Returns     | Vector3     | Viewport point in normalized coordinates.   |

### ScreenToViewportPoint (2D)
Converts a 2D screen point to a viewport point in normalized coordinates based on the specified camera's perspective.

**Example:**
```cs
Vector2 screenPoint; // A 2D screen point.
Camera mainCamera; // The camera for the conversion.
Vector2 viewportPoint = screenPoint.ScreenToViewportPoint(mainCamera);
```

**General Syntax (2D):**
```cs
<ScreenPoint>.ScreenToViewportPoint(Camera)
```

| Parameter   | Data Type   | Description                                   |
|-------------|-------------|-----------------------------------------------|
| point       | Vector2     | The 2D screen point to convert.              |
| cam         | Camera      | The Camera used for the conversion.         |
| Returns     | Vector2     | Viewport point in normalized coordinates.   |

### ScreenToRay
Creates a Ray originating from the specified screen point based on the specified camera's perspective.

**Example:**
```cs
Vector3 screenPoint; // A 3D screen point.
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
| Returns     | Ray

         | Ray originating from the screen point.     |

### ViewportToScreenPoint (3D)
Converts a 3D viewport point in normalized coordinates to a screen point in pixels based on the specified camera's perspective.

**Example:**
```cs
Vector3 viewportPoint; // A 3D viewport point.
Camera mainCamera; // The camera for the conversion.
Vector3 screenPoint = viewportPoint.ViewportToScreenPoint(mainCamera);
```

**General Syntax (3D):**
```cs
<ViewportPoint>.ViewportToScreenPoint(Camera)
```

| Parameter   | Data Type   | Description                                   |
|-------------|-------------|-----------------------------------------------|
| point       | Vector3     | The 3D viewport point to convert.            |
| cam         | Camera      | The Camera used for the conversion.         |
| Returns     | Vector3     | Screen point in pixels.                     |

### ViewportToScreenPoint (2D)
Converts a 2D viewport point in normalized coordinates to a screen point in pixels based on the specified camera's perspective.

**Example:**
```cs
Vector2 viewportPoint; // A 2D viewport point.
Camera mainCamera; // The camera for the conversion.
Vector2 screenPoint = viewportPoint.ViewportToScreenPoint(mainCamera);
```

**General Syntax (2D):**
```cs
<ViewportPoint>.ViewportToScreenPoint(Camera)
```

| Parameter   | Data Type   | Description                                   |
|-------------|-------------|-----------------------------------------------|
| point       | Vector2     | The 2D viewport point to convert.            |
| cam         | Camera      | The Camera used for the conversion.         |
| Returns     | Vector2     | Screen point in pixels.                     |

### ViewportToWorldPoint (3D)
Converts a 3D viewport point in normalized coordinates to a world point in the 3D scene based on the specified camera's perspective.

**Example:**
```cs
Vector3 viewportPoint; // A 3D viewport point.
Camera mainCamera; // The camera for the conversion.
Vector3 worldPoint = viewportPoint.ViewportToWorldPoint(mainCamera);
```

**General Syntax (3D):**
```cs
<ViewportPoint>.ViewportToWorldPoint(Camera)
```

| Parameter   | Data Type   | Description                                   |
|-------------|-------------|-----------------------------------------------|
| point       | Vector3     | The 3D viewport point to convert.            |
| cam         | Camera      | The Camera used for the conversion.         |
| Returns     | Vector3     | World point in 3D space.                    |

### ViewportToWorldPoint (2D)
Converts a 2D viewport point in normalized coordinates to a world point in the 2D scene based on the specified camera's perspective.

**Example:**
```cs
Vector2 viewportPoint; // A 2D viewport point.
Camera mainCamera; // The camera for the conversion.
Vector2 worldPoint = viewportPoint.ViewportToWorldPoint(mainCamera);
```

**General Syntax (2D):**
```cs
<ViewportPoint>.ViewportToWorldPoint(Camera)
```

| Parameter   | Data Type   | Description                                   |
|-------------|-------------|-----------------------------------------------|
| point       | Vector2     | The 2D viewport point to convert.            |
| cam         | Camera      | The Camera used for the conversion.         |
| Returns     | Vector2     | World point in 2D space.                    |

### ViewportToRay
Creates a Ray originating from the specified viewport point in normalized coordinates based on the specified camera's perspective.

**Example:**
```cs
Vector3 viewportPoint; // A 3D viewport point.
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
| Returns     | Ray         | Ray originating from the viewport point.   |