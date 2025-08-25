# Learning Outcome 1: Research and Practical Foundation

**Objective:** To build a foundational understanding of procedural animation and Inverse Kinematics (IK) to prepare for practical implementation in Unity.

---

### Methodology

My approach combined initial theoretical research with a focused, hands-on implementation using official Unity resources. The goal was to quickly move from concept to practice to understand how these systems are applied in a real-world game development context.

### 1. Theoretical Study

Initial research involved studying foundational articles on the mathematics and logic behind Inverse Kinematics.

*   **Key Articles:**
    *   [*Inverse Kinematics in 2D: The Mathematics* (Alan Zucconi)](https://www.alanzucconi.com/2018/05/02/ik-2d-1/)
    *   [*Inverse Kinematics in 2D: The Code* (Alan Zucconi)](https://www.alanzucconi.com/2018/05/02/ik-2d-2/)
    *   [*Inverse Kinematics in 3D* (Alan Zucconi)](https://www.alanzucconi.com/2020/09/14/inverse-kinematics-in-3d/)

This research provided a high-level overview of the core mathematical principles, but a hands-on approach proved more effective for grasping the practical application within the Unity engine.

### 2. Practical Application: Unity Prototyping

To ground the theory, I successfully completed the official Unity Learn project: **"Prototyping a Procedural Animated Boss."** This tutorial was instrumental in understanding the practical workflow.

![boss_SHOWCASE](https://github.com/user-attachments/assets/d66c4aed-8d45-4434-8d79-8bedfa191590)

**Key Concepts Learned & Applied:**
*   **Unity Animation Rigging Package:** Became proficient in setting up the basic `Rig Builder` and `Rig` components required for any procedural animation.
*   **Damped Transform Constraint:** Implemented this constraint to create smooth, reactive follow-motion, a key component for secondary animation (e.g., tails, accessories).
*   **Two Bone IK Constraint:** Set up and configured IK for a two-legged creature, learning how to define the root, mid, and tip bones for the solver.
*   **C# Control with `IKFootSolver`:** Analyzed and understood the custom C# script that drives the IK logic, including how it uses raycasting to detect ground and position IK targets. This was the most critical takeaway for the subsequent project phases.

![2walker_SHOWCASE](https://github.com/user-attachments/assets/8e3b8b72-9a09-47bb-ba81-c984faeefafe)

### 3. Industry & Tooling Research

To understand the broader context, I researched how procedural animation is used in the industry.

*   **Inspirational Case Studies:** Analyzed the fluid, physics-based animations in games like **Rain World** and **Overgrowth** to understand the high-level goals of procedural animation.
*   **Industry-Standard Tools:** Investigated established Unity assets like **Final IK** and **Fast IK** to learn about common features and professional workflows for solving complex IK problems.

### Key Takeaways for LO2 & LO3

This foundational work directly prepared me for the next stages. The most important takeaways were:
1.  **Proficiency with the Animation Rigging Package** is the core technical skill required.
2.  The logic for procedural walking is driven by **C# scripts that calculate and move IK targets**, not by keyframed animations.
3.  As an engineer, my role is to **leverage pre-existing, well-rigged models** and focus on the systems and code that bring them to life.