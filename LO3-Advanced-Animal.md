
---

### Template 4: Learning Outcome 3 Page (`LO3-Advanced-Animal.md`)

```markdown
# Learning Outcome 3: More Advanced Bone-Based Animal

**Objective:** To implement a more complex character controller, building upon the skills from LO2 to include features like dynamic body orientation and target-following.

**Reference Tutorial:** This work was guided by the principles demonstrated in [Name of Tutorial Creator]'s tutorial on procedural animation. [Link to the tutorial here].

---

### Final Showcase

This demonstration shows the final creature navigating towards a moving target, with its body dynamically tilting to match the ground normal and its head independently tracking a point of interest.

*[INSERT GIF/VIDEO OF THE ADVANCED ANIMAL FOLLOWING A TARGET]*

*[INSERT ANOTHER GIF/VIDEO SHOWCASING THE HEAD LOOKING AROUND OR THE BODY TILTING ON A SLOPE]*

---

### Key Implemented Features

#### 1. Dynamic Target Following & Step Placement

Unlike the spider which moved in a straight line, this creature's movement is driven by a target `Transform` in the world. The desired step positions for each leg are calculated based on the body's current velocity and rotation, creating a more natural and predictive footfall pattern.

#### 2. Dynamic Body Orientation

The body's rotation is no longer static. It dynamically adjusts its `up` vector to match the average surface normal of the ground beneath its feet. This creates a compelling effect of the creature realistically conforming to slopes and bumps.

**Code Snippet: Body Orientation Logic**
```csharp
// Calculate the average normal from raycasts under each foot
Vector3 averageNormal = (footNormal1 + footNormal2 + footNormal3 + footNormal4).normalized;

// Smoothly rotate the body to align with the average normal
Quaternion targetRotation = Quaternion.FromToRotation(transform.up, averageNormal) * transform.rotation;
transform.rotation = Quaternion.Slerp(transform.rotation, targetRotation, Time.deltaTime * smoothingSpeed);