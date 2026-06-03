## Evaluation

The system was evaluated using a benchmark task with multiple objects of varying shapes and orientations. The evaluation focused on grasp detection quality, IK success rate, motion planning success, and overall pick-and-place execution reliability. Both the 15-channel and 3-channel versions of GPD were tested and compared.

---

### Experimental Setup

The experimental setup consisted of:

- <strong>RGB-D camera</strong> mounted in an eye-in-hand configuration (on the robot wrist)
- <strong>Robotic manipulator</strong> with a parallel jaw gripper
- <strong>ROS2-based control framework</strong> with MoveIt2
- <strong>GPD</strong> for grasp detection (both 15-channel and 3-channel versions)
- <strong>MoveIt2 and MTC</strong> for motion planning and task execution

---

### Object Set

<figure>
    <img src="https://raw.githubusercontent.com/YOUR_USERNAME/YOUR_REPO_NAME/wiki-images/RRS%20(ws%202025_26)%20object_handeling_Object_set.png" width="500" alt="Figure 17: Object set used for evaluation" />
    <figcaption align="center">
        <strong>Figure 17:</strong> Object set used for evaluation.
    </figcaption>
</figure>

The object set used for evaluation consisted of eight household and test objects with different shapes, sizes, and materials. These objects were selected to represent a diverse range of graspable geometries, including cuboid blocks, a pyramid, a lucky cat figurine, a controller, a stapler, and a paper punch as shown in <strong>Figure 17</strong>.

---

### Benchmark Task

The dense clutter benchmark task, adapted from Ten Pas et al. (2017) [1], was used to evaluate system performance. The procedure was as follows:

<ol>
    <li><strong>Randomly select 8 objects</strong> from the object set</li>
    <li><strong>Place objects on the table</strong> in a cluttered arrangement</li>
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

### Results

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

<figure>
    <video src="https://github.com/YOUR_USERNAME/YOUR_REPO_NAME/wiki/videos/RRS%20(ws%202025_26)%20object_handeling_MTC_15channel.mp4" controls width="500"></video>
    <figcaption>
        <strong>Video 3(a):</strong> 15-channel GPD pick-and-place execution.
    </figcaption>
</figure>

---

<h4>Video 3(b): 3-channel GPD pick-and-place execution</h4>

<figure>
    <video src="https://github.com/YOUR_USERNAME/YOUR_REPO_NAME/wiki/videos/RRS%20(ws%202025_26)%20object_handeling_MTC_3channel.mp4" controls width="500"></video>
    <figcaption>
        <strong>Video 3(b):</strong> 3-channel GPD pick-and-place execution.
    </figcaption>
</figure>

---

### Discussion of Results

<h4>Success Rate</h4>

The 15-channel configuration achieved a <strong>95% grasp success rate</strong>, significantly higher than the 88% achieved by the 3-channel configuration. This confirms that the additional channels (occupied surface, unobserved space, and surface normals from three projections) provide richer geometric information to the CNN, leading to more accurate grasp classification.

Despite the lower success rate, both configurations achieved <strong>100% object removal</strong> – all 40 objects were eventually cleared from the table. The 3-channel configuration required more grasp attempts (45 vs. 42) due to its lower precision.

<h4>Processing Time</h4>

The 15-channel configuration processed each scene in approximately <strong>5 seconds</strong>, while the 3-channel configuration required approximately <strong>25 seconds</strong>. This counter-intuitive result (3-channel being slower) was due to <strong>partial point clouds</strong> in the 3-channel experiments. The 3-channel version, being less accurate, required multiple re-sensing attempts when grasps failed, and the grasp detection process was prolonged by the need of point cloud acquisition in xy plane to get surface normal vectors.

<h4>Failure Analysis</h4>

Specific failures observed during evaluation included:

<ul>
    <li><strong>Lucky Cat:</strong> Failed to be picked 3 times in the 3-channel configuration and 2 times in the 15-channel configuration. The primary reason was <strong>noise in the point cloud</strong> and <strong>partial point cloud</strong> data, particularly around the cat's head and base, which caused incorrect grasp candidate generation.</li>
    <li><strong>White Block and Paper Punch:</strong> Each failed once in the 3-channel configuration due to <strong>noise and partial point clouds</strong>. These objects have smooth, feature-poor surfaces that are challenging for the 3-channel encoder to represent accurately.</li>
</ul>

---

## Drawback of Partial Point Cloud

<figure>
    <video src="https://github.com/YOUR_USERNAME/YOUR_REPO_NAME/wiki/videos/RRS%20(ws%202025_26)%20object_handeling_Drawback_partial_pointclouds.mp4" controls width="500"></video>
    <figcaption>
        <strong>Video 4:</strong> Drawback of partial point cloud – a large wooden block is partially observed, causing point clouds to represent it as smaller and graspable, leading to a failed grasp attempt.
    </figcaption>
</figure>

A limitation was observed with partial point clouds. In one test scenario, a <strong>large wooden block</strong> was placed in the workspace. However, due to the camera's limited field of view and the eye-in-hand configuration, only a <strong>partial point cloud</strong> of the block was captured. The sensor could only see a portion of the object, while the rest remained unobserved.

Because point clouds represent only the observed geometry, it caused the system to misinterpret the large wooden block as a <strong>smaller, graspable object</strong>. Based on this incorrect representation, GPD generated grasp candidates and the robot attempted to grasp the block. Naturally, the grasp failed because the actual object was too large to fit between the gripper fingers.

This drawback is illustrated in the accompanying <strong>Video 4</strong>.

---

## Obstacle Avoidance Using OctoMap

<figure>
    <video src="https://github.com/YOUR_USERNAME/YOUR_REPO_NAME/wiki/videos/RRS%20(ws%202025_26)%20object_handeling_Obstacle_Avoidance.mp4" controls width="500"></video>
    <figcaption>
        <strong>Video 5:</strong> Obstacle avoidance using OctoMap – a new obstacle is dynamically placed in the robot's path, and the robot stops execution to avoid collision.
    </figcaption>
</figure>

OctoMap was integrated into the MoveIt2 planning scene to enable collision-free motion planning. A demonstration was conducted to evaluate dynamic obstacle avoidance behavior. Initially, the robot perceived the scene, planned a collision-free trajectory to a target grasp pose, and began execution. While the robot was moving along the planned path, a new obstacle was <strong>dynamically placed</strong> in its trajectory. The OctoMap, which continuously updates with new sensor data, detected the newly introduced obstacle in the planning scene. As a result, MoveIt2 immediately <strong>stopped the execution</strong> to prevent collision. This behavior confirms that the OctoMap-based collision checking works effectively even during real-time execution.

---

## References

<hr />

<p>
    <strong>[1]</strong> Ten Pas, A., Gualtieri, M., Saenko, K., &amp; Platt, R. (2017). Grasp Pose Detection in Point Clouds. <em>The International Journal of Robotics Research</em>, 36(13-14), 1455–1473. 
    <a href="https://doi.org/10.1177/0278364917735594">doi:10.1177/0278364917735594</a>
</p>