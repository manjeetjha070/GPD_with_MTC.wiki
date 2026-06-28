Before presenting the integration of Grasp Pose Detection with motion planning, it is necessary to establish the foundational concepts and tools upon which the system is built. This chapter provides an overview of the key methods and technologies required for controlling a robotic arm in a pick-and-place task, covering perception, kinematics, motion planning, and the software frameworks used for implementation. First, the fundamentals of RGB-D cameras and point cloud processing are introduced, as these are the primary sensing modalities used to perceive the environment and generate grasp candidates. Second, the two principal camera configurations eye-in-hand and eye-to-hand are compared, as the choice of configuration directly affects perception quality, coordinate transformations, and system calibration. Third, the Kinova Gen3 6-DOF robotic arm and its workspace are described, providing the kinematic context for grasp execution. Fourth, the concepts of forward and inverse kinematics are explained, as inverse kinematics is essential for determining whether a detected grasp pose is reachable by the robot. Fifth, the principles of motion planning are discussed, including collision checking and trajectory generation, which are critical for safe and reliable execution. Sixth, the MoveIt2 framework and MoveIt Task Constructor are introduced as the primary software tools for motion planning and task-level sequencing. Finally, OctoMap is presented as the occupancy mapping framework used for real-time obstacle avoidance. Together, these fundamentals form the technical basis for the subsequent chapters on concept, implementation, and evaluation, and provide the necessary background for understanding how perception-based grasp detection is integrated with motion-aware execution to enable autonomous pick-and-place of unknown objects.
## RGB-D Camera and Point Clouds
An RGB-D camera provides both color information and depth information from the environment. As illustrated in **Figure 2**, the camera system consists of two primary components: an RGB camera unit and a depth module. The RGB camera unit captures color information for each pixel in the scene. The depth module, which typically employs infrared (IR) projection and imaging, captures distance information by measuring how far each pixel is from the camera. The depth module includes an IR projector, an IR camera, and associated optics such as a taking lens and beam splitter, which work together to calculate depth values based on the time-of-flight or structured light principle.

Once the camera has acquired both color and depth data, these two information streams are aligned and fused. For each pixel in the depth image, there is a corresponding color value from the RGB image. This combined data is then converted into a 3D point cloud representation, where every point in space is defined by its XYZ coordinates (derived from depth) and optionally its RGB color values (derived from the RGB camera). The field of view (FOV) and field of illumination (FOI) determine which parts of the scene are captured, with a practical near and far range limiting the effective sensing distance.

<figure>
    <img src="https://github.com/user-attachments/assets/0d31a4c9-bfda-445b-982e-c87786631f1c" width="450" alt="Figure 2: RGB-D camera architecture" />
    <figcaption>
        <strong>Figure 2:</strong> RGB-D camera architecture showing the RGB camera unit and depth module. 
        <a href="https://www.researchgate.net/figure/Schematic-diagram-of-the-depth-video-camera13_fig2_220234154">researchgate</a>
    </figcaption>
</figure>

---

## Camera Configuration
The placement of the RGB-D camera relative to the robot affects perception and grasp planning. Two primary configurations exist:

### Eye-in-Hand

The camera is mounted on the robot's end-effector and moves with the gripper. This provides close-range, detailed views of objects from multiple angles. However, it requires continuous coordinate transformation updates and can suffer from self-occlusion (see **Figure 3(a)**).

### Eye-to-Hand

The camera is mounted at a fixed position in the workspace, separate from the robot arm. It provides a stable, global view of the entire scene. Coordinate transformation is simple and requires only a one-time calibration (see **Figure 3(b)**).
<figure>
    <img src="https://github.com/user-attachments/assets/eaea9820-13fa-4850-9184-17379fe2da64" width="400" alt="Figure 3: Camera configurations" />
    <figcaption>
        <strong>Figure 3:</strong> Camera configuration 
        <a href="https://www.researchgate.net/figure/a-Eye-in-hand-and-beye-to-hand_fig12_368635691">researchgate</a>
    </figcaption>
</figure>

---

## Kinova Gen3 6DOF Arm
The Kinova Gen3 is a 6-DOF robotic manipulator used in this project for autonomous pick-and-place operations, as shown in **Figure 3**. While the arm is a versatile platform capable of supporting a wide range of manipulation tasks including assembly, inspection, and human-robot collaboration, the present work focuses specifically on tabletop object clearing. The arm consists of six revolute joints that provide flexible movement and orientation in 3D space; joints 1, 4, and 6 are continuous rotational joints capable of unlimited rotation, while joints 2, 3, and 5 operate within limited angular ranges to provide controlled arm motion. A camera unit is mounted in the setup to capture RGB-D data and generate point clouds for object perception and grasp detection. At the end of the robotic arm, a Robotiq 2F-85 parallel gripper is attached as the end-effector, responsible for grasping, lifting, and placing objects during task execution. The Robotiq 2F-85 is a two-finger adaptive gripper with an 85 mm maximum stroke, suitable for grasping a wide variety of objects.
<figure>
    <img src="https://github.com/user-attachments/assets/e187d1a4-1a31-4873-b424-1af0f7b2efe1" width="400" alt="Figure 4: Kinova Gen3 6DOF arm" />
    <figcaption>
        <strong>Figure 4:</strong> Kinova Gen3 6DOF arm
    </figcaption>
</figure>

### Arm Workspace
The workspace of the Kinova Gen3 defines the reachable positions of the end effector. As shown in **Figure 4**, the maximum horizontal reach is approximately 891.8 mm. The arm rotates about its base, while the shoulder and elbow joints position the end effector in different orientations. The joint motion range of approximately ±138.1° defines the reachable sweep area. The combination of six revolute joints and multiple link lengths enables flexible movement within the operational region. A large workspace is essential for pick-and-place applications because it allows the robot to reach objects at different positions efficiently.
<figure>
    <img src="https://github.com/user-attachments/assets/51cfe750-837a-4dde-bdbc-f286bab2807e" width="450" alt="Figure 5: Kinova Gen3 workspace" />
    <figcaption>
        <strong>Figure 5:</strong> Kinova Gen3 6DOF arm workspace [Kinova® Gen3 robot user guide]
    </figcaption>
</figure>

---

## Kinematics and Inverse Kinematics
Kinematics describes the relationship between a robot's joint values and its end-effector pose (position and orientation) in space. Two fundamental problems exist in robotic kinematics: forward kinematics and inverse kinematics (see **Figure 6**).

### Forward Kinematics

Forward kinematics computes the end-effector pose given a set of joint angles. For a robot with known link lengths and joint configurations, the forward kinematics solution is unique and straightforward to calculate. Given joint positions, forward kinematics answers the question: *Where will the end-effector be?*

### Inverse Kinematics

Inverse kinematics (IK) solves the opposite problem: given a desired end-effector pose, *what joint angles are required to achieve it?* Unlike forward kinematics, the inverse kinematics solution may have zero, one, or multiple solutions depending on the robot's configuration and the target pose.

<figure>
    <img src="https://github.com/user-attachments/assets/5970877a-d48f-4ab9-aa47-063535d423ac" width="400" alt="Figure 6: Forward and inverse kinematics" />
    <figcaption>
        <strong>Figure 6:</strong> Forward and inverse kinematics illustration 
        <a href="https://www.mathworks.com/discovery/inverse-kinematics.html">mathworks</a>
    </figcaption>
</figure>

---

## Motion Planning

Motion planning is the process of generating a collision-free path from the robot's current configuration to a desired target pose. Even when a good grasp pose is detected and inverse kinematics confirms that the pose is reachable, the robot must still determine whether it can safely travel to that pose without colliding with obstacles, the environment, or itself.

### A Simple Example

> [Click to play: Motion planning demonstration](https://github.com/user-attachments/assets/846764ea-11cd-42be-a5b4-52bb0c9d0328)

**Video 1:** Motion planning illustration. The current state and goal state are separated by an obstacle. Without planning, the robot may collide. A planner finds a collision-free path around the obstacle.

As shown in **Video 1**, consider a scenario where the robot's current state is on one side of an obstacle, and the desired goal state is on the opposite side. Without a motion planner, the robot might attempt to move directly toward the goal in a straight line, potentially colliding with the obstacle. A motion planner, however, searches for an alternative path that goes around the obstacle while avoiding collisions. The video illustrates this concept: the direct path intersects the obstacle, while the planned path safely navigates around it.

---

## MoveIt2

MoveIt2 is the ROS2-based version of the MoveIt motion planning framework. It provides a comprehensive set of functionalities for robotic manipulation, including:

- **Inverse kinematics:** Computing joint angles required to achieve a desired end-effector pose.
- **Collision checking:** Verifying that robot configurations and trajectories are free from collisions with the environment, obstacles, or self-collisions.
- **Trajectory execution:** Sending planned trajectories to the robot hardware for execution.
- **Environment representation:** Maintaining a planning scene that includes obstacles, collision objects, and the robot's kinematic model.

### MoveIt Task Constructor (MTC)
MoveIt Task Constructor (MTC) is a task-level planning framework built on top of MoveIt2. While MoveIt2 handles individual motion planning queries, MTC addresses the challenge of sequencing multiple manipulation actions into a complete task. Comprehensive documentation on MTC stages, containers, solvers, and implementation is available in the [MoveIt Task Constructor](https://moveit.picknik.ai/main/doc/concepts/moveit_task_constructor/moveit_task_constructor.html)

MTC divides a complex robotic task into smaller, manageable stages. For a pick-and-place operation, the following stages are used in this project

- **Current State:** Initializes the task with the robot's current joint configuration.
- **Open Gripper:** Opens the parallel gripper to prepare for approach.
- **Approach:** Moves the end effector to a pre-grasp position near the target object.
- **Generate Grasp Pose:** Generates candidate grasp poses around the object.
- **Compute IK:** Verifies that the grasp pose is kinematically reachable.
- **Close Gripper:** Closes the gripper to secure the object.
- **Attach Object:** Attaches the grasped object to the gripper in the planning scene.
- **Lift Object:** Raises the object clear of the table.
- **Move to Place:** Transports the object to the desired placement location.
- **Place Object:** Positions the object at the target location.
- **Open Gripper:** Opens the gripper to release the object.
- **Detach Object:** Detaches the object from the gripper in the planning scene.
- **Retreat:** Moves the gripper away from the placed object.
- **Move to Home:** Returns the arm to its home configuration.

Each stage can be planned independently if possible, allowing flexible and modular task construction. MTC also supports collision checking, grasp evaluation, and solution ranking across different stage combinations.

[![MTC pick-and-place demo](https://img.youtube.com/vi/PLACEHOLDER/0.jpg)](https://github.com/user-attachments/assets/096006e7-8578-4788-ac50-bd5d52b4816f)

**Video 2:** MoveIt Task Constructor pick-and-place execution.

### MoveIt OctoMap

OctoMap is an octree-based framework for representing 3D occupancy information of the environment. Unlike dense point clouds, OctoMap uses a hierarchical data structure where large empty spaces are stored at coarse resolution, while areas containing obstacles are subdivided into finer voxels. This makes OctoMap memory-efficient and computationally practical for motion planning.

In MoveIt2, OctoMap is integrated through the Occupancy Map Monitor, which builds and maintains a 3D representation of the environment using sensor data such as point clouds or depth images (see **Figure 6**). This occupancy map is passed directly to the collision checking library, enabling the robot to avoid obstacles during motion planning.

**Key configuration parameters include:**

- `octomap_resolution`: The size of voxels in meters (e.g., 0.05 m)
- `max_range`: Maximum sensor range for including points
- `octomap_frame`: Fixed coordinate frame for the occupancy representation

**In this project, OctoMap serves two critical functions:**

1. **Collision avoidance:** Ensuring planned trajectories avoid obstacles including the target object, tray, and surrounding clutter
2. **Dynamic scene representation:** Continuously updating the planning scene as new point cloud data arrives from the eye-in-hand camera

All MoveIt Task Constructor stages (approach, grasp, lift, place, retreat) reference the OctoMap during motion planning to generate collision-free trajectories.

<figure>
    <img src="https://github.com/user-attachments/assets/16937b72-2a00-4fba-8f1a-048af273ac91" width="400" alt="Figure 6: Octomap from pointcloud" />
    <figcaption>
        <strong>Figure 7:</strong> Octomap from pointcloud
    </figcaption>
</figure>