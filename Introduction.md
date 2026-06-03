Of the most important research areas in robotic manipulation and autonomous systems, few are as fundamental as the ability to interact with unknown objects in unstructured environments. A robot operating in real-world environments must be capable of detecting objects, estimating stable grasp poses, and executing collision-free motions to manipulate those objects successfully. This becomes particularly challenging in cluttered and unstructured environments where object orientation, shape, and placement are not predefined.

Robotic grasping systems relied heavily on analytical models, predefined object geometries, and manually designed grasp strategies. Although such methods worked effectively in controlled industrial environments, they lacked adaptability when dealing with unknown or partially occluded objects. Recent advancements in deep learning and 3D perception have significantly improved robotic grasping by enabling robots to learn grasp representations directly from sensor data.

A typical pick-and-place system is shown in ('''Figure 1'''). Here, a robotic arm equipped with an onboard RGB camera operates over a tray containing multiple identical objects. Because the objects are known a priori and all instances share the same geometry, the system can rely on predefined grasp poses or template-based detection. The robot's task is simply to locate any instance of the known object, execute a precomputed grasp, and transport it to a desired placement location. This approach works efficiently for repetitive industrial workflows where object identity and geometry are fully known.


<figure>
    <img src="https://github.com/user-attachments/assets/d52d2d51-9537-42c6-8f57-7875f09c440a" alt="Conventional pick-and-place setup" width="450">
    <figcaption>
        <strong>Figure 1:</strong> Conventional pick-and-place setup with known identical objects.
        <a href="https://www.cambrianrobotics.ai/product">cambrianrobotics</a>
    </figcaption>
</figure>


In contrast, this project addresses the more general scenario where the robot has no prior knowledge of the objects it must manipulate. The robot is not required to identify what an object is, only where and how to grasp it such that the grasp is both geometrically stable and kinematically feasible. Rather than relying on object recognition, the proposed system perceives the scene using an RGB-D camera, directly generates grasp candidates from point cloud data, and evaluates their kinematic feasibility before execution.

This project focuses on integrating Grasp Pose Detection (GPD) with MoveIt Task Constructor (MTC) to create an autonomous pick-and-place pipeline for unknown objects. GPD is used to detect multiple grasp candidates directly from point clouds, while MoveIt Task Constructor is used to evaluate and execute feasible grasp trajectories. The main goal of the project is to bridge the gap between perception and motion execution by selecting grasps that are not only geometrically stable but also kinematically feasible for the robot.

The developed system combines RGB-D perception, grasp pose detection, inverse kinematics, motion planning, and task-level execution into a unified robotic manipulation framework capable of picking and placing arbitrary objects without any prior object information.
