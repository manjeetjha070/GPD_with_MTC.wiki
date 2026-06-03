Early robotic grasping research focused on analytical and physics-based approaches, including force-closure analysis, contact modeling, and grasp stability estimation. These methods typically assume accurate object geometry and physical properties, which are difficult to obtain in real-world environments.

Recent advances in deep learning have significantly improved robotic grasp synthesis by enabling data-driven learning directly from visual observations. A comprehensive survey by Deep Learning Approaches to Grasp Synthesis: A Review <sup>[1]</sup> categorizes deep-learning-based grasp synthesis methods into four major paradigms: sampling-based methods, direct regression approaches, reinforcement learning methods, and exemplar-based techniques.

Sampling-based approaches generate multiple grasp candidates and evaluate them using learned grasp quality metrics. These methods often leverage point cloud representations and neural grasp evaluators to estimate grasp success probabilities. While sampling approaches are robust and interpretable, they can be computationally expensive due to the large number of candidate evaluations required.

Among the existing grasp synthesis paradigms, sampling-based methods remain widely adopted due to their robustness, interpretability, and strong generalization performance in cluttered environments. Consequently, this work focuses on the sampling-based Grasp Pose Detection <sup>[2]</sup> framework for 6-DoF grasp generation.

Although direct regression and reinforcement learning methods have demonstrated promising performance, these approaches often require large-scale training data, extensive computational resources, or complex policy optimization procedures. In contrast, sampling-based approaches such as GPD <sup>[2]</sup> provide a robust and computationally practical framework for grasp synthesis from partial point cloud observations.

---

## References

<a name="1"></a>
**[1]** Newbury, R., Gu, M., Chumbley, L., Mousavian, A., Eppner, C., Leitner, J., Bohg, J., Morales, A., Asfour, T., Kragic, D., Fox, D., & Cosgun, A. (2023). Deep Learning Approaches to Grasp Synthesis: A Review. *IEEE Transactions on Robotics*, 39(5), 3994–4017. doi:10.1109/TRO.2023.3280597

<a name="2"></a>
**[2]** Ten Pas, A., Gualtieri, M., Saenko, K., & Platt, R. (2017). Grasp Pose Detection in Point Clouds. *The International Journal of Robotics Research*, 36(13-14), 1455–1473. doi:10.1177/0278364917735594