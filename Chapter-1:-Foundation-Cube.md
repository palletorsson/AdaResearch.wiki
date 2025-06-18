## Chapter 1: Foundation Cube ✅

**File**: `res://commons/primitives/cubes/cube_scene.tscn` (Already exists)

### What You Learn
- Basic 3D scene structure
- StaticBody3D + MeshInstance3D + CollisionShape3D
- Material assignment and shader application

### Scene Structure
```
CubeScene (Node3D)
└── CubeBaseStaticBody3D (StaticBody3D)
	├── CubeBaseMesh (MeshInstance3D) - with Grid.gdshader
	└── CollisionShape3D (BoxShape3D)
```