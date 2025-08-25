# Learning Outcome 2: Simple IK-Spider

**Objective:** To apply foundational knowledge by developing a basic procedural walking system for a simple, multi-legged creature that can adapt to uneven surfaces.

---

### Final Result: IK Spider Showcase

A simple 6-legged creature using IK to plant its feet on a varied mesh surface. The body remains at a stable height while the legs adapt to the terrain below.

*[INSERT GIF/VIDEO OF THE SPIDER WALKING ON UNEVEN GROUND]*

---

### Implementation Details

#### 1. Modeling & Rigging

A simple spider model was created with a central body and 6 legs, each composed of 3 bones (Femur, Tibia, Tarsus). The rig was kept simple to focus purely on the IK implementation.

*[INSERT SCREENSHOT OF THE SPIDER RIG IN UNITY/BLENDER]*

#### 2. IK Setup in Unity

Unity's Animation Rigging package was used to control each leg. A `Two Bone IK Constraint` was applied to each leg, targeting the "Tarsus" (foot) bone. The target for each IK constraint is a separate `Transform` that is controlled via script.

*[INSERT SCREENSHOT OF THE UNITY HIERARCHY SHOWING THE RIG BUILDER AND IK CONSTRAINTS]*

#### 3. Ground Detection & Foot Placement

To find the ground, a `Physics.Raycast` is cast downwards from a "home" position above each leg. This determines the precise point the foot should target.

**Code Snippet: Ground Raycasting**
```csharp
// Inside the Leg Controller script
void Update()
{
    // Raycast down to find the ground
    if (Physics.Raycast(legHomePosition.position, Vector3.down, out RaycastHit hit, 2f, groundLayer))
    {
        // The IK target is placed at the raycast hit point
        ikTarget.position = hit.point;
    }
}

4. Procedural Gait Logic
A simple "step" algorithm was implemented. Each leg checks its distance from its IK target. If the distance exceeds a certain stepThreshold, the leg is instructed to move its target to a new, desired position over a short duration. The legs move in an alternating sequence to maintain stability.
Code Snippet: Step Trigger Logic
code
C#
// Simplified logic for deciding when to step
float distanceToTarget = Vector3.Distance(footTransform.position, ikTarget.position);

if (distanceToTarget > stepThreshold)
{
    // Start the coroutine to move the IK target to a new forward position
    StartCoroutine(MoveLegToTarget());
}