The system was evaluated using a benchmark task with multiple objects of varying shapes and orientations. The evaluation focused on grasp detection quality, IK success rate, motion planning success, and overall pick-and-place execution reliability. Both the 15-channel and 3-channel versions of GPD were tested and compared.

---

## Experimental Setup

The experimental setup consisted of:

- **Robot:** Kinova Gen3 6-DOF robotic arm
- **End-effector:** Robotiq 2F-85 parallel gripper
- **Camera:** Intel RealSense D415 RGB-D camera mounted in an eye-in-hand configuration (on the robot wrist)
- **Control Framework:** ROS2 (Jazzy) with MoveIt2 for motion planning
- **Grasp Detection:** GPD with pre-trained models (both 15-channel and 3-channel versions evaluated)

---

### Object Set

The object set used for evaluation consisted of eight objects with different shapes, sizes, and materials. These objects were selected to represent a diverse range of graspable geometries, including cuboid blocks, a pyramid, a lucky cat figurine, a controller, a stapler, and a paper punch as shown in <strong>Figure 17</strong>.

<figure>
    <img src="https://github.com/user-attachments/assets/a2f95f5f-6b4c-4aba-9981-ae3a0dfbd1a3" width="500" alt="Figure 17: Object set used for evaluation" />
    <figcaption align="center">
        <strong>Figure 17:</strong> Object set used for evaluation.
    </figcaption>
</figure>

---

### Benchmark Task

The dense clutter benchmark task, adapted from Ten Pas et al. (2017) [1], was used to evaluate system performance. The procedure was as follows:

<ol>
    <li><strong>All 8 objects objects</strong> from the object set</li>
    <li><strong>Place objects on the table</strong> in a cluttered arrangement: objects are placed randomly within a defined area with no deliberate spacing between them, allowing them to touch or rest against one another./li>
    <li><strong>Run grasp algorithm</strong> (excluding grasps whose inverse kinematics solution was not found)</li>
    <li><strong>Terminate</strong> once any of the following events occur:
        <ul>
            <li>No objects remain on the table</li>
            <li>No grasp hypotheses were found after 3 attempts</li>
            <li>The same failure occurs on the same object 3 times</li>
        </ul>
    </li>
</ol>

---

## Results

The experiment was conducted for <strong>5 rounds</strong> with 8 objects per round, resulting in 40 total objects processed for each configuration (15-channel and 3-channel). The results are summarized in <strong>Table 1</strong>.

<table style="margin-left: auto; margin-right: auto; text-align: center; border-collapse: collapse; width: 80%; border: 1px solid #ddd;">
    <caption align="bottom"><strong>Table 1:</strong> Comparison of 15-channel and 3-channel GPD performance.</caption>
    <thead>
        <tr>
            <th style="border: 1px solid #ddd; padding: 8px;">Metric</th>
            <th style="border: 1px solid #ddd; padding: 8px;">15-Channel</th>
            <th style="border: 1px solid #ddd; padding: 8px;">3-Channel</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td style="border: 1px solid #ddd; padding: 8px;"><strong>Num Objects</strong></td>
            <td style="border: 1px solid #ddd; padding: 8px;">40</td>
            <td style="border: 1px solid #ddd; padding: 8px;">40</td>
        </tr>
        <tr>
            <td style="border: 1px solid #ddd; padding: 8px;"><strong>Num Grasp Attempts</strong></td>
            <td style="border: 1px solid #ddd; padding: 8px;">42</td>
            <td style="border: 1px solid #ddd; padding: 8px;">45</td>
        </tr>
        <tr>
            <td style="border: 1px solid #ddd; padding: 8px;"><strong>Num Grasp Successes</strong></td>
            <td style="border: 1px solid #ddd; padding: 8px;">40</td>
            <td style="border: 1px solid #ddd; padding: 8px;">40</td>
        </tr>
        <tr>
            <td style="border: 1px solid #ddd; padding: 8px;"><strong>% Grasps Successful</strong></td>
            <td style="border: 1px solid #ddd; padding: 8px;">95%</td>
            <td style="border: 1px solid #ddd; padding: 8px;">88%</td>
        </tr>
        <tr>
            <td style="border: 1px solid #ddd; padding: 8px;"><strong>% Objects Removed</strong></td>
            <td style="border: 1px solid #ddd; padding: 8px;">100%</td>
            <td style="border: 1px solid #ddd; padding: 8px;">100%</td>
        </tr>
        <tr>
            <td style="border: 1px solid #ddd; padding: 8px;"><strong>Average Time</strong></td>
            <td style="border: 1px solid #ddd; padding: 8px;">Approx. 5 sec</td>
            <td style="border: 1px solid #ddd; padding: 8px;">Approx. 25 sec</td>
        </tr>
    </tbody>
</table>

<p><strong>Videos:</strong> Demonstration of pick-and-place execution using <strong>Video 3(a)</strong> 15-channel GPD and <strong>Video 3(b)</strong> 3-channel GPD.</p>

---

<h4>Video 3(a): 15-channel GPD pick-and-place execution</h4>

https://github.com/user-attachments/assets/a4a6d89f-f01d-4d02-a35b-b7ff403373b8

---

<h4>Video 3(b): 3-channel GPD pick-and-place execution</h4>

https://github.com/user-attachments/assets/c4bb91ff-e395-412b-977b-99cf31757f89

---

## Discussion of Results

<h4>Success Rate</h4>

The 15-channel configuration achieved a <strong>95% grasp success rate</strong>, significantly higher than the 88% achieved by the 3-channel configuration. This confirms that the additional channels (occupied surface, unobserved space, and surface normals from three projections) provide richer geometric information to the CNN, leading to more accurate grasp classification.

Despite the lower success rate, both configurations achieved <strong>100% object removal</strong> – all 40 objects were eventually cleared from the table. The 3-channel configuration required more grasp attempts (45 vs. 42) due to its lower recall.

<h4>Processing Time</h4>

The 15-channel configuration processed each scene in approximately <strong>5 seconds</strong>, while the 3-channel configuration required approximately <strong>25 seconds</strong>. The 15-channel configuration processed each scene in approximately 5 seconds, while the 3-channel configuration required approximately **25 seconds**. This counter-intuitive result (3-channel being slower) is due to the way the 3-channel descriptor is computed: it projects the point cloud onto the XY plane and then computes surface normals in the X, Y, and Z directions from this projection. In the presence of partial point clouds, fewer points are available in the XY plane, which increases the computation time for normal estimation and grasp candidate encoding.

In contrast, when the camera orientation was adjusted in simulation to provide a more complete view of the objects, resulting in a higher density of points in the XY plane, the 3-channel configuration processed each scene in approximately **2–3 seconds**. This confirms that the increased processing time in the real-world experiments is caused by partial point clouds due to the eye-in-hand camera configuration, rather than the 3-channel descriptor itself being computationally more expensive
<h4>Failure Analysis</h4>

Specific failures observed during evaluation included:

<ul>
    <li><strong>Lucky Cat:</strong> Failed to be picked 3 times in the 3-channel configuration and 2 times in the 15-channel configuration. The primary reason was <strong>noise in the point cloud</strong> and <strong>partial point cloud</strong> data, particularly around the cat's head and base, which caused incorrect grasp candidate generation.</li>
    <li><strong>White Block and Paper Punch:</strong> Each failed once in the 3-channel configuration due to <strong>noise and partial point clouds</strong>.
</li>
</ul>

---

## Limitation: Partial Point Cloud

A limitation was observed with partial point clouds. In one test scenario, a <strong>large wooden block</strong> was placed in the workspace. However, due to the camera's limited field of view and the eye-in-hand configuration, only a <strong>partial point cloud</strong> of the block was captured. The sensor could only see a portion of the object, while the rest remained unobserved.

Because point clouds represent only the observed geometry, it caused the system to misinterpret the large wooden block as a <strong>smaller, graspable object</strong>. Based on this incorrect representation, GPD generated grasp candidates and the robot attempted to grasp the block. Naturally, the grasp failed because the actual object was too large to fit between the gripper fingers.

This drawback is illustrated in the accompanying <strong>Video 4</strong>.


https://github.com/user-attachments/assets/f814f9d7-8338-43d8-afd2-4e52d6a5213c

Video 4: Drawback of partial point cloud – a large wooden block is partially observed, causing point clouds to represent it as smaller and graspable, leading to a failed grasp attempt.

---

## Obstacle Avoidance Using OctoMap

OctoMap was enabled in the MoveIt2 planning scene to enable collision-free motion planning. A demonstration was conducted to evaluate dynamic obstacle avoidance behavior. Initially, the robot perceived the scene, planned a collision-free trajectory to a target grasp pose, and began execution. While the robot was moving along the planned path, a new obstacle was <strong>dynamically placed</strong> in its trajectory. The OctoMap, which continuously updates with new sensor data, detected the newly introduced obstacle in the planning scene. As a result, MoveIt2 immediately <strong>stopped the execution</strong> to prevent collision <strong>Video 5</strong> . This behavior confirms that the OctoMap-based collision checking works effectively even during real-time execution.

https://github.com/user-attachments/assets/5c4f70e3-952e-4f1b-b102-9d8311c21e98

Video 5: Obstacle avoidance using OctoMap – a new obstacle is dynamically placed in the robot's path, and the robot stops execution to avoid collision.

---

## References

<hr />

<p>
    <strong>[1]</strong> Ten Pas, A., Gualtieri, M., Saenko, K., &amp; Platt, R. (2017). Grasp Pose Detection in Point Clouds. <em>The International Journal of Robotics Research</em>, 36(13-14), 1455–1473. 
    <a href="https://doi.org/10.1177/0278364917735594">doi:10.1177/0278364917735594</a>
</p>