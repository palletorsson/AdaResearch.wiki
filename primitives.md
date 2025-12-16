# Ada Research — Primitives Sequence (Point → Melencolia)

This page collects the **Primitive maps** from **Point_Zero** through **Primitives_Melencolia** as GitHub Wiki–friendly Markdown. Each section is written as a playable lesson: concept first, then what the scene stages, then a minimal code nucleus.

---

## Point_Zero
### The Origin as Prerequisite

**Point Zero** introduces the origin *(0,0,0)* as a **condition**, not an object. The origin is the shared reference that makes any later point, line, or measurement possible.

In a simulation, nothing “appears” before the system already provides:
- a coordinate frame
- a unit scale
- a temporal update loop
- a rendering pipeline that continuously reasserts world state

The origin is not primarily a visible marker. It is the **implicit agreement** that lets positions be compared, returned to, and repeated.

**Core idea:** before geometry, there is infrastructure.

```gdscript
var origin := Vector3.ZERO
# Everything else will be described relative to origin.
Point_1
The Point as Position
A point in Godot is always a position: a Vector3(x, y, z). A “visible point” is a representation (a mesh), but the point itself is just the coordinate.

This scene introduces a single moveable point—minimal, discrete, and unextended—so that “point” is understood as position-as-data.

gdscript
Copy code
var point_position := Vector3(3.0, 1.5, 4.0)
If rendered:

gdscript
Copy code
var sphere := SphereMesh.new()
sphere.radius = 0.01
sphere.height = sphere.radius * 2.0

var mesh_instance := MeshInstance3D.new()
mesh_instance.mesh = sphere
mesh_instance.position = point_position
add_child(mesh_instance)
Point_Trace
Duration Appears as Residue
The Trace is position through time. As the point moves, the system records a sequence of past positions. Unlike the line (which compresses), the trace accumulates.

The trace is an excess of motion that resists being reduced to endpoints. It makes visible what the system can record—and what it must discard (sampling thresholds, memory caps).

Core idea: movement becomes history, but only under constraints.

gdscript
Copy code
var trail_points: Array[Vector3] = []
@export var trail_max_points := 1024
@export var min_segment_distance := 0.01

func maybe_record(pos: Vector3) -> void:
	if trail_points.is_empty():
		trail_points.append(pos)
		return

	var last := trail_points[-1]
	if pos.distance_to(last) >= min_segment_distance:
		trail_points.append(pos)
		if trail_points.size() > trail_max_points:
			trail_points.pop_front()
Point_Line
Relation and Compression
The Line is the first formal relation: the shortest connection between two positions. It introduces direction and distance.

But the line also performs a compression: it collapses all possible journeys into a single metric (length). Where the trace insists on duration, the line insists on measure.

Core idea: relation becomes quantification.

gdscript
Copy code
var a := Vector3(0, 0, 0)
var b := Vector3(1, 1, 0)

var v := b - a
var distance := v.length()
var direction := v.normalized()
A visible segment:

gdscript
Copy code
var cylinder := MeshInstance3D.new()
var mesh := CylinderMesh.new()
mesh.height = distance
mesh.top_radius = 0.02
mesh.bottom_radius = 0.02
cylinder.mesh = mesh

cylinder.position = (a + b) * 0.5
cylinder.look_at_from_position(cylinder.position, b, Vector3.UP)
add_child(cylinder)
Point_Line_Context
Reference, Snap, and the Grid’s Invitation
This scene contextualizes the line inside a wider system of reference:

snapping to grid

parallel / crossing relations

repeatability and return

The point is still just position, but now the position becomes indexable by aligning it to a lattice. This is where geometry starts to behave like an interface: manageable, comparable, governed.

Core idea: a point becomes addressable.

Example snap:

gdscript
Copy code
@export var snap_step := 0.25

func snap_vec3(p: Vector3) -> Vector3:
	return Vector3(
		round(p.x / snap_step) * snap_step,
		round(p.y / snap_step) * snap_step,
		round(p.z / snap_step) * snap_step
	)
Point_Triangle_Context
The First Enclosure
The Triangle is the first closure: three positions and three relations produce an inside and outside. The triangle introduces:

a face (orientation)

a normal (winding)

area (measure of enclosure)

It is the first geometry that becomes a surface in the strict computational sense: a renderable face, not just relation.

Core idea: relation closes into surface.

gdscript
Copy code
var a := Vector3(0, 0, 0)
var b := Vector3(2, 0, 0)
var c := Vector3(1, 0, 2)

var e1 := b - a
var e2 := c - a
var normal := e1.cross(e2).normalized()
var area := e1.cross(e2).length() * 0.5
Mesh creation:

gdscript
Copy code
var st := SurfaceTool.new()
st.begin(Mesh.PRIMITIVE_TRIANGLES)
st.set_normal(normal)
st.add_vertex(a)
st.add_vertex(b)
st.add_vertex(c)

var mesh := st.commit()
var mi := MeshInstance3D.new()
mi.mesh = mesh
add_child(mi)
Point_Animatedcube
The Quad and the First Deception
The animated cube introduces the Quad as a modeling abstraction: it looks like a single face, but is always already split into triangles. This is the first geometry where representation and execution diverge.

Dragging corners reveals:

planarity failure

triangulation artifacts

diagonal choice as consequential

Core idea: the “surface” is negotiated, not given.

Two-triangle quad (one diagonal):

gdscript
Copy code
# quad: v0, v1, v2, v3
# triangles: (v0, v1, v2) + (v0, v2, v3)
Primitives_Ignorance
Primitives as Toolkit, Not Truth
This scene frames primitives as givens offered by the engine:

convenient

fast

legible

deceptively complete

“Ignorance” here is not stupidity; it is the structural forgetting that lets systems run: we use primitives without constantly seeing the exclusions they impose.

Core idea: the engine hands you a world of ready-made forms—at the cost of what they cannot represent.

gdscript
Copy code
var cube := BoxMesh.new()
var sphere := SphereMesh.new()
var cylinder := CylinderMesh.new()
Primitives_Portals
The Torus as Archimedean Return
The Torus introduces a non-Platonic form that is defined by repetition and approximation: a surface of revolution with dual radii. It leads naturally to π as process—never completed, always approached.

Here, low segment counts are not “bad quality”; they are expressive. Symmetry can be broken intentionally by choosing segment counts that produce drift, rhythm, and visible structure.

Core idea: approximation becomes productive.

gdscript
Copy code
var torus := TorusMesh.new()
torus.inner_radius = 2.0   # major
torus.outer_radius = 0.5   # minor

torus.ring_segments = 32
torus.radial_segments = 16
# triangles ~ ring_segments * radial_segments * 2
Portal-like special case:

gdscript
Copy code
torus.ring_segments = 3
torus.radial_segments = 24
Primitives_Melencolia
The Paralysis of Perfect Forms
This closing scene is not another primitive. It is the threshold affect of having them all.

Dürer’s Melencolia I (1514) places the tools of geometry everywhere—compass, ruler, polyhedron, sphere, magic square, hourglass—yet the figure remains motionless. The knowledge is complete; the next step is not prescribed.

This is the end of the primitives sequence because it answers a crucial question honestly:

You now have the alphabet.
What do you write?

Core idea: tools do not imply vision; mastery does not determine direction.

Minimal “loaded tools” gesture:

gdscript
Copy code
var origin := Vector3.ZERO
var cube := BoxMesh.new()
var sphere := SphereMesh.new()
# Everything is ready — the question is what to build.
Sequence Summary
The primitives sequence is not a taxonomy of shapes. It is a progression of constraints:

Point: position

Trace: duration under limits

Line: relation compressed into measure

Grid: addressability and governance

Triangle: enclosure, face, orientation

Quad: abstraction vs execution

Primitives: engine-givens and structural forgetting

Torus/Portals: approximation as method, π as process

Melencolia: the threshold between knowing and making