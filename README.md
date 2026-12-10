# ASD-ex-10
# AIM:
Design a 3D solid model of a rectangular simply supported beam (`212224080007_simply support`) and perform a linear static structural simulation in the 3DEXPERIENCE platform using Structural Model Creation and Structural Scenario Creation, ensuring accurate solid section properties, proper end-support restraints, and reliable bending analysis.

# DESCRIPTION:
The 3D model and finite element setup were created in the 3DEXPERIENCE platform under `212224080007_simply support A.1`[cite: 10]. First, a rectangular prismatic beam was modeled in Part Design (`3D Shape01430732 A.1`) inside `PartBody` using the standard reference planes (`xy`, `yz`, and `zx` planes)[cite: 10]. Next, in the Structural Model Creation workbench (`Finite Element Model`), a 3D mesh (`Mesh (1/1)`) was generated across the beam, structural material properties were assigned under `Materials`, and `Solid Section.2` was defined under `Properties` to apply continuous solid material properties throughout the volume[cite: 10]. Finally, in the Structural Scenario Creation workbench (`Structural Analysis Case.1` under `Static Step.1`), simply supported restraints (`Boundary Conditions (1)`) were applied at both ends of the beam and a transverse distributed load (`Loads (1)`) was applied along the top of the beam to prepare the model for static structural solving[cite: 10].

The main aim of this simulation exercise is to demonstrate finite element setup and boundary condition modeling for a simply supported beam in 3DEXPERIENCE. This process helped in understanding how to assign `Solid Section` properties, configure pin-and-roller-equivalent displacement restraints on 3D solid geometry, and verify all simulation prerequisites in the Assistant panel[cite: 10].

# CHALLENGES FACED TO DEVELOP:
While setting up the simply supported beam simulation in 3DEXPERIENCE, applying realistic end supports to a 3D solid mesh without over-constraining axial movement or rotational bending freedom required careful selection of translational degrees of freedom. Linking the material definition and `Solid Section.2` property accurately to the `Finite Element Model` so that the Assistant checklist validated `Setup`, `Parts`, `Boundary Conditions`, `Loads`, and `Mesh` also required close attention[cite: 10]. Additionally, selecting the exact top surface/edge for the distributed load and verifying load orientation before running the solver took careful inspection. Overall, defining proper end-support constraints, assigning solid section properties, and validating simulation setup prerequisites were the primary challenges during development.

# SOLID MODELS:

<img width="1600" height="658" alt="212224080007_simu_2" src="https://github.com/user-attachments/assets/7911cf79-d73d-45a0-8610-ce2054c2741d" />


# INFERENCE:
The simply supported beam structural simulation developed in 3DEXPERIENCE demonstrates how 3D solid components can be discretized, assigned continuous `Solid Section` properties, and constrained at both ends to evaluate static bending behavior[cite: 10]. It highlights the importance of accurate boundary condition degrees of freedom, proper material and section property assignment, and systematic verification of simulation prerequisites prior to solving[cite: 10]. Overall, this exercise strengthens practical proficiency in finite element preprocessing, boundary restraint modeling, and static structural analysis within the 3DEXPERIENCE platform.
