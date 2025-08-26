# Learning Outcome 3: Advanced Bone-Based Animal

**Objective:** To build upon the skills from LO2 by implementing a complex, multi-layered procedural animation system for a 'Bonehead' creature, incorporating advanced behaviors like target following, dynamic body orientation, and independent head/tail motion.

**Primary Reference:** This work was heavily guided by the principles and architecture demonstrated in the excellent ["Bonehead" Procedural Animation tutorial by weaverdev](https://weaverdev.io/projects/bonehead-procedural-animation/). The project served as a foundation for deeper learning and custom feature implementation.

---

### Technical Distinction: Custom IK Solver

A key learning from this project was moving beyond Unity's built-in Animation Rigging package. This creature uses a custom, lightweight IK solver (provided via the tutorial) for its leg animations. This approach proved more direct and less restrictive than Unity's component-heavy system, offering a valuable insight into why many professional projects opt for custom or third-party IK solutions like Final IK.

![gecko_constraints-optimized](https://github.com/user-attachments/assets/f98ddc95-18b0-4b72-a392-d31fdb4fb6e0)

---

### Final Showcase & System Overview

The final result is a fully procedural creature capable of dynamic and adaptive behavior. All systems can be toggled and tweaked in real-time via the inspector, demonstrating a modular and highly controllable architecture.

![BoneheadGecko_SHOWCASE_compr](https://github.com/user-attachments/assets/e6d90cdd-e83c-43dd-9382-c0adde6726e8)

#### System Control Panel
The `GeckoController` provides a centralized inspector for managing every procedural layer, from root motion to fine-grained eye tracking.

<img width="943" height="874" alt="gecko_hierarchy" src="https://github.com/user-attachments/assets/b8487d28-7a1c-4f84-814a-51b1eb443040" />

#### Creature Rig
The system is applied to a pre-rigged gecko model, with procedural controls layered on top of the skeletal hierarchy.

<img width="962" height="570" alt="gecko_skeleton_simple" src="https://github.com/user-attachments/assets/b62d0cb1-af25-46f6-96d8-073149a2a2b5" />

---

### System Architecture & Code Highlights

The creature's intelligence is centralized in the `GeckoController.cs` script, which acts as a "brain" that coordinates several independent sub-systems. This clean architecture makes the overall system easy to debug and extend.

#### 1. Locomotion: Root Motion & Player Control

The creature's movement is handled by a smooth, acceleration-based controller that can either follow a designated target or be controlled manually.

*   **Target Following:** The gecko maintains an ideal distance from its target, smoothly turning and moving to track it.
*   **Manual Control:** I implemented a manual override using WASD for movement and Q/E for rotation, which was essential for testing and direct control.

**Code Snippet: Target Following Logic (`RootMotionUpdate` in `GeckoController.cs`)**
This logic calculates the distance and angle to the target and determines the appropriate `targetVelocity`—whether to move forward, backward, or stand still—which is then smoothed for natural acceleration.

```csharp
// In GeckoController.cs
void RootMotionUpdate()
{
    // ... (Angle calculation logic) ...

    Vector3 targetVelocity = Vector3.zero;

    // Don't move if we are facing away from the target
    if (Mathf.Abs(angToTarget) < 90)
    {
        float distToTarget = Vector3.Distance(transform.position, target.position);

        // If we are too far away, move closer
        if (distToTarget > maxDistToTarget)
        {
            targetVelocity = moveSpeed * towardTargetProjected.normalized;
        }
        // If we are too close, move away
        else if (distToTarget < minDistToTarget)
        {
            targetVelocity = -1 * moveSpeed * towardTargetProjected.normalized;
        }
    }

    // Apply smoothing to the final velocity
    currentVelocity = Vector3.Lerp(
      currentVelocity,
      targetVelocity,
      1 - Mathf.Exp(-moveAcceleration * Time.deltaTime)
    );

    transform.position += currentVelocity * Time.deltaTime;
}
```

#### 2. Body Adjustment to Terrain

Building on the concepts from LO2, the gecko's body dynamically adapts its height and rotation to the ground. This is achieved by calculating the average position and surface normal from the four grounded feet, then smoothly moving the `rootBone` to match. This creates a highly convincing sense of weight and interaction with the environment.

**Code Snippet: Body Adaptation (`BodyAdjustmentUpdate` in `GeckoController.cs`)**
This snippet shows the core logic of finding the plane defined by the creature's feet and calculating the `planeNormal`. This normal is then used to set the target rotation for the body.

```csharp
// In GeckoController.cs
void BodyAdjustmentUpdate()
{
    // ...
    // Create two vectors along the plane defined by the feet
    Vector3 frontVector = frontRightLegStepper.transform.position - frontLeftLegStepper.transform.position;
    Vector3 sideVector = backLeftLegStepper.transform.position - frontLeftLegStepper.transform.position;
    Vector3 planeNormal = Vector3.Cross(frontVector, sideVector).normalized;
    // ...

    // Calculate the target rotation in World Space to align with the ground
    Quaternion targetWorldRotation = Quaternion.LookRotation(Vector3.ProjectOnPlane(transform.forward, planeNormal), planeNormal);

    // Convert to local space and apply smoothing
    Quaternion targetLocalRotation = Quaternion.Inverse(transform.rotation) * targetWorldRotation;
    // ...
    rootBone.localRotation = smoothedBodyRotation;
}
```

#### 3. Head & Eye Tracking

To give the creature a sense of awareness, the head and eyes independently track the target.
*   **Head Tracking:** The head bone smoothly turns to look at the target, clamped within a maximum turn angle to prevent unnatural rotation.
*   **Eye Tracking:** The eye bones also rotate to follow the target, with their own angle limits to create a subtle, realistic gaze.

This layered approach, where the body, head, and eyes move semi-independently, is crucial for creating believable, non-robotic behavior.

#### 4. Procedural Tail Sway

The tail motion is not animated; it is a *reaction* to the body's movement. It uses the body's angular velocity to create an opposing sway, making the tail feel like a natural follow-through element.

**Code Snippet: Reactive Tail Logic (`TailUpdate` in `GeckoController.cs`)**
This elegant piece of code calculates a target sway angle based on how fast the body is turning (`currentAngularVelocity`) and applies it to the chain of tail bones.

```csharp
// In GeckoController.cs
void TailUpdate()
{
    // Calculate a target sway angle that opposes the body's current turn direction.
    tailRotation.Step(-currentAngularVelocity / turnSpeed * tailTurnMultiplier, tailTurnSpeed);

    // Apply the calculated sway to each tail bone.
    for (int i = 0; i < tailBones.Length; i++)
    {
        Quaternion rotation = Quaternion.Euler(0, tailRotation, 0);
        tailBones[i].localRotation = rotation * tailHomeLocalRotation[i];
    }
}
```

#### 5. Diagonal Gait & Leg Stepping

The leg stepping logic is managed by a coroutine that enforces a diagonal gait pattern (front-left with back-right, then front-right with back-left). Each leg is controlled by a `LegStepper.cs` script that decides when it needs to take a step based on its distance from its "home" position on the body.

**Code Snippet: The Step Trigger (`TryMove` in `LegStepper.cs`)**
This function, called by the main controller's gait pattern, checks if the foot is stretched too far. If it is, it calculates a target position and initiates the step coroutine.

```csharp
// In LegStepper.cs
public void TryMove()
{
    if (Moving) return;

    float distFromHome = Vector3.Distance(transform.position, homeTransform.position);
    float angleFromHome = Quaternion.Angle(transform.rotation, homeTransform.rotation);

    // If we are too far off in position or rotation, start a step
    if (distFromHome > wantStepAtDistance || angleFromHome > wantStepAtAngle)
    {
        if (GetGroundedEndPosition(out Vector3 endPos, out Vector3 endNormal))
        {
            // ... Start the Move coroutine ...
        }
    }
}
```

![gecko_Control_optimized](https://github.com/user-attachments/assets/5d851f04-31f0-47bd-9545-3c7fd1bfa8c6)

### Personal Contributions & Refinements

While following the tutorial, I focused on deep comprehension, which allowed me to refactor and extend the final product:
1.  **Body Height Reaction to Terrain:** Exposed the `bodyHeight` variable and integrated it into the `BodyAdjustmentUpdate` logic, allowing for real-time tweaking of the creature's resting height relative to the ground.
2.  **Manual Control System:** Designed and implemented the `ManualMovementUpdate` function from scratch, allowing for direct player control via keyboard, which proved invaluable for debugging and testing individual components.
3.  **Code Refactoring:** Assembled all systems into the final `GeckoController`, ensuring clean integration and optimizing the update order in `LateUpdate` for correct dependencies (Body -> Head -> Eyes).