# Learning Outcome 2: Simple IK-Spider Implementation

**Objective:** To apply foundational knowledge by developing a basic procedural walking system for a simple, multi-legged creature that can adapt to uneven surfaces.

---

### Final Result: 8-Legged Procedural Walker

This prototype features an 8-legged creature built from simple primitives. It uses a tripod gait algorithm to walk, dynamically adjusting its body height and orientation while each leg individually finds its footing using raycasting.

![8Spider_SHOWCASE](https://github.com/user-attachments/assets/27083d93-f2d8-4d0a-a7d0-26d3e30211a0)

---

### Implementation Methodology

The system was developed following a logical, step-by-step process, inspired by common procedural animation techniques.

1.  **IK Leg Control:** Each of the 8 legs is controlled by a `Two Bone IK Constraint` from Unity's Animation Rigging package. This allows us to simply specify a target position for the foot, and the leg's joints will rotate automatically to reach it.
2.  **Ground Fixing:** The core of the system is fixing the leg's IK target to the ground to create the illusion of weight and stability.
3.  **Ideal Resting Point:** An invisible "home" position is attached to the body for each leg. This represents where the leg *wants* to be.
4.  **Ground Raycasting:** A `Physics.Raycast` is cast down from each leg's "home" position to find the actual ground position.
5.  **Step Trigger:** The system constantly measures the distance between the foot's current position and its desired ground position.
6.  **Performing a Step:** When the distance from step 5 exceeds a set threshold, the leg performs a "step," moving its IK target from the old position to the new one over a short duration.
7.  **Tripod Gait Pattern:** To create a stable and believable walk, the legs are divided into two groups (A and B) in a zigzag pattern. Group A steps, then Group B steps.
8.  **Gait Enforcement:** The gait controller ensures that one group of legs is firmly on the ground before allowing the other group to begin its step.
9.  **Dynamic Body Position:** The spider's body height is not fixed. It's calculated as the average position of all feet, plus a vertical offset. This makes the spider's body move up and down with the terrain.
10. **Dynamic Body Rotation:** The body's rotation is also calculated dynamically, averaging the ground normals beneath each foot to allow it to tilt and align with slopes.

![spider_Constraint_optimized](https://github.com/user-attachments/assets/6d0ae777-c52c-46ae-b911-3de60ce893e1)

---

### Core Components & Code Highlights

#### 1. Hierarchy and Rig Setup

The spider was built for simplicity to focus on the code. The hierarchy consists of a central `Body` object, `RaycastOrigins` for each leg, and the leg chains themselves. Each leg has a `Two Bone IK Constraint` targeting a movable `IK_Target` object.

<img width="1200" height="621" alt="spider_Hierarchy_text" src="https://github.com/user-attachments/assets/e94f1c0b-183a-4192-a05f-d0acdf381501" />

#### 2. The Gait Controller (`LegController.cs`)

This script is the "brain" of the spider. Its primary responsibilities are:
*   Managing the tripod gait by telling leg groups when it's their turn to move.
*   Calculating and smoothly updating the body's position and rotation to adapt to the terrain.

**Code Snippet: Tripod Gait Logic (`Update` method)**
This logic determines which group of legs is active, checks if they have been stretched too far, and then swaps the active group, ensuring a stable A-B-A-B stepping pattern.

```csharp
// --- GAIT LOGIC --- in LegController.cs

// Determine which group is active and which is waiting
int[] activeGroup = useGroupA ? groupA : groupB;
int[] waitingGroup = useGroupA ? groupB : groupA;

// Check if the waiting group has finished its move. If not, we wait.
if (IsAnyLegMovingInGroup(waitingGroup))
{
    return;
}

// Check if any leg in the active group is stretched too far and needs to step.
bool activeGroupNeedsToStep = false;
foreach (int index in activeGroup)
{
    if (legs[index].TipDistance > currentStepDistance)
    {
        activeGroupNeedsToStep = true;
        break;
    }
}

// If the active group needs to step, allow all its legs to become movable.
if (activeGroupNeedsToStep)
{
    foreach (int index in activeGroup)
    {
        legs[index].Movable = true;
    }
    // It's now the other group's turn to be active
    useGroupA = !useGroupA;
}
```

**Code Snippet: Dynamic Body Adjustment (`AdjustBodyTransform` Coroutine)**
This function runs continuously to update the body's position and rotation. It averages the foot positions and ground normals, then smoothly interpolates the body's transform to match, creating a fluid, terrain-adaptive effect.

```csharp
// From the AdjustBodyTransform() Coroutine in LegController.cs

// Collect leg information to calculate body transform
foreach (Leg leg in legs)
{
    tipCenter += leg.TipPos;
    bodyUp += leg.TipUpDir + leg.RaycastTipNormal;
}
//...
tipCenter /= legs.Length;
bodyUp.Normalize();

// Interpolate position from old to new
bodyPos = tipCenter + bodyUp * bodyHeight;
bodyTransform.position = Vector3.Lerp(bodyTransform.position, bodyPos, bodyPositionSmoothTime);

// Calculate the base rotation to align with the ground
bodyRight = Vector3.Cross(bodyUp, bodyTransform.forward);
bodyForward = Vector3.Cross(bodyRight, bodyUp);
Quaternion groundAlignmentRotation = Quaternion.LookRotation(bodyForward, bodyUp);

// ... (Lean logic removed for brevity) ...

// Interpolate rotation from old to new
bodyTransform.rotation = Quaternion.Slerp(bodyTransform.rotation, bodyRotation, bodyRotationSmoothTime);
```

![spider_legController_optimized](https://github.com/user-attachments/assets/a000c2fa-482b-47ed-84a5-7394e73f2d15)

#### 3. The Individual Leg (`Leg.cs`)

This script lives on each leg. Its sole responsibilities are:
*   Raycasting downwards to find the ground.
*   Checking if it has been stretched too far from its ideal position.
*   Executing the step animation when told to by the `LegController`.

**Code Snippet: Step Trigger Logic (`Update` method)**
This simple check in the `Update` loop is the heart of the system. It initiates a step only when the leg is allowed to move (`Movable`) and its foot is too far from the desired ground position.

```csharp
// In Leg.cs
private void Update()
{
    TipDistance = (RaycastTipPos - TipPos).magnitude;

    // If the distance gets too far, and we are allowed to move, start the step.
    if (!Animating && (TipDistance > stepDistance && Movable))
    {
        StartCoroutine(AnimateLeg());
    }
}
```

**Code Snippet: Procedural Step Animation (`AnimateLeg` Coroutine)**
This coroutine procedurally generates the foot's motion. It moves the `TipPos` (which the IK target follows) from its starting point to its destination over a set `stepDuration`. It uses `AnimationCurve`s to create a smooth step motion and a realistic arc.

```csharp
// In Leg.cs
private IEnumerator AnimateLeg()
{
    Animating = true;
    float timer = 0.0f;
    Vector3 startingTipPos = TipPos;
    // Calculate the direction and add a slight overshoot for a more natural feel
    Vector3 tipDirVec = RaycastTipPos - TipPos;
    tipDirVec += tipDirVec.normalized * stepOvershoot;
    
    // ... (Vector math to calculate the 'up' direction for the arc) ...

    while (timer < stepDuration + STEP_DURATION_FRAME_TIME)
    {
        float animTime = speedCurve.Evaluate(timer / stepDuration);

        // Move the foot along the step direction
        TipPos = startingTipPos + tipDirVec * animTime; 
        // Add height to the foot's movement based on the height curve
        TipPos += TipUpDir * heightCurve.Evaluate(animTime) * stepHeight;

        UpdateIKTargetTransform();
        timer += STEP_DURATION_FRAME_TIME;
        yield return new WaitForSeconds(STEP_DURATION_FRAME_TIME);
    }

    Animating = false;
}
```

![spider_Leg_Optimized](https://github.com/user-attachments/assets/7710fae0-7496-48bf-b786-39e5f6a322e9)