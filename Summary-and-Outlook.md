## Summary

This project presented an integrated robotic pick and place framework combining Grasp Pose Detection (GPD) with MoveIt Task Constructor (MTC). The main contributions and achievements of this work are summarized as follows:

- **Created separate ROS2 wrapper for GPD:** The original GPD package was ported from ROS1 to ROS2. A trigger service was added to activate grasp detection on demand, making the system more efficient for pick-and-place tasks.

- **Developed an integrated grasping pipeline:** A complete pick-and-place pipeline was developed that combines GPD grasp detection with MoveIt Task Constructor (MTC), enabling autonomous grasping of unknown objects without prior object models.

- **Improved grasp selection:** A combined score function was introduced that considers not only the CNN-based GPD score but also additional metrics such as grasp height, top-down orientation, and distance to the robot. This significantly improved practical grasp selection compared to using only GPD scores.

- **Initiated obstacle avoidance with OctoMap:** OctoMap was integrated into the MoveIt2 planning scene, enabling collision-free motion planning. Dynamic obstacle avoidance was demonstrated where the robot successfully stopped execution when a new obstacle was placed in its path.

- **Demonstrated drawback of partial point cloud:** A key limitation was identified: partial point clouds can cause OctoMap to misinterpret large objects as smaller graspable objects, leading to failed grasp attempts. This highlights an important challenge for eye-in-hand perception systems.

The developed system successfully demonstrated that considering motion feasibility together with grasp quality significantly improves practical robotic grasp execution in cluttered environments.

---

## Outlook

Several directions for future work have been identified to further improve the system:

- **Multi-view point cloud fusion:** A separate node can be added for acquiring point clouds from multiple views and fusing them together. This would reduce noise, fill in occluded regions, and provide more complete object representations, addressing the partial point cloud drawback observed in the experiments.

- **Improved obstacle avoidance:** Obstacle avoidance can be tested and refined with proper, complete point cloud representations. This would enable more reliable dynamic replanning in cluttered environments.

- **Object segmentation:** Segmentation can be implemented to select specific objects of interest. This would allow the robot to grasp a particular object among multiple candidates rather than just any graspable object.

- **Mobile robot integration:** MoveIt can be integrated with a mobile robot base to reach grasp poses that are not reachable due to inverse kinematics limitations. This would extend the workspace and allow grasping from different approach directions.

- **Dynamic object grasping:** The system can be extended to handle dynamic objects (moving objects). This would require real-time perception, faster planning, and predictive tracking of object motion.

These future directions would further enhance the robustness, flexibility, and applicability of the system in real-world unstructured environments.

The project demonstrates an important step toward reliable autonomous robotic pick and place in real-world environments, bridging the gap between perception-based grasp detection and motion-aware task execution.