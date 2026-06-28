Early robotic grasping research focused on analytical and physics-based approaches, including force-closure analysis, contact modeling, and grasp stability estimation. These methods typically assume accurate object geometry and physical properties, which are difficult to obtain in real-world environments.

Recent advances in deep learning have significantly improved robotic grasp synthesis by enabling data-driven learning directly from visual observations. A comprehensive survey by Deep Learning Approaches to Grasp Synthesis: A Review <sup>[1]</sup> categorizes deep-learning-based grasp synthesis methods into four major paradigms: sampling-based methods, direct regression approaches, reinforcement learning methods, and exemplar-based techniques.

Sampling-based approaches generate multiple grasp candidates and evaluate them using learned grasp quality metrics. These methods often leverage point cloud representations and neural grasp evaluators to estimate grasp success probabilities. While sampling approaches are robust and interpretable, they can be computationally expensive due to the large number of candidate evaluations required.

Among the existing grasp synthesis paradigms, sampling-based methods remain widely adopted due to their robustness, interpretability, and strong generalization performance in cluttered environments. Consequently, this work focuses on the sampling-based Grasp Pose Detection <sup>[2]</sup> framework for 6-DoF grasp generation.

Although direct regression and reinforcement learning methods have demonstrated promising performance, these approaches often require large-scale training data, extensive computational resources, or complex policy optimization procedures. In contrast, sampling-based approaches such as GPD <sup>[2]</sup> provide a robust and computationally practical framework for grasp synthesis from partial point cloud observations. Following section explains GPD in detail.

---

## Grasp Pose Detection (GPD)

Grasp Pose Detection <sup>[1]</sup> is a method for detecting 6-DOF grasp configurations directly from point cloud data without requiring object models or segmentation. Unlike traditional approaches that first estimate object pose and then plan grasps, GPD treats grasp perception analogously to object detection in computer vision.

### Step 1: Pre-process Point Cloud

The raw point cloud from the RGB-D camera is first pre-processed to reduce noise and computational cost. This involves voxelization to downsample the cloud, removal of statistical outliers, and filtering of points outside the region of interest.

### Step 2: Define Region of Interest (ROI)

The region of interest defines where in the workspace grasps should be detected. The ROI can be the entire workspace, a tabletop area, or a rough bounding box around objects of interest.

### Step 3: Sampling Grasp Candidates

The goal of grasp candidate sampling is to find a large set of 6-DOF hand poses where a grasp might be located. These grasp candidates should be distributed over the graspable portions of the object surface as evenly as possible.

Let **W** ⊆ ℝ³ denote the robot workspace. Let **C** ⊂ **W** denote the set of points in the 3D point cloud perceived by the depth sensor. Let **R** ⊂ **W** denote the region of interest where grasps will be detected. Let B(h) ⊆ **W** denote the volume occupied by the hand in configuration h ∈ **R** when the fingers are fully open. Define the **closing region**, C(h) ⊆ **W**, as the volumetric region swept out by the fingers when they close. Grasp candidates are sampled to satisfy two conditions:

**Condition 1:** The body of the hand is not in collision with the point cloud:

`B(h) ∩ C = ∅`

**Condition 2:** The closing region of the hand contains at least one point from the cloud:

`C(h) ∩ C ≠ ∅`

Assuming a noisy point cloud, neither condition is strictly necessary or sufficient. However, hands that do not satisfy either condition are poor grasp candidates. While a grasp might exist that does not satisfy Condition 2, the grasped surfaces would be completely invisible to the sensor, making it difficult to accurately predict whether the hand pose would result in a successful grasp.

**The sampling process works as follows:**

1. **Random point sampling:** Sample N points uniformly at random from **C** ∩ **R**, the portion of the point cloud that intersects the region of interest.

2. **Compute local reference frame:** For each sampled point p, calculate a local reference frame by evaluating the eigenvectors of the matrix:

   `M(p) = Σ[q ∈ C ∩ Br(p)] n̂(q) n̂(q)ᵀ`

   where n̂(p) is the outward pointing unit surface normal at p, calculated using standard methods, and Br(p) denotes the r-ball (sphere of radius r) about the point p.

   Let F(p) = [v₃(p) v₂(p) v₁(p)] denote the orthogonal Darboux frame at p (see **Figure 8**), where:
   - v₁(p) corresponds to the largest eigenvalue of M(p) (axis of minor principal curvature)
   - v₂(p) corresponds to the middle eigenvalue (axis of major principal curvature)
   - v₃(p) corresponds to the smallest eigenvalue (smoothed estimate of the surface normal)

<figure>
    <img src="https://github.com/user-attachments/assets/197bfa46-f4bd-4fca-b10b-6413708aca9e" width="400" alt="Figure 8: Coordinate frame with hand superimposed" />
    <figcaption>
        <strong>Figure 8:</strong> Coordinate frame of F(p) with the hand superimposed at the origin. <sup>[1]</sup>
    </figcaption>
</figure>

   The frame F(p) is rotated by 180 degrees as needed to make v₃(p) point outward from the object surface.

3. **Local grid search:** In the reference frame of each sample, perform a grid search over a two-dimensional grid G = Y × Φ, where Y and Φ are discretized sets of values along the y-axis and about the z-axis in the F(p) reference frame.

4. **Push hand forward:** For each (y, φ) ∈ G, apply the corresponding translation and rotation relative to the F(p) coordinate frame. Let T_{x,y,φ} ∈ ℝ⁴ˣ⁴ denote the homogeneous transform that describes a translation of x, y in the x,y plane and a rotation of φ about the z-axis. The reference frame of the hand at an offset of x, y, φ relative to F(p) is F(p)T_{x,y,φ}. Then, push the hand forward along the negative x-axis until one of the fingers or the hand base makes contact with the point cloud. Let F(h_{y,φ}) be the hand at grid cell y,φ that has been pushed forward until making contact with the cloud:

   `F(h_{y,φ}) = F(p)T_{x*,y,φ}`

   where x* = min{x ∈ ℝ} such that B(h_{x,y,φ}(p)) ∩ C = ∅.

   A hand h_{y,φ} is added to the set of grasp candidates H if the closing region C(h_{y,φ}) contains at least one point from the cloud.

### Step 4: Encode Each Candidate

Each grasp candidate is converted into an image-like representation suitable for input to a convolutional neural network. The volume between the gripper fingers is analyzed, distinguishing between occupied space (object surfaces) and unobserved space (occluded regions). This 3D volume is then projected into three orthogonal 2D views (see **Figure 9**):
- Projection along the x-axis
- Projection along the y-axis
- Projection along the z-axis

<figure>
    <img src="https://github.com/user-attachments/assets/9c4a693a-24cf-49e0-b2fd-7e9db42bc8ca" width="400" alt="Figure 9: Encoding grasp candidates into three orthogonal 2D views" />
    <figcaption>
        <strong>Figure 9:</strong> Encoding grasp candidates – the volume between the gripper fingers is projected into three orthogonal 2D views. <sup>[1]</sup>
    </figcaption>
</figure>

For each projection, five channels of information are extracted (see **Figure 10**):
- **Occupied surface (Io):** Heightmap of points in contact with the object (1 channel)
- **Unobserved space (Iu):** Regions occluded from the sensor view (1 channel)
- **Surface normals (In):** Orientation of object surfaces (3 channels)
<figure>
    <img src="https://github.com/user-attachments/assets/2db11d96-fb7b-4e36-b867-137eea44a73b" width="400" alt="Figure 10: Input channel representation" />
    <figcaption>
        <strong>Figure 10:</strong> Input channel representation. <sup>[1]</sup>
    </figcaption>
</figure>

This results in a **15-channel input (3 projections × 5 channels)**. Alternatively, a faster **3-channel** input using only surface normals from a single projection can be used for time-sensitive applications.

### Step 5: Score Candidate Using CNN

A four-layer convolutional neural network assigns a quality score to each grasp candidate. The CNN outputs a probability indicating how likely the candidate is to result in a successful grasp.

The network is trained on a real dataset (BigBird), which pairs real point clouds with complete object meshes. To label each grasp candidate as a good grasp or not, the method uses frictionless antipodal grasp as the labeling criterion:
- Two contact points oppose each other
- Forces balance each other
- For any positive coefficient of friction, there exists a neighborhood around a frictionless antipodal grasp that is force closure

### Step 6: Evaluation Metric for Classifier

Instead of using standard classification accuracy, GPD uses Recall at High Precision (RAHP) as the evaluation metric. This is because accuracy alone can be misleading in grasp detection. False positives are particularly dangerous – a single bad grasp can cause the entire system to fail.

The RAHP metric is achieved by adjusting the classifier acceptance threshold. By setting a very high precision threshold (e.g., 99%), the number of false positives is minimized, even if recall (the proportion of true positives found) decreases. Since thousands of grasp candidates are generated, even a low recall yields many viable grasps (see **Figure 11**).

<figure>
    <img src="https://github.com/user-attachments/assets/f4f0727f-269c-4088-944d-6c071cd172e7" width="400" alt="Figure 11: Precision-recall diagram" />
    <figcaption>
        <strong>Figure 11:</strong> Precision-recall diagram – precision measures how many retrieved items are relevant; recall measures how many relevant items are retrieved. 
        <a href="https://en.wikipedia.org/wiki/Precision_and_recall">Precision and recall</a>
    </figcaption>
</figure>

After getting the grasp from the classifier the overall grasp success rate of GPD is calculated as:

`Grasp Success Rate = Successful Grasps / Total Attempts`

---

## References

<a name="1"></a>
**[1]** Newbury, R., Gu, M., Chumbley, L., Mousavian, A., Eppner, C., Leitner, J., Bohg, J., Morales, A., Asfour, T., Kragic, D., Fox, D., & Cosgun, A. (2023). Deep Learning Approaches to Grasp Synthesis: A Review. *IEEE Transactions on Robotics*, 39(5), 3994–4017. doi:10.1109/TRO.2023.3280597

<a name="2"></a>
**[2]** Ten Pas, A., Gualtieri, M., Saenko, K., & Platt, R. (2017). Grasp Pose Detection in Point Clouds. *The International Journal of Robotics Research*, 36(13-14), 1455–1473. doi:10.1177/0278364917735594