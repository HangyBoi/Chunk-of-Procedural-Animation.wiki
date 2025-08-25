# Learning Outcome 1: Research and Theory into IK

**Objective:** To conduct an in‐depth study on the fundamentals of procedural animation and inverse kinematics, creating a strong theoretical basis for practical implementation.

---

### Key Concepts Studied

My research phase focused on understanding the core principles that power IK systems. The key areas of investigation included:

*   **Forward vs. Inverse Kinematics:** Understanding the fundamental difference: FK calculates the end effector's position based on joint angles, while IK calculates the required joint angles to place the end effector at a desired position.
*   **Mathematical Principles:**
    *   **Vector Math:** Essential for defining positions, directions, and distances in 3D space.
    *   **Trigonometry:** The core of calculating angles within a simple 2D IK chain (e.g., using the Law of Cosines).
    *   **IK Solvers:** A high-level study of different solver methods like CCD (Cyclic Coordinate Descent) and FABRIK (Forward And Backward Reaching Inverse Kinematics), which are common in game development.
*   **Application in Unity:**
    *   **Animation Rigging Package:** Studied the official Unity documentation and tutorials to understand its component-based approach.
    *   **IK Constraints:** Learned the function of key constraints like `Two Bone IK`, `Multi-Parent`, and `LookAt`, which form the building blocks of a procedural rig.

### Research Documentation

*[OPTIONAL: Insert a screenshot of your notes, a mind-map, or link to a document if you have one. If not, you can delete this section or state "Research was documented through a series of annotated scripts and project prototypes."]*

### Key Takeaways for Implementation

This research directly informed the practical work in LO2 and LO3. The most critical takeaways were:

1.  **Goal-Oriented Animation:** IK shifts the mindset from "how do I animate this?" to "where does this limb need to be?".
2.  **Decoupling Legs from Body:** A procedural system requires that leg movements are independent of the main body's animation, allowing the body to move freely while the feet stay planted.
3.  **The Importance of Targets:** The entire system relies on logically defining `target` positions in space for the IK solver to reach. The primary challenge becomes *how to calculate where those targets should be* from one frame to the next.