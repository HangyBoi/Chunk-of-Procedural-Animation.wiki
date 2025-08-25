# Learning Outcome 2: Simple IK-Spider Implementation

**Objective:** To apply foundational knowledge by developing a basic procedural walking system for a simple, multi-legged creature that can adapt to uneven surfaces.

---

### Final Result: 8-Legged Procedural Walker

This prototype features an 8-legged creature built from simple primitives. It uses a tripod gait algorithm to walk, dynamically adjusting its body height and orientation while each leg individually finds its footing using raycasting.

![spider_UPSIDE](https://github.com/user-attachments/assets/84c682e7-7a43-41cd-b40f-803c031309f2)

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

---

### Core Components & Code Highlights

#### 1. Hierarchy and Rig Setup

The spider was built for simplicity to focus on the code. The hierarchy consists of a central `Body` object, `RaycastOrigins` for each leg, and the leg chains themselves. Each leg has a `Two Bone IK Constraint` targeting a movable `IK_Target` object.

<img width="762" height="376" alt="spider_Hierarchy_text" src="https://github.com/user-attachments/assets/e94f1c0b-183a-4192-a05f-d0acdf381501" />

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