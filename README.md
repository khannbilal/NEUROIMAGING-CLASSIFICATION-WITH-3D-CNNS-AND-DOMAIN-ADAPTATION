# Neuroimaging Classification with 3D CNNs and Domain Adaptation

# Overview
Developed a domain adaptive 3D convolutional neural network framework for neuroimaging classification. The model enhances cross center generalizability and robustness to domain shifts in MRI data through domain adversarial training, ensuring consistent diagnostic performance across heterogeneous datasets.

# Framework
Models: 3D ResNet, Domain Adversarial Neural Network (DANN)
Libraries: MONAI, PyTorch, TorchIO, Scikitlearn

# Scope
 Implement 3D CNNs for volumetric MRI classification.
 Integrate domain adversarial training to mitigate scanner and site variability.
 Conduct multidomain evaluation across ADNI and OASIS datasets.
 Apply balanced accuracy and AUC as core performance metrics.
 Analyze feature representations to validate domain invariance.

# Datasets Used:
 ADNI (Alzheimer’s Disease Neuroimaging Initiative) – 3D T1weighted MRI scans labeled by disease stage.
 OASIS (Open Access Series of Imaging Studies) – MRI volumes from cognitively normal and impaired subjects.

# Preprocessing Steps:
 Skull stripping and spatial normalization (MNI template).
 Intensity standardization and resampling to 1mm³ isotropic voxels.
 Augmentation: random flips, elastic deformation, Gaussian noise.
 Train–validation–test split ensuring center level independence.

 # Methodology

 1. 3D Feature Extraction

 Used 3D ResNet18 backbone initialized with MONAI medical weights.
 Extracted spatial–volumetric features from MRI volumes.

 2. Domain Adversarial Training

 Implemented gradient reversal layer (GRL) to enforce domain invariance.
 Simultaneously minimized classification loss (cross entropy) and maximized domain confusion.
 Trained with mixed domain batches (ADNI + OASIS) to learn generalized representations.

 3. Evaluation

 Metrics: Balanced Accuracy, ROCAUC, F1Score, Precision Recall AUC.
 Tested cross domain transfer (ADNI→OASIS and OASIS→ADNI).
 Visualized latent embeddings via tSNE to confirm domain alignment.

# Architecture (Textual Diagram)

                 ┌─────────────────────────────┐
                 │ Input 3D MRI Volume         │
                 └────────────┬────────────────┘
                              │
                 ┌────────────▼────────────┐
                 │ 3D ResNet Feature Extractor │
                 └────────────┬────────────┘
                              │
              ┌───────────────▼────────────────┐
              │ Shared Latent Representation    │
              └──────┬────────────────┬────────┘
                     │                │
       ┌─────────────▼──────────┐  ┌──▼────────────────────┐
       │ Clinical Label Classifier│  │ Domain Discriminator │
       │ (SoftMax Output)         │  │ (via GRL – reversed)│
       └──────────────────────────┘  └──────────────────────┘

# Results
| Dataset Pair (Train→Test) | Balanced Accuracy | ROCAUC  | F1Score  |
| ADNI → OASIS              | 91%               | 0.93    | 0.90     |
| OASIS → ADNI              | 88%               | 0.91    | 0.87     |

# Findings:
 Domain adversarial training significantly improved generalization under site variability.
 Latent space visualization confirmed reduced domain clustering.
 Outperformed baseline 3D CNN (without adaptation) by +7% accuracy.

# Conclusion
This project introduced a 3D domain adaptive CNN framework that enhances cross center neuroimaging classification robustness. By enforcing domain invariance via adversarial objectives, it achieved 91% balanced accuracy, demonstrating strong generalization and stability across medical imaging centers.

# Future Work
 Integrate self supervised pretraining (SimCLR3D) for improved representation learning.
 Explore multisource domain adaptation across additional centers.
 Incorporate attention based mechanisms for region-specific interpretability.
 Extend pipeline to multimodal neuroimaging (MRI + PET) integration.

# References
1. Ganin, Y. et al. (2016). Domain Adversarial Training of Neural Networks. JMLR.
2. He, K. et al. (2016). Deep Residual Learning for Image Recognition. CVPR.
3. MONAI Consortium. (2020). MONAI: Medical Open Network for AI.
4. Jack, C.R. et al. (2008). The Alzheimer’s Disease Neuroimaging Initiative (ADNI): MRI Methods. Neuroimage.
5. Marcus, D.S. et al. (2007). Open Access Series of Imaging Studies (OASIS): Cross-sectional MRI Data. JCN.

# Closest Research Paper:
> Ganin, Y. et al. “Domain Adversarial Training of Neural Networks.” Journal of Machine Learning Research, 2016.
> This paper underpins the adversarial domain adaptation method employed for improving MRIbased disease classification robustness.
