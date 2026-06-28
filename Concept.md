The main concept of this project is to combine perception-based grasp detection with motion-aware execution. Grasp Pose Detection (GPD) provides 6-DOF grasp candidates directly from point cloud data without requiring object models or segmentation. These candidates, along with their CNN-based confidence scores, are passed to a scoring function that rescore them based on task-specific heuristics such as grasp height, approach direction, and distance to the robot. The rescored grasps are then passed to MoveIt Task Constructor (MTC), which evaluates each grasp for kinematic feasibility using inverse kinematics and executes pick-and-place trajectories for the first feasible grasp. MoveIt OctoMap is integrated into the planning scene for real-time obstacle avoidance. The overall pipeline is shown in **Figure 11**.

<figure>
    <img src="https://github.com/user-attachments/assets/6ee84a87-d475-4262-bc44-4b9dc6856973" width="500" alt="Figure 11: System overview" />
    <figcaption align="center">
        <strong>Figure 11:</strong> System overview
    </figcaption>
</figure>