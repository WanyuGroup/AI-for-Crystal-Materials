# AI for Crystal Materials: Models and Benchmarks

<p align="center">
  <img alt="Paper entries: 414" src="https://img.shields.io/badge/Paper%20entries-414-2563EB?style=flat-square">
  <img alt="Research categories: 5" src="https://img.shields.io/badge/Research%20categories-5-0F766E?style=flat-square">
  <img alt="Datasets and resources: 23" src="https://img.shields.io/badge/Datasets%20%26%20resources-23-64748B?style=flat-square">
  <img alt="Coverage: 2007–2026" src="https://img.shields.io/badge/Coverage-2007--2026-64748B?style=flat-square">
</p>

A curated collection of papers on **AI for crystalline materials**, covering recent advances at leading machine learning conferences and journals (ICML, ICLR, NeurIPS, AAAI, npj, Nature Communications, etc.). We will keep this page updated.

**Related survey:** Crystalline Material Discovery in the Era of AI — [arXiv](https://arxiv.org/abs/2408.08044) · [ACM Computing Surveys](https://dl.acm.org/doi/10.1145/3794853)

## Contents

| Research area | Paper entries | Coverage |
| :--- | ---: | :---: |
| [Crystalline Material Physicochemical Property Prediction](#crystalline-material-physicochemical-property-prediction) | 95 | 2017–2026 |
| [Crystalline Material Generative Design](#crystalline-material-generative-design) | 141 | 2018–2026 |
| [Aiding Characterization](#aiding-characterization) | 58 | 2017–2026 |
| [Accelerating Theoretical Computation](#accelerating-theoretical-computation) | 83 | 2007–2026 |
| [Benchmark](#benchmark) | 37 | 2020–2026 |
| [Common Dataset](#common-dataset) | 23 resources | — |

> Papers are grouped by research area and listed by publication year, newest first. Within each year, the original collection order is retained, with newly added papers appended.

---

## Crystalline Material Physicochemical Property Prediction

**95 paper entries** · 2017–2026

### 2026

| Method | Paper | Venue | Links |
| :--- | :--- | :--- | :--- |
| **PRDNet** | Beyond Structure: Invariant Crystal Property Prediction with Pseudo-Particle Ray Diffraction | ICLR2026 | [**Paper**](https://openreview.net/forum?id=OfmurJrzlT) · [**Code**](https://github.com/Bin-Cao/PRDNet) |
| **CFT** | A Single Architecture for Representing Invariance Under Any Space Group | ICLR2026 | [**Paper**](https://openreview.net/forum?id=8LZrXh9hhL) |
| **MoMa** | MoMa: A Simple Modular Learning Framework for Material Property Prediction | ICLR2026 | [**Paper**](https://openreview.net/forum?id=jiSt3M25TP) · [**Code**](https://github.com/GenSI-THUAIR/MoMa) |
| **SpatialRead** | From atom to space: A region-based readout function for spatial properties of materials | ICLR2026 | [**Paper**](https://openreview.net/forum?id=v2oYZJ7Exo) |
| - | A crystal graph convolutional neural network framework for predicting stacking fault energy in concentrated alloys | npj Computational Materials, 2026 | [**Paper**](https://www.nature.com/articles/s41524-025-01915-9) |
| **PE-AG-GMoE** | Accelerating electron diffraction analysis using graph neural networks and attention mechanisms | npj Computational Materials, 2026 | [**Paper**](https://www.nature.com/articles/s41524-025-01927-5) · [**Code**](https://github.com/amdlou/PE-AG-GMoE) |
| **TSENN** | Accurate prediction of tensorial spectra using equivariant graph neural network | Nature Communications, 2026 | [**Paper**](https://www.nature.com/articles/s41467-026-69159-9) · [**Code**](https://github.com/qmatyanlab/TSENN) |
| **CLOUD** | CLOUD: A Scalable and Physics-Informed Foundation Model for Crystal Representation Learning | Nature Communications, 2026 | [**Paper**](https://www.nature.com/articles/s41467-026-70467-3) · [**Code**](https://github.com/BattModels/CLOUD) |
| **GoeCTP** | Revisiting the Canonicalization for Fast and Accurate Crystal Tensor Property Prediction | AAAI2026 | [**Paper**](https://ojs.aaai.org/index.php/AAAI/article/view/37004) |
| **FUSION** | Dataset Pruning via Fusing Uncertainty with Structural Information for Optimal Neural Training in Crystal Property Prediction | AAAI2026 | [**Paper**](https://doi.org/10.1609/aaai.v40i31.39863) · [**Code**](https://github.com/tetean/FUSION) |
| **SDCGNN<sub>dk</sub>** | Structure divide-and-conquer: dual graph representation for accurate ionic transport barrier prediction of inorganic compounds | npj Computational Materials, 2026 | [**Paper**](https://www.nature.com/articles/s41524-026-02058-1) · [**Code**](https://github.com/ZHW-YANN/SDCGNN-DK) |
| **PRISM** | PRISM: periodic representation with multiscale and similarity graph modelling for enhanced crystal structure property prediction | npj Computational Materials, 2026 | [**Paper**](https://www.nature.com/articles/s41524-026-02074-1) · [**Code**](https://github.com/imatge-upc/PRISM) |
| **ICL-FM** | In context learning foundation models for materials property prediction with small datasets | npj Computational Materials, 2026 | [**Paper**](https://www.nature.com/articles/s41524-026-02089-8) · [**Code**](https://github.com/usccolumbia/matFM) |
| **MatterChat** | A multimodal large language model for materials science | Nature Machine Intelligence, 2026 | [**Paper**](https://www.nature.com/articles/s42256-026-01214-y) · [**Code**](https://zenodo.org/records/18735881) |
| **AtomNet** | Physics-informed graph neural network representation learning for crystal property prediction | npj Computational Materials, 2026 | [**Paper**](https://www.nature.com/articles/s41524-026-02131-9) · [**Code**](https://github.com/JieCoa/AtomNet) |
| **LLM-AL** | Training-free active learning framework in materials science with large language models | npj Computational Materials, 2026 | [**Paper**](https://www.nature.com/articles/s41524-026-02136-4) · [**Code**](https://github.com/Toniaac/LLM-AL) |
| **CBNN** | Cross-material catalyst discovery via deep learning | Nature Materials, 2026 | [**Paper**](https://www.nature.com/articles/s41563-026-02622-6) · [**Code**](https://zenodo.org/records/19133272) |
| **ELECTRAFI** | Global Plane Waves from Local Gaussians: Periodic Charge Densities in a Blink | ICML2026 | [**Paper**](https://openreview.net/forum?id=EPKdX56JSc) · [**Code**](https://github.com/Jotels/ELECTRAFI) |
| **CrysLDNet** | Latent Diffusion Pretraining for Crystal Property Prediction | ICML2026 | [**Paper**](https://openreview.net/forum?id=Q5uj05ynu5) · [**Code**](https://github.com/shrimonmuke0202/CrysLDNet) |
| **CEITNet** | Efficient Equivariant High-Order Crystal Tensor Prediction via Cartesian Local-Environment Many-Body Coupling | ICML2026 | [**Paper**](https://openreview.net/forum?id=4RCt2j8HpW) · [**Code**](https://github.com/CLaSLoVe/ceitnet) |
| **DeepSciReasoner** | Deep Scientific Reasoning under Physical Constraints: Structure-Aware Spectrum Prediction | ICML2026 | [**Paper**](https://openreview.net/forum?id=LTrBRkduRt) |
| **LE-ESO** | Equivariant Covariance Tensors: Guaranteed SPD Uncertainty for Tensor-Valued Geometric Learning | ICML2026 | [**Paper**](https://openreview.net/forum?id=klDHS09WNY) |
| - | Teaching Molecular Dynamics to a Non-Autoregressive Ionic Transport Predictor | ICML2026 | [**Paper**](https://openreview.net/forum?id=JJ3KlnhGJJ) · [**Code**](https://github.com/jykim-git/MD) |
| **RUGE-Net** | Robust crystal property prediction from unrelaxed structures via expert-guided coordinate refinement | npj Computational Materials, 2026 | [**Paper**](https://www.nature.com/articles/s41524-026-02269-6) · [**Code**](https://github.com/xucongs/RUGE-Net) |
| **PPhT** | Phonon density of states prediction from the phonon transformer | npj Computational Materials, 2026 | [**Paper**](https://www.nature.com/articles/s41524-026-02199-3) · [**Code**](https://github.com/RyoSXu/ARPAT) |
| **PCRL** | Learning Probabilistic Compositional Representation of Crystalline Materials | KDD2026 | [**Paper**](https://dl.acm.org/doi/10.1145/3770855.3818922) · [**Code**](https://github.com/Namkyeong/PCRL) |
| - | Thermal conductivity predictions with foundation atomistic models | Nature Communications, 2026 | [**Paper**](https://www.nature.com/articles/s41467-026-76391-w) · [**Code**](https://www.nature.com/articles/s41467-026-76391-w) |
| **CLaC** | Scaling multimodal materials representation learning with synthetic narratives | Nature Communications, 2026 | [**Paper**](https://www.nature.com/articles/s41467-026-76378-7) · [**Code**](https://github.com/parkyjmit/CLaC) |
| **MatText** | Less can be more for predicting properties with large language models | Nature Computational Science, 2026 | [**Paper**](https://www.nature.com/articles/s43588-026-01045-2) · [**Code**](https://github.com/lamalab-org/MatText) |
| **IonNet** | Decoding the chemical space of fast-ion conductors via a descriptor-guided transfer learning framework | Science Advances, 2026 | [**Paper**](https://www.science.org/doi/full/10.1126/sciadv.aee4959) · [**Code**](https://github.com/PEESEgroup/IonNet) |
| **EdenGNN** | Efficient equivariant framework for universal charge density prediction | Nature Machine Intelligence, 2026 | [**Paper**](https://www.nature.com/articles/s42256-026-01326-5) · [**Code**](https://github.com/rubenlee11/EdenGNN) |
| - | Data-driven discovery and rapid, direct synthesis of MXenes | Science, 2026 | [**Paper**](https://www.science.org/doi/10.1126/science.aeh5957) |
| - | Minimizing data requirements for chemical and material property prediction via cluster-based training set selection | Nature Computational Science, 2026 | [**Paper**](https://www.nature.com/articles/s43588-026-01076-9) · [**Code**](https://zenodo.org/records/22133401) |
| **MGT** | Improving crystal material property prediction with multi-view geometric graph transformer | Nature Communications, 2026 | [**Paper**](https://www.nature.com/articles/s41467-026-73627-7) |
| - | Predicting spin-crossover behavior in metal-organic frameworks from limited and noisy data using quantile active learning | npj Computational Materials, 2026 | [**Paper**](https://www.nature.com/articles/s41524-026-02365-7) |
| **MFAN** | Adaptive Multi-Frame Learning for Expressive and Stable Atomic Representations | NeurIPS2026 | [**Paper**](https://openreview.net/forum?id=U3iPm0WWuK#discussion) · [**Code**](https://github.com/IngramWang/mfan) |
| **IrredNet** | Symmetry-Guaranteed Prediction of High-Order Tensor Properties for Crystalline Materials via Irreducible Decomposition | NeurIPS2026 | [**Paper**](https://openreview.net/forum?id=6XMKkwiYyK#discussion) · [**Code**](https://github.com/QiaolinLu/IrredNet) |


### 2025

| Method | Paper | Venue | Links |
| :--- | :--- | :--- | :--- |
| **ECSG** | Predicting thermodynamic stability of inorganic compounds using ensemble machine learning based on electron configuration | Nature Communications, 2025 | [**Paper**](https://www.nature.com/articles/s41467-024-55525-y) · [**Code**](https://github.com/Haozou-csu/ECSG) |
| **CrystalFramer** | Rethinking the role of frames for SE(3)-invariant crystal structure modeling | ICLR2025 | [**Paper**](https://openreview.net/forum?id=gzxDjnvBDa) · [**Code**](https://github.com/omron-sinicx/crystalframer) |
| **ct-UAE** | Transformer-generated atomic embeddings to enhance prediction accuracy of crystal properties with machine learning | Nature Communications, 2025 | [**Paper**](https://www.nature.com/articles/s41467-025-56481-x) · [**Code**](https://github.com/fduabinitio/ct-UAE) |
| - | Cross-scale covariance for material property prediction | npj Computational Materials, 2025 | [**Paper**](https://www.nature.com/articles/s41524-024-01453-w) · [**Code**](https://github.com/bjasperson/strength_covariance) |
| **AdsMT** | A multi-modal transformer for predicting global minimum adsorption energy | Nature Communications, 2025 | [**Paper**](https://www.nature.com/articles/s41467-025-58499-7) · [**Code**](https://github.com/schwallergroup/AdsMT) |
| - | Connecting metal-organic framework synthesis to applications using multimodal machine learning | Nature Communications, 2025 | [**Paper**](https://www.nature.com/articles/s41467-025-60796-0?fromPaywallRec=false) · [**Code**](https://github.com/AI4ChemS/XRayPro) |
| **EATGNN** | Accurate piezoelectric tensor prediction with equivariant attention tensor graph neural network | npj Computational Materials, 2025 | [**Paper**](https://www.nature.com/articles/s41524-025-01546-0) · [**Code**](https://github.com/FFuxi-dlq/piezoelectric-tensor-machine-learning) |
| **DPF** | A Denoising Pre-training Framework for Accelerating Novel Material Discovery | AAAI2025 | [**Paper**](https://ojs.aaai.org/index.php/AAAI/article/view/35058) |
| **CrysCo** | Accelerating materials property prediction via a hybrid Transformer Graph framework that leverages four body interactions | npj Computational Materials, 2025 | [**Paper**](https://www.nature.com/articles/s41524-024-01472-7) · [**Code**](https://github.com/mahan-fcb/CrysCo) |
| **E2T** | Advancing extrapolative predictions of material properties through learning to learn using extrapolative episodic training | Communications Materials, 2025 | [**Paper**](https://www.nature.com/articles/s43246-025-00754-x) · [**Code**](https://github.com/JSR-ISM-Smart-Chemistry-Lab/E2T) |
| - | Probing out-of-distribution generalization in machine learning for materials | Communications Materials, 2025 | [**Paper**](https://www.nature.com/articles/s43246-024-00731-w) · [**Code**](https://github.com/mathsphy/probing-ood) |
| - | A machine learning model with minimize feature parameters for multi-type hydrogen evolution catalyst prediction | npj Computational Materials, 2025 | [**Paper**](https://www.nature.com/articles/s41524-025-01607-4) · [**Code**](https://github.com/wangchaobjut/Multi_Type_HERs) |
| - | Automatic identification of slip pathways in ductile inorganic materials by combining the active learning strategy and NEB method | npj Computational Materials, 2025 | [**Paper**](https://www.nature.com/articles/s41524-025-01531-7) |
| **BETE-NET** | Accelerating superconductor discovery through tempered deep learning of the electron-phonon spectral function | npj Computational Materials, 2025 | [**Paper**](https://www.nature.com/articles/s41524-024-01475-4) · [**Code**](https://github.com/henniggroup/BETE-NET) |
| **HiBoFL** | Hierarchy-boosted funnel learning for identifying semiconductors with ultralow lattice thermal conductivity | npj Computational Materials, 2025 | [**Paper**](https://www.nature.com/articles/s41524-025-01583-9) · [**Code**](https://github.com/mf-wu/HiBoFL) |
| **PDDFormer** | PDDFormer: Pairwise Distance Distribution Graph Transformer for Crystal Material Property Prediction | IJCAI2025 | [**Paper**](https://www.ijcai.org/proceedings/2025/0859.pdf) |
| **Rep-CodeGen** | Code-Generated Graph Representations Using Multiple LLM Agents for Material Properties Prediction | ICML2025 | [**Paper**](https://openreview.net/forum?id=lvvMwGUam6) |
| **CSLLM** | Accurate prediction of synthesizability and precursors of 3D crystal structures via large language models | Nature Communications, 2025 | [**Paper**](https://www.nature.com/articles/s41467-025-61778-y) · [**Code**](https://github.com/szl666/CSLLM) |
| **LLM-Prop** | LLM-Prop: predicting the properties of crystalline materials using large language models | npj Computational Materials, 2025 | [**Paper**](https://www.nature.com/articles/s41524-025-01536-2?fromPaywallRec=false) · [**Code**](https://github.com/vertaix/LLM-Prop) |
| - | Faithful novel machine learning for predicting quantum properties | npj Computational Materials, 2025 | [**Paper**](https://www.nature.com/articles/s41524-025-01655-w?fromPaywallRec=false) · [**Code**](https://github.com/gnnop/Faithful-novel-machine-learning-for-predicting-quantum-properties) |
| **SciToolAgent** | SciToolAgent: a knowledge-graph-driven scientific agent for multitool integration | Nature Computational Science, 2025 | [**Paper**](https://www.nature.com/articles/s43588-025-00849-y) · [**Code**](https://github.com/hicai-zju/scitoolagent) |
| **SPFrame** | Local-Global Associative Frames for Symmetry-Preserving Crystal Structure Modeling | NeurIPS2025 | [**Paper**](https://neurips.cc/virtual/2025/poster/118593) |
| **SA-GAT-SR** | SA-GAT-SR: self-adaptable graph attention networks with symbolic regression for high-fidelity material property prediction | npj Computational Materials, 2025 | [**Paper**](https://www.nature.com/articles/s41524-025-01854-5) |

### 2024

| Method | Paper | Venue | Links |
| :--- | :--- | :--- | :--- |
| **DTNet** | Dielectric tensor prediction for inorganic materials using latent information from preferred potential | npj Computational Materials, 2024 | [**Paper**](https://www.nature.com/articles/s41524-024-01450-z) · [**Code**](https://github.com/pfnet-research/dielectric-pred) |
| **GMTNet** | A Space Group Symmetry Informed Network for O(3) Equivariant Crystal Tensor Prediction | ICML2024 | [**Paper**](https://openreview.net/forum?id=BOFjRnJ9mX) · [**Code**](https://github.com/divelab/AIRS/tree/main/OpenMat/GMTNet) |
| **ComFormer** | Complete and Efficient Graph Transformers for Crystal Material Property Prediction | ICLR2024 | [**Paper**](https://openreview.net/forum?id=BnQY9XiRAS) · [**Code**](https://github.com/divelab/AIRS/tree/main/OpenMat/ComFormer) |
| **Crystalformer** | Crystalformer: infinitely connected attention for periodic structure encoding | ICLR2024 | [**Paper**](https://openreview.net/forum?id=fxQiecl9HB) · [**Code**](https://github.com/omron-sinicx/crystalformer) |
| **Crystalformer** | Conformal Crystal Graph Transformer with Robust Encoding of Periodic Invariance | AAAI2024 | [**Paper**](https://ojs.aaai.org/index.php/AAAI/article/view/27781) |
| **CrysDiff** | A Diffusion-Based Pre-training Framework for Crystal Property Prediction | AAAI2024 | [**Paper**](https://ojs.aaai.org/index.php/AAAI/article/view/28748) |
| - | Structure-aware graph neural network based deep transfer learning framework for enhanced predictive analytics on diverse materials datasets | npj Computational Materials, 2024 | [**Paper**](https://www.nature.com/articles/s41524-023-01185-3?fromPaywallRec=false) |
| **Uni-MOF** | A comprehensive transformer-based approach for high-accuracy gas adsorption predictions in metal-organic frameworks | Nature Communications, 2024 | [**Paper**](https://www.nature.com/articles/s41467-024-46276-x) · [**Code**](https://github.com/dptech-corp/Uni-MOF) |
| **SODNet** | Learning Superconductivity from Ordered and Disordered Material Structures | NeurIPS2024 | [**Paper**](https://openreview.net/forum?id=iNYrB3ip9F#discussion) · [**Code**](https://github.com/pincher-chen/SODNet) |
| **ChargE3Net** | Higher-order equivariant neural networks for charge density prediction in materials | npj Computational Materials, 2024 | [**Paper**](https://www.nature.com/articles/s41524-024-01343-1?fromPaywallRec=false) · [**Code**](https://github.com/AIforGreatGood/charge3net) |
| **MD-HIT** | MD-HIT: Machine learning for material property prediction with dataset redundancy control | npj Computational Materials, 2024 | [**Paper**](https://www.nature.com/articles/s41524-024-01426-z) · [**Code**](https://github.com/usccolumbia/MD-HIT) |
| **VGNN** | Virtual node graph neural network for full phonon prediction | Nature Computational Science, 2024 | [**Paper**](https://www.nature.com/articles/s43588-024-00661-0) · [**Code**](https://github.com/RyotaroOKabe/phonon_prediction) |

### 2023

| Method | Paper | Venue | Links |
| :--- | :--- | :--- | :--- |
| **PotNet** | Efficient Approximations of Complete Interatomic Potentials for Crystal Property Prediction | ICML2023 | [**Paper**](https://proceedings.mlr.press/v202/lin23m.html) · [**Code**](https://github.com/divelab/AIRS/tree/main/OpenMat/PotNet) |
| **CrysGNN** | Crysgnn: Distilling pre-trained knowledge to enhance property prediction for crystalline materials | AAAI2023 | [**Paper**](https://ojs.aaai.org/index.php/AAAI/article/view/25892) · [**Code**](https://github.com/kdmsit/crysgnn) |
| **ETGNN** | A general tensor prediction framework based on graph neural networks | The Journal of Physical Chemistry Letters, 2023 | [**Paper**](https://pubs.acs.org/doi/abs/10.1021/acs.jpclett.3c01200) |
| **DOSTransformer** | Density of States Prediction of Crystalline Materials via Prompt-guided Multi-Modal Transformer | NeurIPS2023 | [**Paper**](https://proceedings.neurips.cc/paper_files/paper/2023/hash/c23fdcb9f8e28af705a87de1375a705c-Abstract-Conference.html) · [**Code**](https://github.com/HeewoongNoh/DOSTransformer) |
| **MOFTransformer** | A multi-modal pre-training transformer for universal transfer learning in metal-organic frameworks | Nature Machine Intelligence, 2023 | [**Paper**](https://www.nature.com/articles/s42256-023-00628-2) · [**Code**](https://github.com/hspark1212/MOFTransformer) |
| - | Examining graph neural networks for crystal structures: Limitations and opportunities for capturing periodicity | Science  Advances, 2023 | [**Paper**](https://www.science.org/doi/full/10.1126/sciadv.adi3245) · [**Code**](https://github.com/shenggong1996/examining-GNN-for-crystal-periodicity/tree/master) |
| **SCANN** | Towards understanding structure–property relations in materials with interpretable deep learning | npj Computational Materials, 2023 | [**Paper**](https://www.nature.com/articles/s41524-023-01163-9?fromPaywallRec=false) · [**Code**](https://github.com/sinhvt3421/scann--material) |
| **CEGANN** | CEGANN: Crystal Edge Graph Attention Neural Network for multiscale classification of materials environment | npj Computational Materials, 2023 | [**Paper**](https://www.nature.com/articles/s41524-023-00975-z) · [**Code**](https://github.com/sbanik2/CEGANN) |

### 2022

| Method | Paper | Venue | Links |
| :--- | :--- | :--- | :--- |
| **ECN** | Equivariant networks for crystal structures | NeurIPS2022 | [**Paper**](https://proceedings.neurips.cc/paper_files/paper/2022/hash/1abed6ee581b9ceb4e2ddf37822c7fcb-Abstract-Conference.html) · [**Code**](https://github.com/oumarkaba/equivariant_crystal_networks) |
| **Matformer** | Periodic Graph Transformers for Crystal Material Property Prediction | NeurIPS2022 | [**Paper**](https://proceedings.neurips.cc/paper_files/paper/2022/hash/6145c70a4a4bf353a31ac5496a72a72d-Abstract-Conference.html) · [**Code**](https://github.com/YKQ98/Matformer) |
| **Crystal Twins** | Crystal twins: self-supervised learning for crystalline material property prediction | npj Computational Materials, 2022 | [**Paper**](https://www.nature.com/articles/s41524-022-00921-5) · [**Code**](https://github.com/RishikeshMagar/Crystal-Twins) |
| **CrysXPP** | CrysXPP: An explainable property predictor for crystalline materials | npj Computational Materials, 2022 | [**Paper**](https://www.nature.com/articles/s41524-022-00716-8) · [**Code**](https://github.com/kdmsit/crysxpp) |
| **Finder** | Formula Graph Self-Attention Network for Representation-Domain Independent Materials Discovery | Advanced Science, 2022 | [**Paper**](https://doi.org/10.1002/advs.202200164) · [**Code**](https://github.com/ihalage/Finder) |
| **Wren** | Rapid discovery of stable materials by coordinate-free coarse graining | Science Advances, 2022 | [**Paper**](https://doi.org/10.1126/sciadv.abn4117) · [**Code**](https://github.com/CompRhys/aviary) |

### 2021

| Method | Paper | Venue | Links |
| :--- | :--- | :--- | :--- |
| **ALIGNN** | Atomistic line graph neural network for improved materials property predictions | npj Computational Materials, 2021 | [**Paper**](https://www.nature.com/articles/s41524-021-00650-1) · [**Code**](https://github.com/usnistgov/alignn) |
| **E(3)NN** | Direct prediction of phonon density of states with Euclidean neural networks | Advanced Science, 2021 | [**Paper**](https://onlinelibrary.wiley.com/doi/full/10.1002/advs.202004214) · [**Code**](https://github.com/zhantaochen/phonondos_e3nn) |
| **CrabNet** | Compositionally restricted attention-based network for materials property predictions | npj Computational Materials, 2021 | [**Paper**](https://www.nature.com/articles/s41524-021-00545-1) · [**Code**](https://github.com/anthony-wang/CrabNet) |

### 2020

| Method | Paper | Venue | Links |
| :--- | :--- | :--- | :--- |
| **GATGNN** | Graph convolutional neural networks with global attention for improved materials property prediction | Physical Chemistry Chemical Physics, 2020 | [**Paper**](https://pubs.rsc.org/en/content/articlelanding/2020/cp/d0cp01474e/unauth) · [**Code**](https://github.com/superlouis/GATGNN) |
| **Roost** | Predicting materials properties without crystal structure: deep representation learning from stoichiometry | Nature Communications, 2020 | [**Paper**](https://www.nature.com/articles/s41467-020-19964-7) · [**Code**](https://doi.org/10.5281/zenodo.4133793) |

### 2019

| Method | Paper | Venue | Links |
| :--- | :--- | :--- | :--- |
| **MEGNET** | Graph networks as a universal machine learning framework for molecules and crystals | Chemistry of Materials, 2019 | [**Paper**](https://pubs.acs.org/doi/10.1021/acs.chemmater.9b01294) · [**Code**](https://github.com/materialsvirtuallab/megnet) |

### 2018

| Method | Paper | Venue | Links |
| :--- | :--- | :--- | :--- |
| **CGCNN** | Crystal graph convolutional neural networks for an accurate and interpretable prediction of material properties | Physical Review Letters, 2018 | [**Paper**](https://journals.aps.org/prl/abstract/10.1103/PhysRevLett.120.145301) · [**Code**](https://github.com/txie-93/cgcnn) |
| **ElemNet** | ElemNet: Deep Learning the Chemistry of Materials From Only Elemental Composition | Scientific Reports, 2018 | [**Paper**](https://www.nature.com/articles/s41598-018-35934-y) |

### 2017

| Method | Paper | Venue | Links |
| :--- | :--- | :--- | :--- |
| **SchNet** | Schnet: A continuous-filter convolutional neural network for modeling quantum interactions | NeurIPS2017 | [**Paper**](https://proceedings.neurips.cc/paper/2017/hash/303ed4c69846ab36c2904d3ba8573050-Abstract.html) · [**Code**](https://github.com/atomistic-machine-learning/schnetpack) |

[Back to contents](#contents)

---

## Crystalline Material Generative Design

**141 paper entries** · 2018–2026

### 2026

| Method | Paper | Venue | Links |
| :--- | :--- | :--- | :--- |
| **OXtal** | An All-Atom Diffusion Model for Organic Crystal Structure Prediction | ICLR2026 | [**Paper**](https://openreview.net/forum?id=6Jd5aBml0y) · [**Code**](https://github.com/OXtal/OXtal) |
| **LLEMA** | Accelerating Materials Design via LLM-Guided Evolutionary Search | ICLR2026 | [**Paper**](https://openreview.net/forum?id=TIqzhBvCNB) · [**Code**](https://github.com/scientific-discovery/LLEMA) |
| **RG-VFM** | Riemannian Variational Flow Matching for Material and Protein Design | ICLR2026 | [**Paper**](https://openreview.net/forum?id=NlnDselrtl) |
| **PRO-MOF** | PRO-MOF: Policy Optimization with Universal Atomistic Models for Controllable MOF Generation | ICLR2026 | [**Paper**](https://openreview.net/forum?id=BIzrFlp0hv) |
| **DiffSyn** | DiffSyn: a generative diffusion approach to materials synthesis planning | Nature Computational Science, 2026 | [**Paper**](https://www.nature.com/articles/s43588-025-00949-9) · [**Code**](https://github.com/eltonpan/zeosyn_gen) |
| **Matra-Genoa** | A generative material transformer using Wyckoff representation | npj Computational Materials, 2026 | [**Paper**](https://www.nature.com/articles/s41524-025-01940-8) · [**Code**](https://github.com/ppdebreuck/matra-genoa) |
| **LEGO-xtal** | AI-assisted rapid crystal structure generation towards a target local environment | npj Computational Materials, 2026 | [**Paper**](https://www.nature.com/articles/s41524-025-01931-9) · [**Code**](https://github.com/MaterSim/LEGO-xtal) |
| **LLaMat** | A family of large language models for materials research with insights into model adaptability in continued pretraining | Nature Machine Intelligence, 2026 | [**Paper**](https://www.nature.com/articles/s42256-026-01199-8) · [**Code**](https://github.com/M3RG-IITD/llamat) |
| **E^3Relax** | Equivariant Atomic and Lattice Modeling Using Geometric Deep Learning for Crystal Structure Optimization | AAAI2026 | [**Paper**](https://ojs.aaai.org/index.php/AAAI/article/view/39996) · [**Code**](https://github.com/Shen-Group/E3Relax) |
| **CrystalDiT** | CrystalDiT: Simple Diffusion Transformers for Crystal Generation | AAAI2026 | [**Paper**](https://ojs.aaai.org/index.php/AAAI/article/view/37121) · [**Code**](https://github.com/hanyi2021/CrystalDiT) |
| - | Closed-loop workflow of high-entropy materials discovery: efficient and accurate synthesizability prediction via domain-specific local LLMs | npj Computational Materials, 2026 | [**Paper**](https://www.nature.com/articles/s41524-026-02092-z) · [**Code**](https://github.com/evenfarther/Sythesizability_prediction_local_llms) |
| **DAO** | Siamese foundation models for crystal structure prediction | Nature Communications, 2026 | [**Paper**](https://www.nature.com/articles/s41467-026-72362-3) · [**Code**](https://github.com/ManlioWu/DAO) |
| **SymmBFN** | Symmetry-aware Bayesian flow networks for crystal generation | npj Computational Materials, 2026 | [**Paper**](https://www.nature.com/articles/s41524-026-02140-8) · [**Code**](https://github.com/aimat-lab/symmbfn) |
| **MCFlow** | Multimodal Crystal Flow: Any-to-Any Modality Generation for Unified Crystal Modeling | ICML2026 | [**Paper**](https://openreview.net/forum?id=lKyD1ulXpY) · [**Code**](https://openreview.net/forum?id=lKyD1ulXpY) |
| **PeriodicBFN** | Periodic Bayesian Flow Networks with Additive Accuracy | ICML2026 | [**Paper**](https://openreview.net/forum?id=N7hieduZYV) · [**Code**](https://github.com/EmperorJia/PeriodicBFN) |
| **OMatG-IRL** | Open Materials Generation with Inference-Time Reinforcement Learning | ICML2026 | [**Paper**](https://openreview.net/forum?id=xfHppnGXaH) · [**Code**](https://github.com/FERMat-ML/OMatG) |
| **AutoMat** | AutoMat: Physics-Guided Agentic Reasoning for Solving Ill-Posed Inverse Microscopy Problems | ICML2026 | [**Paper**](https://openreview.net/forum?id=TLroFiKilA) · [**Code**](https://github.com/yyt-2378/AutoMat) |
| **PLaID++** | PLaID++: A Preference Aligned Language Model for Targeted Inorganic Materials Design | ICML2026 | [**Paper**](https://openreview.net/forum?id=wFThVGzmvq) · [**Code**](https://github.com/andaero/PLaID) |
| **CatFlow** | CatFlow: Co-generation of Slab-Adsorbate Systems via Flow Matching | ICML2026 | [**Paper**](https://openreview.net/forum?id=WikLu7PkNK) · [**Code**](https://github.com/minkyu1022/CatFlow) |
| **Chemeleon2** | Guiding generative models to uncover diverse and novel crystals via reinforcement learning | Nature Machine Intelligence, 2026 | [**Paper**](https://www.nature.com/articles/s42256-026-01262-4) · [**Code**](https://github.com/hspark1212/chemeleon2) |
| - | Design topological materials by reinforcement fine-tuned generative model | Nature Communications, 2026 | [**Paper**](https://www.nature.com/articles/s41467-026-73321-8) · [**Code**](https://github.com/haosheng-21/DC-XB-model) |
| - | Inverse Design of Novel Antiferromagnets Through Symmetry-aware Generation | npj Computational Materials, 2026 | [**Paper**](https://www.nature.com/articles/s41524-026-02169-9) |
| **OpenCSP** | OpenCSP: a deep learning framework for crystal structure prediction from ambient to high pressure | npj Computational Materials, 2026 | [**Paper**](https://www.nature.com/articles/s41524-026-02180-0) |
| **Bgolearn** | Bgolearn: a unified Bayesian optimization framework for accelerating materials discovery | npj Computational Materials, 2026 | [**Paper**](https://www.nature.com/articles/s41524-026-02226-3) · [**Code**](https://github.com/Bin-Cao/Bgolearn) |
| **SparksMatter** | Autonomous in-silico inorganic materials discovery via multi-agent physics-aware scientific reasoning | npj Computational Materials, 2026 | [**Paper**](https://www.nature.com/articles/s41524-026-02205-8) · [**Code**](https://github.com/lamm-mit/SparksMatter) |
| **SCCD** | From Noisy STEM to Crystal Structure: Evidence-Structure CoDiffusion under Composition Constraints | KDD2026 | [**Paper**](https://dl.acm.org/doi/10.1145/3770855.3818950) · [**Code**](https://peesegroup.github.io/STEM2Crystal-Bench/) |
| **UniPath** | One Path to Model Them All: Learnable-Time Flow Matching for Crystal Structure and Energy Prediction | KDD2026 | [**Paper**](https://dl.acm.org/doi/10.1145/3770855.3818902) · [**Code**](https://github.com/GLAD-RUC/UniPath) |
| **EH-Diff** | Beyond Pairwise Interactions: Equivariant Hypergraph Diffusion for Crystal Structure Prediction | KDD2026 | [**Paper**](https://dl.acm.org/doi/10.1145/3770855.3818832) |
| **MOF-LLM** | Enhancing Spatial Reasoning in Large Language Models for Metal-Organic Frameworks Structure Prediction | KDD2026 | [**Paper**](https://dl.acm.org/doi/10.1145/3770855.3818846) · [**Code**](https://github.com/panmianzhi/MOF-LLM) |
| **RADII** | How Far Can You Grow? Characterizing the Extrapolation Frontier of Graph Generative Models for Materials Science | KDD2026 | [**Paper**](https://dl.acm.org/doi/10.1145/3770855.3818872) · [**Code**](https://github.com/KurbanIntelligenceLab/RADII) |
| **DMFlow** | DMFlow: Disordered Materials Generation by Flow Matching | KDD2026 | [**Paper**](https://dl.acm.org/doi/10.1145/3770855.3818866) · [**Code**](https://github.com/GLAD-RUC/DMFlow) |
| **TGD-CSP** | TGD-CSP: Reliable Crystal Structure Prediction with Template-Guided Diffusion and Energy-Based Optimization | KDD2026 | [**Paper**](https://dl.acm.org/doi/10.1145/3770855.3818992) |
| **PeroMAS** | PeroMAS: A Multi-agent System of Perovskite Material Discovery | KDD2026 | [**Paper**](https://dl.acm.org/doi/10.1145/3770855.3818858) · [**Code**](https://github.com/DEFENSE-SEU/PeroMAS) |
| - | Designing materials that feel and redress error | KDD2026 | [**Paper**](https://dl.acm.org/doi/10.1145/3770855.3818929) · [**Code**](https://github.com/shawnbeaulieu/back-and-forth-polycomputation) |
| **ARIA** | ARIA: A Causal-Aware Framework for Rescuing LLM Reasoning in Trustworthy Materials Discovery | KDD2026 | [**Paper**](https://dl.acm.org/doi/10.1145/3770855.3818954) · [**Code**](https://github.com/yicao-elina/ARIA) |
| **MatterGen-e⁻** | Inverse materials design via joint generation of crystal structures and local electronic descriptors | npj Computational Materials, 2026 | [**Paper**](https://www.nature.com/articles/s41524-026-02322-4) |
| - | General-purpose LLMs as constrained crystal composition generators | npj Computational Materials, 2026 | [**Paper**](https://www.nature.com/articles/s41524-026-02339-9) · [**Code**](https://gitlab.mpcdf.mpg.de/achmaxim/llm-cccg) |
| **CrystalCGAIN** | CrystalCGAIN: efficient generation and inverse design of porous crystal structures with target properties | npj Computational Materials, 2026 | [**Paper**](https://www.nature.com/articles/s41524-026-02138-2) · [**Code**](https://github.com/caize0401/CrystalCGAIN) |
| - | Deep learning generative model for conditional crystal structure prediction of sodium amide | npj Computational Materials, 2026 | [**Paper**](https://www.nature.com/articles/s41524-026-01994-2) |
| **OptiMat Alloys** | OptiMat Alloys: a FAIR-aligned living database of multi-principal element alloys enabled by a conversational agent | npj Computational Materials, 2026 | [**Paper**](https://www.nature.com/articles/s41524-026-02377-3) |
| **CrysVCD** | Enhancing materials discovery with valence-constrained design in generative modeling | Nature Computational Science, 2026 | [**Paper**](https://www.nature.com/articles/s43588-026-01037-2) · [**Code**](https://github.com/vipandyc/CrysVCD) |
| **GOLLuM** | Large language models as uncertainty-calibrated optimizers for experimental discovery | Nature Machine Intelligence, 2026 | [**Paper**](https://www.nature.com/articles/s42256-026-01283-z) · [**Code**](https://github.com/schwallergroup/gollum) |
| **MatBrain** | A collaborative agent with two lightweight synergistic models for autonomous crystal materials research | Nature Machine Intelligence, 2026 | [**Paper**](https://www.nature.com/articles/s42256-026-01298-6) · [**Code**](https://github.com/MAIC-SIAT/matbrain/tree/zenodo-v0.1) |
| **MOFGen** | System of agentic AI for the discovery of metal–organic frameworks | Nature Computational Science, 2026 | [**Paper**](https://www.nature.com/articles/s43588-026-01058-x) · [**Code**](https://github.com/tjaffrel/mofgen) |
| **SymADiT** | SymADiT: Symmetry-Aware Crystal Generation with Latent Flow Matching | NeurIPS2026 | [**Paper**](https://openreview.net/forum?id=Wq7CPxqQ2B#discussion) · [**Code**](https://github.com/Karmush21/SymADiT) |
| **CrystalREPA** | CrystalREPA: Transferring Physical Priors from Universal MLIPs to Crystal Generative Models | NeurIPS2026 | [**Paper**](https://openreview.net/forum?id=CNnIIFw6WS#discussion) · [**Code**](https://github.com/Chengqian-Zhang/CrystalREPA) |
| **DTS** | Diffusion Tree Sampling for Inference Time Adaptation of Crystal Generative Models | NeurIPS2026 | [**Paper**](https://openreview.net/forum?id=WlhX6hq6Jo#discussion) · [**Code**](https://github.com/danielTLevy/MaterialDTS) |
| **EP-Flow** | EP-Flow: Disordered Crystal Structure Prediction without Site-Level Annotations | NeurIPS2026 | [**Paper**](https://openreview.net/forum?id=zc9Yuz8txr#discussion) · [**Code**](https://github.com/LongK-LQL/EP-Flow) |
| **Clari** | Fast Organic Crystal Structure Prediction with Unit Cell Flow Matching | NeurIPS2026 | [**Paper**](https://openreview.net/forum?id=KD4i8hE0Rc#discussion) · [**Code**](https://github.com/the-matter-lab/clari) |
| **AtomMOF** | AtomMOF: All-Atom Flow Matching for MOF-Adsorbate Structure Prediction | NeurIPS2026 | [**Paper**](https://openreview.net/forum?id=mJ3KktOdtZ#discussion) · [**Code**](https://github.com/nayoung10/AtomMOF) |
| **CliqueFlowmer** | Offline Materials Optimization with CliqueFlowmer | NeurIPS2026 | [**Paper**](https://openreview.net/forum?id=FxdSdeIj0j#discussion) · [**Code**](https://github.com/znowu/CliqueFlowmer) |
| **ManifoldCache** | ManifoldCache: Training-Free Diffusion Acceleration via Constraint Manifold Caching | NeurIPS2026 | [**Paper**](https://openreview.net/forum?id=IfSl3ULbla#discussion) · [**Code**](https://github.com/prinshul/Manifoldcache) |
| **SGFM** | Space Group Conditional Flow Matching | NeurIPS2026 | [**Paper**](https://openreview.net/forum?id=RKIPnVN3E0#discussion) · [**Code**](https://github.com/omri1348/SGFM) |
| **NAHUAL** | NAHUAL: A Sequence Model for Language and Atoms | NeurIPS2026 | [**Paper**](https://openreview.net/forum?id=H8Gx6rCmHV#discussion) · [**Code**](https://github.com/the-matter-lab/nahual) |
| **MaterialsPilot** |MaterialsPilot: An Execution-Feedback Framework for Generative Design of Complex Atomistic Architectures | NeurIPS2026 | [**Paper**](https://openreview.net/forum?id=6I2wy66kZ8#discussion) · [**Code**](https://github.com/QiaolinLu/MaterialsPilot) |
| **Ferrogen** | Ferrogen: Generative Pipeline for Guided Search of Novel Ferroelectric Material for Logic and Memory | NeurIPS2026 | [**Paper**](https://openreview.net/forum?id=CnO0wbQ24u#discussion) · [**Code**](https://github.com/keplercompute/kepler-ferrogen) |
| **DBCata** | Accelerating high-throughput catalyst screening by direct generation of equilibrium adsorption structures | Nature Communications, 2026 | [**Paper**](https://www.nature.com/articles/s41467-026-79243-9) · [**Code**](https://github.com/Songze1019/DBCata) |
| **EGMOF** |EGMOF: efficient generation of metal-organic frameworks using a hybrid diffusion-transformer architecture| Nature Communications, 2026 | [**Paper**](https://www.nature.com/articles/s41467-026-79640-0) · [**Code**](https://github.com/Yeonghun1675/EGMOF) |
| **MatInvent** |Accelerating inverse materials design using generative diffusion models with reinforcement learning | Nature Machine Intelligence, 2026 | [**Paper**](https://www.nature.com/articles/s42256-026-01334-5) · [**Code**](https://github.com/schwallergroup/matinvent) |





### 2025

| Method | Paper | Venue | Links |
| :--- | :--- | :--- | :--- |
| **CrystalFormer** | Space Group Informed Transformer for Crystalline Materials Generation | Science Bulletin, 2025 | [**Paper**](https://www.sciencedirect.com/science/article/pii/S2095927325009752) · [**Code**](https://github.com/deepmodeling/CrystalFormer) |
| **MatterGen** | A generative model for inorganic materials design | Nature, 2025 | [**Paper**](https://www.nature.com/articles/s41586-025-08628-5) · [**Code**](https://github.com/microsoft/mattergen) |
| **SymmCD** | SymmCD: Symmetry-Preserving Crystal Generation with Diffusion Models | ICLR2025 | [**Paper**](https://openreview.net/forum?id=xnssGv9rpW) · [**Code**](https://github.com/sibasmarak/SymmCD) |
| **MatExpert** | MatExpert: Decomposing Materials Discovery By Mimicking Human Experts | ICLR2025 | [**Paper**](https://openreview.net/forum?id=AUBvo4sxVL) · [**Code**](https://github.com/BangLab-UdeM-Mila/MatExpert) |
| - | Designing Mechanical Meta-Materials by Learning Equivariant Flows | ICLR2025 | [**Paper**](https://openreview.net/forum?id=VMurwgAFWP) |
| **MOFFlow** | MOFFlow: Flow Matching for Structure Prediction of Metal-Organic Frameworks | ICLR2025 | [**Paper**](https://openreview.net/forum?id=dNT3abOsLo) · [**Code**](https://github.com/nayoung10/MOFFlow) |
| **TGDMat** | Periodic Materials Generation using Text-Guided Joint Diffusion Model | ICLR2025 | [**Paper**](https://openreview.net/forum?id=AkBrb7yQ0G) · [**Code**](https://github.com/kdmsit/TGDMat) |
| **CrysBFN** | A Periodic Bayesian Flow for Material Generation | ICLR2025 | [**Paper**](https://openreview.net/forum?id=Lz0XW99tE0) · [**Code**](https://github.com/wu-han-lin/CrysBFN) |
| **OSDAs** | OSDA Agent: Leveraging Large Language Models for De Novo Design of Organic Structure Directing Agents | ICLR2025 | [**Paper**](https://openreview.net/forum?id=9YNyiCJE3k) |
| - | Flow Matching with General Discrete Paths: A Kinetic-Optimal Perspective | ICLR2025 | [**Paper**](https://openreview.net/forum?id=tcvMzR2NrP) |
| **MAGUS** | Efficient crystal structure prediction based on the symmetry principle | Nature Computational Science, 2025 | [**Paper**](https://www.nature.com/articles/s43588-025-00775-z) · [**Code**](https://gitlab.com/bigd4/magus) |
| **Target XXXI** | A robust crystal structure prediction method to support small molecule drug development with large scale validation and blind study | Nature Communications, 2025 | [**Paper**](https://www.nature.com/articles/s41467-025-57479-1) |
| **active-csp** | Accelerating crystal structure search through active learning with neural networks for rapid relaxations | npj Computational Materials, 2025 | [**Paper**](https://www.nature.com/articles/s41524-025-01523-7) · [**Code**](https://github.com/stefaanhessmann/active-csp) |
| **Chemeleon** | Exploration of crystal chemical space using text-guided generative artificial intelligence | Nature Communications, 2025 | [**Paper**](https://www.nature.com/articles/s41467-025-59636-y) · [**Code**](https://github.com/hspark1212/chemeleon/) |
| **MAGECS** | Inverse design of promising electrocatalysts for CO2 reduction via generative models and bird swarm algorithm | Nature Communications, 2025 | [**Paper**](https://www.nature.com/articles/s41467-024-55613-z) · [**Code**](https://github.com/szl666/CO2RR-inverse-design) |
| **PGH-VAEs** | Inverse design of catalytic active sites via interpretable topology-based deep generative models | npj Computational Materials, 2025 | [**Paper**](https://www.nature.com/articles/s41524-025-01649-8) · [**Code**](https://github.com/PKUsam2023/PGH-VAEs) |
| **AtomAgents** | Automating alloy design and discovery with physics-aware multimodal multiagent AI | Proceedings of the National Academy of Sciences, 2025 | [**Paper**](https://www.pnas.org/doi/abs/10.1073/pnas.2414074122) · [**Code**](https://github.com/lamm-mit/AtomAgents) |
| - | Wide-ranging predictions of new stable compounds powered by recommendation engines | Science Advances, 2025 | [**Paper**](https://www.science.org/doi/full/10.1126/sciadv.adq1431) |
| **SynCry-GPT** | Synthesis-Aware Materials Redesign via Large Language Models | Journal of the American Chemical Society, 2025 | [**Paper**](https://pubs.acs.org/doi/full/10.1021/jacs.5c07743) · [**Code**](https://github.com/snu-micc/SynCry) |
| **WyFormer** | Wyckoff Transformer: Generation of Symmetric Crystals | ICML2025 | [**Paper**](https://openreview.net/forum?id=eFHfRQRjJo) · [**Code**](https://github.com/SymmetryAdvantage/WyckoffTransformer) |
| **KLDM** | Kinetic Langevin Diffusion for Crystalline Materials Generation | ICML2025 | [**Paper**](https://openreview.net/forum?id=7J1kwZY72h) · [**Code**](https://github.com/frcnt/kldm) |
| **WyckoffDiff** | WyckoffDiff -- A Generative Diffusion Model for Crystal Symmetry | ICML2025 | [**Paper**](https://openreview.net/forum?id=OHPBPveXdg) · [**Code**](https://github.com/httk/wyckoffdiff) |
| **OMatG** | Open Materials Generation with Stochastic Interpolants | ICML2025 | [**Paper**](https://openreview.net/forum?id=gHGrzxFujU) · [**Code**](https://github.com/FERMat-ML/OMatG) |
| **ADiT** | All-atom Diffusion Transformers: Unified generative modelling of molecules and materials | ICML2025 | [**Paper**](https://openreview.net/forum?id=89QPmZjIhv) · [**Code**](https://github.com/facebookresearch/all-atom-diffusion-transformer) |
| **UniMate** | UniMate: A Unified Model for Mechanical Metamaterial Generation, Property Prediction, and Condition Confirmation | ICML2025 | [**Paper**](https://openreview.net/forum?id=X7uVxeFS9A) · [**Code**](https://github.com/wzhan24/UniMate) |
| - | Inverse design of metal-organic frameworks using deep dreaming approaches | Nature Communications, 2025 | [**Paper**](https://www.nature.com/articles/s41467-025-59952-3) · [**Code**](https://github.com/SarkisovTeam/dreaming4MOFs) |
| **MOFFUSION** | Multi-modal conditional diffusion model using signed distance functions for metal-organic frameworks generation | Nature Communications, 2025 | [**Paper**](https://www.nature.com/articles/s41467-024-55390-9) · [**Code**](https://github.com/parkjunkil/MOFFUSION) |
| **VQCrystal** | Massive discovery of crystal structures across dimensionalities by leveraging vector quantization | npj Computational Materials, 2025 | [**Paper**](https://www.nature.com/articles/s41524-025-01613-6) · [**Code**](https://github.com/Fatemoisted/VQCrystal) |
| - | Generative deep learning for predicting ultrahigh lattice thermal conductivity materials | npj Computational Materials, 2025 | [**Paper**](https://www.nature.com/articles/s41524-025-01592-8?fromPaywallRec=false) |
| - | Machine learning-assisted Ru-N bond regulation for ammonia synthesis | Nature Communications, 2025 | [**Paper**](https://www.nature.com/articles/s41467-025-63064-3) |
| **MACS** | MACS: Multi-Agent Reinforcement Learning for Optimization of Crystal Structures | NeurIPS2025 | [**Paper**](https://neurips.cc/virtual/2025/poster/117463) · [**Code**](https://github.com/lrcfmd/macs) |
| **SGEquiDiff** | Space Group Equivariant Crystal Diffusion | NeurIPS2025 | [**Paper**](https://neurips.cc/virtual/2025/poster/118355) · [**Code**](https://github.com/rees-c/sgequidiff) |
| **CrysLLMGen** | LLM Meets Diffusion: A Hybrid Framework for Crystal Material Generation | NeurIPS2025 | [**Paper**](https://neurips.cc/virtual/2025/poster/119163) · [**Code**](https://github.com/kdmsit/crysllmgen) |
| **MOF-BFN** | MOF-BFN: Metal-Organic Frameworks Structure Prediction via Bayesian Flow Networks | NeurIPS2025 | [**Paper**](https://neurips.cc/virtual/2025/poster/115964) · [**Code**](https://github.com/jiaor17/MOF-BFN) |
| **MOFFlow-2** | Flexible MOF Generation with Torsion-Aware Flow Matching | NeurIPS2025 | [**Paper**](https://neurips.cc/virtual/2025/poster/117103) · [**Code**](https://github.com/nayoung10/MOFFlow-2) |
| **CrystalFlow** | CrystalFlow: a flow-based generative model for crystalline materials | Nature Communications, 2025 | [**Paper**](https://www.nature.com/articles/s41467-025-64364-4) · [**Code**](https://github.com/ixsluo/CrystalFlow) |
| **SCIGEN** | Structural constraint integration in a generative model for the discovery of quantum materials | Nature Materials, 2025 | [**Paper**](https://www.nature.com/articles/s41563-025-02355-y) · [**Code**](https://github.com/RyotaroOKabe/SCIGEN) |
| **InvDesFlow-AL** | InvDesFlow-AL: active learning-based workflow for inverse design of functional materials | npj Computational Materials, 2025 | [**Paper**](https://www.nature.com/articles/s41524-025-01830-z) · [**Code**](https://github.com/xqh19970407/InvDesFlow-AL) |
| **CRYSIM** | Predicting symmetric structures of large crystals with GPU-based Ising machines | Communications Physics, 2025 | [**Paper**](https://www.nature.com/articles/s42005-025-02380-y) · [**Code**](https://github.com/tsudalab/CRYSIM) |
| **CrystalICL** | CrystalICL: Enabling In-Context Learning for Crystal Generation | EMNLP2025 | [**Paper**](https://aclanthology.org/2025.emnlp-main.929/) |
| - | Networking autonomous material exploration systems through transfer learning | npj Computational Materials, 2025 | [**Paper**](https://www.nature.com/articles/s41524-025-01851-8) · [**Code**](https://github.com/IgarashiLab/autonomous-material-network) |
| **PODGen** | Materials discovery acceleration by using conditional generative methodology | npj Computational Materials, 2025 | [**Paper**](https://www.nature.com/articles/s41524-025-01930-w) · [**Code**](https://github.com/cyye001/PODGen) |

### 2024

| Method | Paper | Venue | Links |
| :--- | :--- | :--- | :--- |
| **DiffCSP-SC** | Learning Superconductivity from Ordered and Disordered Material Structures | NeurIPS2024 | [**Paper**](https://openreview.net/forum?id=iNYrB3ip9F#discussion) · [**Code**](https://github.com/pincher-chen/DiffCSP-SC) |
| **EquiCSP** | Equivariant Diffusion for Crystal Structure Prediction | ICML2024 | [**Paper**](https://openreview.net/forum?id=VRv8KjJNuj) · [**Code**](https://github.com/EmperorJia/EquiCSP) |
| **GemsDiff** | Vector Field Oriented Diffusion Model for Crystal Material Generation | AAAI2024 | [**Paper**](https://ojs.aaai.org/index.php/AAAI/article/view/30224) · [**Code**](https://github.com/aklipf/gemsdiff) |
| **UniMat** | Scalable Diffusion for Materials Generation | ICLR2024 | [**Paper**](https://openreview.net/forum?id=wm4WlHoXpC) · [**Code**](https://unified-materials.github.io/unimat/) |
| **DiffCSP++** | Space Group Constrained Crystal Generation | ICLR2024 | [**Paper**](https://openreview.net/forum?id=jkvZ7v4OmP) · [**Code**](https://github.com/jiaor17/DiffCSP-PP) |
| **FlowMM** | FlowMM: Generating Materials with Riemannian Flow Matching | ICML2024 | [**Paper**](https://openreview.net/forum?id=W4pB7VbzZI) · [**Code**](https://github.com/facebookresearch/flowmm) |
| **CrystaLLM** | Crystal structure generation with autoregressive large language modeling | Nature Communications, 2024 | [**Paper**](https://www.nature.com/articles/s41467-024-54639-7) · [**Code**](https://github.com/lantunes/CrystaLLM) |
| **Con-CDVAE** | Con-CDVAE: A method for the conditional generation of crystal structures | Computational Materials Today, 2024 | [**Paper**](https://www.sciencedirect.com/science/article/pii/S2950463524000036) · [**Code**](https://github.com/cyye001/Con-CDVAE) |
| **Cond-CDVAE** | Deep learning generative model for crystal structure prediction | npj Computational Materials, 2024 | [**Paper**](https://www.nature.com/articles/s41524-024-01443-y?fromPaywallRec=false) · [**Code**](https://github.com/ixsluo/cond-cdvae) |
| **LCMGM** | A deep generative modeling architecture for designing lattice-constrained perovskite materials | npj Computational Materials, 2024 | [**Paper**](https://www.nature.com/articles/s41524-024-01381-9?fromPaywallRec=false) · [**Code**](https://github.com/chenebuah/LCMGM) |
| **Gruver** | Fine-Tuned Language Models Generate Stable Inorganic Materials as Text | ICLR2024 | [**Paper**](https://openreview.net/forum?id=vN9fpfqoP1) · [**Code**](https://github.com/facebookresearch/crystal-text-llm) |
| **MOFDiff** | MOFDiff: Coarse-grained Diffusion for Metal-Organic Framework Design | ICLR2024 | [**Paper**](https://openreview.net/forum?id=0VBsoluxR2) · [**Code**](https://github.com/microsoft/MOFDiff) |
| **FlowLLM** | FlowLLM: Flow Matching for Material Generation with Large Language Models as Base Distributions | NeurIPS2024 | [**Paper**](https://openreview.net/forum?id=0bFXbEMz8e) · [**Code**](https://github.com/facebookresearch/flowmm) |
| **Mat2Seq** | Invariant Tokenization of Crystalline Materials for Language Model Enabled Generation | NeurIPS2024 | [**Paper**](https://openreview.net/forum?id=18FGRNd0wZ&noteId=Tmq6A9Gswe) · [**Code**](https://github.com/divelab/AIRS/tree/main/OpenMat/Mat2Seq) |
| **FlowDPO** | 3D Structure Prediction of Atomic Systems with Flow-Based Direct Preference Optimization | NeurIPS2024 | [**Paper**](https://proceedings.neurips.cc/paper_files/paper/2024/hash/c6fdc94aeb2cb3a426d510d970045dab-Abstract-Conference.html) · [**Code**](https://github.com/jiaor17/FlowDPO) |
| **GenMS** | Generative Hierarchical Materials Search | NeurIPS2024 | [**Paper**](https://openreview.net/forum?id=PsPR4NOiRC&noteId=NkcymWeWnc) |
| **ChemReasoner** | CHEMREASONER: Heuristic Search over a Large Language Model’s Knowledge Space using Quantum-Chemical Feedback | ICML2024 | [**Paper**](https://openreview.net/forum?id=3tJDnEszco) · [**Code**](https://github.com/pnnl/chemreasoner) |
| **a²c** | Predicting emergence of crystals from amorphous precursors with deep learning potentials | Nature Computational Science, 2024 | [**Paper**](https://www.nature.com/articles/s43588-024-00752-y) · [**Code**](https://github.com/jax-md/jax-md/tree/main/jax_md/a2c) |
| **CrystalMath** | Rapid prediction of molecular crystal structures using simple topological and physical descriptors | Nature Communications, 2024 | [**Paper**](https://www.nature.com/articles/s41467-024-53596-5?fromPaywallRec=false) · [**Code**](https://github.com/nigalanakis/Crystal_Math) |
| **ShotgunCSP** | Shotgun crystal structure prediction using machine-learned formation energies | npj Computational Materials, 2024 | [**Paper**](https://www.nature.com/articles/s41524-024-01471-8) · [**Code**](https://github.com/TsumiNa/ShotgunCSP) |

### 2023

| Method | Paper | Venue | Links |
| :--- | :--- | :--- | :--- |
| **LCOMs** | Latent Conservative Objective Models for Data-Driven Crystal Structure Prediction | NeurIPS2023 Workshop | [**Paper**](https://openreview.net/forum?id=BTeWafMOyt) |
| **DiffCSP** | Crystal structure prediction by joint equivariant diffusion on lattices and fractional coordinates | NeurIPS2023 | [**Paper**](https://proceedings.neurips.cc/paper_files/paper/2023/hash/38b787fc530d0b31825827e2cc306656-Abstract-Conference.html) · [**Code**](https://github.com/jiaor17/DiffCSP) |
| **SyMat** | Towards symmetry-aware generation of periodic materials | NeurIPS2023 | [**Paper**](https://proceedings.neurips.cc/paper_files/paper/2023/hash/a73474c359ed523e6cd3174ed29a4d56-Abstract-Conference.html) · [**Code**](https://github.com/divelab/AIRS/tree/main/OpenMat/SyMat) |
| **EMPNN** | Equivariant Message Passing Neural Network for Crystal Material Discovery | AAAI2023 | [**Paper**](https://ojs.aaai.org/index.php/AAAI/article/view/26673) · [**Code**](https://github.com/aklipf/pegnn) |
| **GemsNet** | Unified Model for Crystalline Material Generation | IJCAI2023 | [**Paper**](https://www.ijcai.org/proceedings/2023/0669.pdf) · [**Code**](https://github.com/aklipf/GemsNet/tree/master) |
| - | Optimized Crystallographic Graph Generation for Material Science | IJCAI2023 | [**Paper**](https://www.ijcai.org/proceedings/2023/0836.pdf) · [**Code**](https://github.com/aklipf/mat-graph) |
| **PGCGM** | Physics guided deep learning for generative design of crystal materials with symmetry constraints | npj Computational Materials, 2023 | [**Paper**](https://www.nature.com/articles/s41524-023-00987-9) · [**Code**](https://github.com/MilesZhao/PGCGM) |
| **PCVAE** | PCVAE: A Physics-informed Neural Network for Determining the Symmetry and Geometry of Crystals | IJCNN2023 | [**Paper**](https://ieeexplore.ieee.org/abstract/document/10191051) · [**Code**](https://github.com/zjuKeLiu/PCVAE) |
| **Govindarajan** | Behavioral Cloning for Crystal Design | ICLR2023 Workshop | [**Paper**](https://openreview.net/forum?id=qxuIaeDlemv) |
| **CHGFlowNet** | Hierarchical GFlownet for Crystal Structure Generation | NeurIPS2023 Workshop | [**Paper**](https://openreview.net/forum?id=dJuDv4MKLE) |
| **LM-CM,LM-AC** | Language models can generate molecules, materials, and protein binding sites directly in three dimensions as xyz, cif, and pdb files | Arxiv, 2023 | [**Paper**](https://arxiv.org/abs/2305.05708) · [**Code**](https://github.com/danielflamshep/xyztransformer) |
| **SLI2Cry** | An invertible, invariant crystal representation for inverse design of solid-state materials using generative deep learning | Nature Communications, 2023 | [**Paper**](https://www.nature.com/articles/s41467-023-42870-7) · [**Code**](https://github.com/xiaohang007/SLICES/tree/main) |
| **GNoME** | Scaling deep learning for materials discovery | Nature, 2023 | [**Paper**](https://www.nature.com/articles/s41586-023-06735-9) · [**Code**](https://github.com/google-deepmind/materials_discovery) |
| **ipcsp** | Optimality guarantees for crystal structure prediction | Nature, 2023 | [**Paper**](https://www.nature.com/articles/s41586-023-06071-y?fromPaywallRec=false) · [**Code**](https://github.com/lrcfmd/ipcsp) |
| **A-Lab** | An autonomous laboratory for the accelerated synthesis of inorganic materials | Nature, 2023 | [**Paper**](https://www.nature.com/articles/s41586-023-06734-w) |

### 2022

| Method | Paper | Venue | Links |
| :--- | :--- | :--- | :--- |
| **CDVAE** | Crystal Diffusion Variational Autoencoder for Periodic Material Generation | ICLR2022 | [**Paper**](https://openreview.net/forum?id=03RLpj-tc_) · [**Code**](https://github.com/txie-93/cdvae) |
| - | Data-driven discovery of 2D materials by deep generative models | npj Computational Materials, 2022 | [**Paper**](https://www.nature.com/articles/s41524-022-00923-3) |
| - | Generative design of stable semiconductor materials using deep learning and density functional theory | npj Computational Materials, 2022 | [**Paper**](https://www.nature.com/articles/s41524-022-00850-3) |

### 2021

| Method | Paper | Venue | Links |
| :--- | :--- | :--- | :--- |
| **CubicGAN** | High-throughput discovery of novel cubic crystal materials using deep generative neural networks | Advanced Science, 2021 | [**Paper**](https://onlinelibrary.wiley.com/doi/full/10.1002/advs.202100566) · [**Code**](https://github.com/MilesZhao/CubicGAN) |
| **CCDCGAN** | Constrained crystals deep convolutional generative adversarial network for the inverse design of crystal structures | npj Computational Materials, 2021 | [**Paper**](https://www.nature.com/articles/s41524-021-00526-4) |
| **SmVAE** | Inverse design of nanoporous crystalline reticular materials with deep generative models | Nature Machine Intelligence, 2021 | [**Paper**](https://www.nature.com/articles/s42256-020-00271-1) · [**Code**](https://doi.org/10.24433/CO.8185164.v1) |

### 2020

| Method | Paper | Venue | Links |
| :--- | :--- | :--- | :--- |
| **MatGAN** | Generative adversarial networks (GAN) based efficient sampling of chemical composition space for inverse design of inorganic materials | npj Computational Materials, 2020 | [**Paper**](https://doi.org/10.1038/s41524-020-00352-0) |

### 2019

| Method | Paper | Venue | Links |
| :--- | :--- | :--- | :--- |
| **G-SchNet** | Symmetry-adapted generation of 3d point sets for the targeted discovery of molecules | NeurIPS2019 | [**Paper**](https://proceedings.neurips.cc/paper/2019/hash/a4d8e2a7e0d0c102339f97716d2fdfb6-Abstract.html) · [**Code**](https://github.com/atomistic-machine-learning/G-SchNet) |

### 2018

| Method | Paper | Venue | Links |
| :--- | :--- | :--- | :--- |
| - | Crystal Structure Prediction via Deep Learning | Journal of the American Chemical Society, 2018 | [**Paper**](https://doi.org/10.1021/jacs.8b03913) |

[Back to contents](#contents)

---

## Aiding Characterization

**58 paper entries** · 2017–2026

### 2026

| Method | Paper | Venue | Links |
| :--- | :--- | :--- | :--- |
| **XRDecoupler** | Rethinking Crystal Symmetry Prediction: A Decoupled Perspective | AAAI2026 | [**Paper**](https://ojs.aaai.org/index.php/AAAI/article/view/38657) · [**Code**](https://github.com/baigeiguai/XRDecoupler) |
| - | Predicting new research directions in materials science using large language models and concept graphs | Nature Machine Intelligence, 2026 | [**Paper**](https://www.nature.com/articles/s42256-026-01206-y) · [**Code**](https://github.com/aimat-lab/materials_concepts) |
| **XRDSol** | Equivariant diffusion solution for inorganic crystal structure determination from powder X-ray diffraction data | Nature Communications, 2026 | [**Paper**](https://www.nature.com/articles/s41467-026-70035-9) · [**Code**](https://github.com/ai4mat-zhu/XRDSol) |
| **XCCP** | KAN-enhanced contrastive learning: the accelerator of crystal structure identification from XRD patterns | npj Computational Materials, 2026 | [**Paper**](https://www.nature.com/articles/s41524-026-02015-y) |
| **CrystalX** | CrystalX: High-Accuracy Crystal Structure Analysis Using Deep Learning | Journal of the American Chemical Society, 2026 | [**Paper**](https://pubs.acs.org/doi/10.1021/jacs.5c21832) · [**Code**](https://github.com/InternScience/CrystalX) |
| **EMSeek** | Bridging electron microscopy and materials analysis with an autonomous agentic platform | Science  Advances, 2026 | [**Paper**](https://www.science.org/doi/full/10.1126/sciadv.aed0583) · [**Code**](https://github.com/PEESEgroup/EMSeek) |
| - | An agentic artificially intelligent X-ray scientist | Nature Machine Intelligence, 2026 | [**Paper**](https://www.nature.com/articles/s42256-026-01261-5) · [**Code**](https://zenodo.org/records/20017992) |
| **TGNN-ST** | Predicting slip transmission pathways using graph neural networks | npj Computational Materials, 2026 | [**Paper**](https://www.nature.com/articles/s41524-026-02218-3) |
| **TEM Agent** | TEM Agent: enhancing transmission electron microscopy with modern AI tools | npj Computational Materials, 2026 | [**Paper**](https://www.nature.com/articles/s41524-026-02103-z) · [**Code**](https://www.nature.com/articles/s41524-026-02103-z) |
| **EAA** | Experiment automation agents: automating materials characterization with vision language model agents | npj Computational Materials, 2026 | [**Paper**](https://www.nature.com/articles/s41524-026-02213-8) · [**Code**](https://github.com/AdvancedPhotonSource/EAA) |
| **Graph-FINDER** | Graph-FINDER: multimodal AI for extracting materials data from scientific figures at scale | npj Computational Materials, 2026 | [**Paper**](https://www.nature.com/articles/s41524-026-02247-y) · [**Code**](https://github.com/YoungokCha/GraphFINDER) |
| **PtyINR** | Learning neural representations for X-ray ptychography reconstruction with unknown probes | npj Computational Materials, 2026 | [**Paper**](https://www.nature.com/articles/s41524-026-02170-2) · [**Code**](https://github.com/TISGroup/PtyINR) |
| **AutoSchema** | AutoSchema: Self-Prompted Schema Induction and Evidence-Grounded Extraction for Materials Science Literature | KDD2026 | [**Paper**](https://dl.acm.org/doi/10.1145/3770855.3817812) · [**Code**](https://github.com/lisazhuuu/AutoSchema) |
| **BatteryMFormer** | BatteryMFormer: Multi-level Learning for Battery Degradation Trajectory Forecasting | KDD2026 | [**Paper**](https://dl.acm.org/doi/10.1145/3770855.3818948) · [**Code**](https://github.com/Ruifeng-Tan/BatteryMFormer) |
| **AlphaDiffract** | AlphaDiffract: automated crystallographic analysis of powder X-ray diffraction data | npj Computational Materials, 2026 | [**Paper**](https://www.nature.com/articles/s41524-026-02388-0) |
| **MatBind** | MatBind: a shared embedding space for multimodal materials characterization | npj Computational Materials, 2026 | [**Paper**](https://www.nature.com/articles/s41524-026-02382-6) |
| - | Generative inverse estimation of 3D atomic coordination from near-edge spectra via equivariant diffusion models | npj Computational Materials, 2026 | [**Paper**](https://www.nature.com/articles/s41524-026-02384-4) |
| **MatSKRAFT** | MatSKRAFT: A framework for large-scale materials knowledge extraction from scientific tables | npj Computational Materials, 2026 | [**Paper**](https://www.nature.com/articles/s41524-026-02359-5) |
| - | Unsupervised machine learning for automated crystal orientation mapping on noisy 4D-STEM data | npj Computational Materials, 2026 | [**Paper**](https://www.nature.com/articles/s41524-026-02337-x) |
| - | Physics-informed Bayesian optimization for quantitative high-resolution transmission electron microscopy | npj Computational Materials, 2026 | [**Paper**](https://www.nature.com/articles/s41524-026-02364-8) |
| **XDecomposer** | XDecomposer: Learning Prior-Free Set Decomposition for Multiphase X-ray Diffraction | NeurIPS2026 | [**Paper**](https://openreview.net/forum?id=2Q4B95mpTf#discussion) · [**Code**](https://github.com/Licht0812/XDecomposer) |
| **MSP-LLM** | MSP-LLM: A Structured Large Language Model Framework for Inorganic Material Synthesis Planning | NeurIPS2026 | [**Paper**](https://openreview.net/forum?id=uYucJYHAGU#discussion) · [**Code**](https://github.com/HeewoongNoh/MSP-LLM) |


### 2025

| Method | Paper | Venue | Links |
| :--- | :--- | :--- | :--- |
| **MatDuck** | Zero-Shot Learning for Materials Science Texts: Leveraging Duck Typing Principles | AAAI2025 | [**Paper**](https://ojs.aaai.org/index.php/AAAI/article/view/32100) · [**Code**](https://github.com/xinzcode/MatDuck) |
| **SLM-MATRIX** | SLM-MATRIX: a multi-agent trajectory reasoning and verification framework for enhancing language models in materials data extraction | npj Computational Materials, 2025 | [**Paper**](https://www.nature.com/articles/s41524-025-01719-x) · [**Code**](https://github.com/AmberGTP5/SLM-MATRIX) |
| - | Construction of a knowledge graph for framework material enabled by large language models and its application | npj Computational Materials, 2025 | [**Paper**](https://www.nature.com/articles/s41524-025-01540-6) · [**Code**](https://github.com/MontageBai/KGFM) |
| - | Unsupervised identification of crystal defects from atomistic potential descriptors | npj Computational Materials, 2025 | [**Paper**](https://www.nature.com/articles/s41524-025-01544-2) |
| **PAGL** | Learning to predict rare events: the case of abnormal grain growth | npj Computational Materials, 2025 | [**Paper**](https://www.nature.com/articles/s41524-025-01530-8) |
| **PXRDnet** | Ab initio structure solutions from nanocrystalline powder diffraction data via diffusion models | Nature Materials, 2025 | [**Paper**](https://www.nature.com/articles/s41563-025-02220-y) · [**Code**](https://github.com/gabeguo/cdvae_xrd) |
| **SBC** | Automated identification of bulk structures, two-dimensional materials, and interfaces using symmetry-based clustering | npj Computational Materials, 2025 | [**Paper**](https://www.nature.com/articles/s41524-024-01498-x) · [**Code**](https://github.com/nomad-coe/matid) |
| **DefiNet** | Modeling crystal defects using defect informed neural networks | npj Computational Materials, 2025 | [**Paper**](https://www.nature.com/articles/s41524-025-01728-w) · [**Code**](https://github.com/Shen-Group/DefiNet) |
| **PXRDGen** | Powder diffraction crystal structure determination using generative models | Nature Communications, 2025 | [**Paper**](https://www.nature.com/articles/s41467-025-62708-8) · [**Code**](https://codeocean.com/capsule/7727770/tree/v1) |
| **MOF-ChemUnity** | MOF-ChemUnity: Literature-Informed Large Language Models for Metal–Organic Framework Research | Journal of the American Chemical Society, 2025 | [**Paper**](https://pubs.acs.org/doi/10.1021/jacs.5c11789) · [**Code**](https://github.com/AI4ChemS/MOF_ChemUnity) |
| **Mat-Instruction** | Mat-Instructions: A Large-Scale Inorganic Material Instruction Dataset for Large Language Models | IJCAI2025 | [**Paper**](https://www.ijcai.org/proceedings/2025/1089.pdf) |
| **MATTER** | Incorporating Domain Knowledge into Materials Tokenization | ACL2025 | [**Paper**](https://aclanthology.org/2025.acl-long.474/) · [**Code**](https://github.com/yerimoh/MATTER) |
| **LLaMP** | LLaMP: Large Language Model Made Powerful for High-fidelity Materials Knowledge Retrieval | EMNLP2025 | [**Paper**](https://aclanthology.org/2025.emnlp-main.1280/) · [**Code**](https://github.com/chiang-yuan/llamp) |
| **Daisy** | Data-driven microstructural optimization of Ag-Bi-I perovskite-inspired materials | npj Computational Materials, 2025 | [**Paper**](https://www.nature.com/articles/s41524-025-01701-7) · [**Code**](https://github.com/uwsunlab/Daisy) |
| **CrystalShift** | Probabilistic phase labeling and lattice refinement for autonomous materials research | npj Computational Materials, 2025 | [**Paper**](https://www.nature.com/articles/s41524-025-01627-0) |
| - | FerroAI: a deep learning model for predicting phase diagrams of ferroelectric materials | npj Computational Materials, 2025 | [**Paper**](https://www.nature.com/articles/s41524-025-01778-0) · [**Code**](https://huggingface.co/FerroAI/FerroAI) |
| **AMASE** | Real-time experiment-theory closed-loop interaction for autonomous materials science | Science  Advances, 2025 | [**Paper**](https://www.science.org/doi/full/10.1126/sciadv.adu7426) |

### 2024

| Method | Paper | Venue | Links |
| :--- | :--- | :--- | :--- |
| **XRD-AutoAnalyzer** | Integrated analysis of X-ray diffraction patterns and pair distribution functions for machine-learned phase identification | npj Computational Materials, 2024 | [**Paper**](https://www.nature.com/articles/s41524-024-01230-9?fromPaywallRec=false) · [**Code**](https://github.com/njszym/XRD-AutoAnalyzer) |
| **CrystalNet** | Towards end-to-end structure determination from x-ray diffraction data using deep learning | npj Computational Materials, 2024 | [**Paper**](https://www.nature.com/articles/s41524-024-01401-8) · [**Code**](https://github.com/gabeguo/deep-crystallography-public) |
| - | Construction and Application of Materials Knowledge Graph in Multidisciplinary Materials Science via Large Language Model | NeurIPS2024 | [**Paper**](https://openreview.net/forum?id=GB5a0RRYuv) · [**Code**](https://github.com/MasterAI-EAM/Material-Knowledge-Graph) |
| - | Structured information extraction from scientific text with large language models | Nature Communications, 2024 | [**Paper**](https://www.nature.com/articles/s41467-024-45563-x?fromPaywallRec=false) · [**Code**](https://github.com/LBNLP/NERRE) |
| - | Accelerating materials language processing with large language models | Communications Materials, 2024 | [**Paper**](https://www.nature.com/articles/s43246-024-00449-9?fromPaywallRec=false) · [**Code**](https://github.com/jwchoi95/GPT_MLP) |

### 2023

| Method | Paper | Venue | Links |
| :--- | :--- | :--- | :--- |
| - | Adaptively driven X-ray diffraction guided by machine learning for autonomous phase identification | npj Computational Materials, 2023 | [**Paper**](https://www.nature.com/articles/s41524-023-00984-y?fromPaywallRec=false) · [**Code**](https://github.com/njszym/AdaptiveXRD) |
| - | Automated classification of big X-ray diffraction data using deep learning models | npj Computational Materials, 2023 | [**Paper**](https://www.nature.com/articles/s41524-023-01164-8?fromPaywallRec=false) · [**Code**](https://github.com/AGI-init/XRDs) |

### 2022

| Method | Paper | Venue | Links |
| :--- | :--- | :--- | :--- |
| **MatSciBERT** | MatSciBERT: A materials domain language model for text mining and information extraction | npj Computational Materials, 2022 | [**Paper**](https://www.nature.com/articles/s41524-022-00784-w) · [**Code**](https://github.com/M3RG-IITD/MatSciBERT) |

### 2021

| Method | Paper | Venue | Links |
| :--- | :--- | :--- | :--- |
| - | Deep Learning-Assisted Quantification of Atomic Dopants and Defects in 2D Materials | Advanced Science, 2021 | [**Paper**](https://onlinelibrary.wiley.com/doi/full/10.1002/advs.202101099) |
| **PQ-Net** | A deep convolutional neural network for real-time full profile analysis of big powder diffraction data | npj Computational Materials, 2021 | [**Paper**](https://www.nature.com/articles/s41524-021-00542-4) |
| - | Deep learning for visualization and novelty detection in large X-ray diffraction datasets | npj Computational Materials, 2021 | [**Paper**](https://www.nature.com/articles/s41524-021-00575-9) |

### 2020

| Method | Paper | Venue | Links |
| :--- | :--- | :--- | :--- |
| - | Identification of crystal symmetry from noisy diffraction patterns by a shape analysis and deep learning | npj Computational Materials, 2020 | [**Paper**](https://www.nature.com/articles/s41524-020-00466-5) |

### 2019

| Method | Paper | Venue | Links |
| :--- | :--- | :--- | :--- |
| - | Synthesis, optical imaging, and absorption spectroscopy data for 179072 metal oxides | Scientific Data, 2019 | [**Paper**](https://www.nature.com/articles/s41597-019-0019-4) |
| - | Fast and interpretable classification of small X-ray diffraction datasets using data augmentation and deep neural networks | npj Computational Materials, 2019 | [**Paper**](https://www.nature.com/articles/s41524-019-0196-x) |
| **Mat2Vec** | Unsupervised word embeddings capture latent knowledge from materials science literature | Nature, 2019 | [**Paper**](https://www.nature.com/articles/s41586-019-1335-8) · [**Code**](https://github.com/materialsintelligence/mat2vec) |

### 2018

| Method | Paper | Venue | Links |
| :--- | :--- | :--- | :--- |
| - | Insightful classification of crystal structures using deep learning | Nature Communications, 2018 | [**Paper**](https://www.nature.com/articles/s41467-018-05169-6) |
| - | Advanced steel microstructural classification by deep learning methods | Scientific Reports, 2018 | [**Paper**](https://www.nature.com/articles/s41598-018-20037-5) |

### 2017

| Method | Paper | Venue | Links |
| :--- | :--- | :--- | :--- |
| - | Neural network for nanoscience scanning electron microscope image recognition | Scientific Reports, 2017 | [**Paper**](https://www.nature.com/articles/s41598-017-13565-z) |
| - | Classification of crystal structure using a convolutional neural network | IUCrJ,2017 | [**Paper**](https://journals.iucr.org/m/issues/2017/04/00/fc5018/index.html) |

[Back to contents](#contents)

---

## Accelerating Theoretical Computation

**83 paper entries** · 2007–2026

### 2026

| Method | Paper | Venue | Links |
| :--- | :--- | :--- | :--- |
| - | Robust and Interpretable Adaptation of Equivariant Materials Foundation Models via Sparsity-promoting Fine-tuning | ICLR2026 | [**Paper**](https://openreview.net/forum?id=moBqB1CUym) · [**Code**](https://openreview.net/forum?id=moBqB1CUym) |
| **NextHAM** | Advancing Universal Deep Learning for Electronic-Structure Hamiltonian Prediction of Materials | ICLR2026 | [**Paper**](https://openreview.net/forum?id=YvmR4vNai2) · [**Code**](https://github.com/DavidYin94/NextHAM) |
| **MatRIS** | MatRIS: Toward Reliable and Efficient Pretrained Machine Learning Interaction Potentials | ICLR2026 | [**Paper**](https://openreview.net/forum?id=5xBT5Ziute) |
| **DistMLIP** | DistMLIP: A Distributed Inference Platform for Machine Learning Interatomic Potentials | ICLR2026 | [**Paper**](https://openreview.net/forum?id=4tasfBIPxp) |
| **Uni-HamGNN** | A universal spin–orbit-coupled Hamiltonian model for accelerated quantum material discovery | Nature Machine Intelligence, 2026 | [**Paper**](https://www.nature.com/articles/s42256-026-01196-x) · [**Code**](https://github.com/QuantumLab-ZY/HamGNN) |
| **RANGE** | Extending the range of graph neural networks with global encodings | Nature Communications, 2026 | [**Paper**](https://www.nature.com/articles/s41467-026-69715-3) · [**Code**](https://github.com/ClementiGroup/range) |
| **SevenNet-Omni** | Optimizing cross-domain transfer for universal machine learning interatomic potentials | Nature Communications, 2026 | [**Paper**](https://www.nature.com/articles/s41467-026-70195-8) · [**Code**](https://github.com/MDIL-SNU/SevenNet) |
| **EFA** | Machine learning global atomic representations with Euclidean fast attention | Nature Machine Intelligence, 2026 | [**Paper**](https://www.nature.com/articles/s42256-026-01195-y) · [**Code**](https://github.com/thorben-frank/euclidean_fast_attention) |
| **ARK** | Angular relational knowledge distillation of machine learning interatomic potentials for scalable catalyst exploration | npj Computational Materials, 2026 | [**Paper**](https://www.nature.com/articles/s41524-026-02062-5) · [**Code**](https://github.com/hyukjunlim/ARK) |
| - | A domain-specific machine learning potential model for metallic materials spanning 53 elements | npj Computational Materials, 2026 | [**Paper**](https://www.nature.com/articles/s41524-026-02072-3) |
| **TrajCast** | Force-free molecular dynamics through autoregressive equivariant networks | Nature Machine Intelligence, 2026 | [**Paper**](https://www.nature.com/articles/s42256-026-01227-7) · [**Code**](https://github.com/IBM/trajcast) |
| - | Platonic representation of foundation machine learning interatomic potentials | Nature Machine Intelligence, 2026 | [**Paper**](https://www.nature.com/articles/s42256-026-01235-7) · [**Code**](https://github.com/WMD-group/PlatonicRep) |
| - | Machine-learning-guided tungsten single atoms promote oxyhydroxides for noble-metal-free water electrolysis | Nature Communications, 2026 | [**Paper**](https://www.nature.com/articles/s41467-026-68735-3) · [**Code**](https://zenodo.org/records/18205124) |
| - | Teaching Molecular Dynamics to a Non-Autoregressive Ionic Transport Predictor | ICML2026 | [**Paper**](https://openreview.net/forum?id=JJ3KlnhGJJ) · [**Code**](https://github.com/jykim-git/MD) |
| **E2Former-V2** | E2Former-V2: On-the-Fly Equivariant Attention with Linear Activation Memory | ICML2026 | [**Paper**](https://openreview.net/forum?id=gIUVdEAa3l) · [**Code**](https://github.com/IQuestLab/UBio-MolFM/tree/main) |
| **PFT** | PFT: Phonon Fine-tuning for Machine Learned Interatomic Potentials | ICML2026 | [**Paper**](https://openreview.net/forum?id=QC9S8gUOYc) · [**Code**](https://github.com/atomicarchitects/nequix) |
| - | Smooth Dynamic Cutoffs for Machine Learning Interatomic Potentials | ICML2026 | [**Paper**](https://openreview.net/forum?id=BCVB3TFpk5) · [**Code**](https://github.com/AegisIK/smooth-dynamic-cutoff) |
| **AllScAIP** | A recipe for scalable attention-based ML potentials: unlocking long-range accuracy with all-to-all node attention | ICML2026 | [**Paper**](https://openreview.net/forum?id=oZg9YF9dkz) · [**Code**](https://github.com/facebookresearch/fairchem) |
| **BLIPs** | BLIPs: Bayesian Learned Interatomic Potentials | ICML2026 | [**Paper**](https://openreview.net/forum?id=ZSZW2diTs5) · [**Code**](https://github.com/dario-coscia/blip) |
| **NEP89** | NEP89: universal neuroevolution potential for inorganic and organic materials across 89 elements | Nature Computational Science, 2026 | [**Paper**](https://www.nature.com/articles/s43588-026-01009-6) · [**Code**](https://github.com/brucefan1983/GPUMD-Tutorials/tree/main/examples/26_fine_tune_NEP89) |
| **CliffordIP** | CliffordIP: Clifford algebra equivariant interatomic potentials for heterogeneous catalysis | npj Computational Materials, 2026 | [**Paper**](https://www.nature.com/articles/s41524-026-02259-8) · [**Code**](https://github.com/KurbanIntelligenceLab/CliffordIP) |
| **HackNIP** | Leveraging neural network interatomic potentials for a foundation model of chemistry | npj Computational Materials, 2026 | [**Paper**](https://www.nature.com/articles/s41524-026-02167-x) · [**Code**](https://github.com/parkyjmit/HackNIP) |
| **CarNet** | Atomistic machine learning with irreducible Cartesian natural tensors | Nature Communications, 2026 | [**Paper**](https://www.nature.com/articles/s41467-026-77263-z) · [**Code**](https://github.com/wengroup/carnet) |
| **GRACE** | Graph atomic cluster expansion for foundational machine learning interatomic potentials | npj Computational Materials, 2026 | [**Paper**](https://www.nature.com/articles/s41524-026-01979-1) · [**Code**](https://github.com/ICAMS/grace-tensorpotential) |
| **SevenNet-reEWC** | An efficient forgetting-aware fine-tuning framework for pretrained universal machine-learning interatomic potentials | npj Computational Materials, 2026 | [**Paper**](https://www.nature.com/articles/s41524-025-01895-w) |
| - | Heterogeneous ensemble enables a universal uncertainty metric for atomistic foundation models | npj Computational Materials, 2026 | [**Paper**](https://www.nature.com/articles/s41524-025-01905-x) |
| **DeepH-pack** | DeepH-pack: a general-purpose neural network package for deep-learning electronic structure calculations | npj Computational Materials, 2026 | [**Paper**](https://doi.org/10.1038/s41524-026-02219-2) |
| **AtomWorld-Mem** | AtomWorld-Mem: Memory-Restored World States for Long-Horizon Atomistic Evolution | NeurIPS2026 | [**Paper**](https://openreview.net/forum?id=6wc2BIP9Oe#discussion) |
| **MCSA** | MCSA: Multi-Cutoff Spectral Aggregation in SO(3) Equivariant GNNs for Interatomic Potentials | NeurIPS2026 | [**Paper**](https://openreview.net/forum?id=sP37ySEbfu#discussion) · [**Code**](https://github.com/JF-Tan/MCSA) |
| - | Compact SO(3) Equivariant Atomistic Foundation Models via Structural Pruning | NeurIPS2026 | [**Paper**](https://openreview.net/forum?id=AJ8IWO0noE#discussion) · [**Code**](https://github.com/HPC-AI-Team/SO3-Pruning) |
| **MICA** | MICA: Activation Checkpointing for Double-Backward Training of Machine Learning Interatomic Potentials | NeurIPS2026 | [**Paper**](https://openreview.net/forum?id=l01VgKyaZx#discussion) |
| **Flux** | Flux: Online, Fine-Grained Data Scheduling for Training Machine Learning Interatomic Potentials | NeurIPS2026 | [**Paper**](https://openreview.net/forum?id=cTBlOIoXV7#discussion) |
| **HotRelax** |High-order tensor neural network for iteration-free structure relaxation | Nature Communications, 2026 | [**Paper**](https://www.nature.com/articles/s41467-026-79929-0) · [**Code**](https://github.com/ShbYu/HotRelax) |
| **MACE-MDP** |MACE-MDP: a general dipole and polarizability model for organic molecules and materials | Nature Communications, 2026 | [**Paper**](https://www.nature.com/articles/s41467-026-80460-5) · [**Code**](https://github.com/Nilsgoe/MACE-MDP) |
| **QET** | A linear-scaling charge-aware foundation potential for atomistic simulations | Nature Computational Science, 2026 | [**Paper**](https://www.nature.com/articles/s43588-026-01074-x) · [**Code**](https://zenodo.org/records/22787755) |




### 2025

| Method | Paper | Venue | Links |
| :--- | :--- | :--- | :--- |
| - | Universal machine learning interatomic potentials are ready for phonons | npj Computational Materials, 2025 | [**Paper**](https://www.nature.com/articles/s41524-025-01650-1?fromPaywallRec=false) · [**Code**](https://github.com/hyllios/utils/tree/main/) |
| **AssembleFlow** | AssembleFlow: Rigid Flow Matching with Inertial Frames for Molecular Assembly | ICLR2025 | [**Paper**](https://openreview.net/forum?id=jckKNzYYA6) |
| **SLEM** | Learning local equivariant representations for quantum operators | ICLR2025 | [**Paper**](https://openreview.net/forum?id=kpq3IIjUD3) |
| - | Machine learning Hubbard parameters with equivariant neural networks | npj Computational Materials, 2025 | [**Paper**](https://www.nature.com/articles/s41524-024-01501-5) · [**Code**](https://github.com/camml-lab/hubbardml/) |
| **PIWSL** | Physics-Informed Weakly Supervised Learning For Interatomic Potentials | ICML2025 | [**Paper**](https://openreview.net/forum?id=dlshKV0S9t) · [**Code**](https://github.com/nec-research/PICPS-ML4Sci) |
| **ELoRA** | ELoRA: Low-Rank Adaptation for Equivariant GNNs | ICML2025 | [**Paper**](https://openreview.net/forum?id=hcoxm3Vwgy) · [**Code**](https://github.com/hyjwpk/ELoRA) |
| - | Learning the Electronic Hamiltonian of Large Atomic Structures | ICML2025 | [**Paper**](https://openreview.net/forum?id=WGejWCgrpD) · [**Code**](https://github.com/chexia8/large_atomic_structures) |
| **eSEN** | Learning Smooth and Expressive Interatomic Potentials for Physical Property Prediction | ICML2025 | [**Paper**](https://openreview.net/forum?id=R0PBjxIbgm) · [**Code**](https://github.com/facebookresearch/fairchem) |
| - | The dark side of the forces: assessing non-conservative force models for atomistic machine learning | ICML2025 | [**Paper**](https://openreview.net/forum?id=OEl3L8osas) |
| **UMA** | UMA: A Family of Universal Models for Atoms | NeurIPS2025 | [**Paper**](https://neurips.cc/virtual/2025/poster/117891) |
| **TraceGrad** | TraceGrad: a Framework Learning Expressive SO(3)-equivariant Non-linear Representations for Electronic-Structure Hamiltonian Prediction | ICML2025 | [**Paper**](https://openreview.net/forum?id=sezgRffNiS) · [**Code**](https://drive.google.com/file/d/1KVWrdCY_fIx88O5Me80EQeIu6A0xUWmT/view) |
| **Spin-informed GNN** | Spin-informed universal graph neural networks for simulating magnetic ordering | Proceedings of the National Academy of Sciences, 2025 | [**Paper**](https://www.pnas.org/doi/abs/10.1073/pnas.2422973122) |
| **MLIP Arena** | MLIP Arena: Advancing Fairness and Transparency in Machine Learning Interatomic Potentials via an Open, Accessible Benchmark Platform | NeurIPS2025 | [**Paper**](https://neurips.cc/virtual/2025/poster/121648) · [**Code**](https://github.com/atomind-ai/mlip-arena) |
| **E2Former** | E2Former: An Efficient and Equivariant Transformer with Linear-Scaling Tensor Products | NeurIPS2025 | [**Paper**](https://openreview.net/forum?id=ls5L4IMEwt) · [**Code**](https://github.com/liyy2/E2Former) |
| **LiFlow** | Flow matching for accelerated simulation of atomic transport in crystalline materials | Nature Machine Intelligence, 2025 | [**Paper**](https://www.nature.com/articles/s42256-025-01125-4) · [**Code**](https://github.com/learningmatter-mit/liflow) |
| **E2GNN** | Efficient equivariant model for machine learning interatomic potentials | npj Computational Materials, 2025 | [**Paper**](https://www.nature.com/articles/s41524-025-01535-3?fromPaywallRec=false) · [**Code**](https://github.com/Shen-Group/E2GNN) |
| **AlphaNet** | AlphaNet: scaling up local-frame-based neural network interatomic potentials | npj Computational Materials, 2025 | [**Paper**](https://www.nature.com/articles/s41524-025-01817-w) · [**Code**](https://github.com/zmyybc/AlphaNet) |
| - | Accurate machine learning interatomic potentials for polyacene molecular crystals: application to single molecule host-guest systems | npj Computational Materials, 2025 | [**Paper**](https://www.nature.com/articles/s41524-025-01825-w) |
| - | Universal machine learning interatomic potentials are ready for phonons | npj Computational Materials, 2025 | [**Paper**](https://www.nature.com/articles/s41524-025-01650-1) · [**Code**](https://github.com/hyllios/utils/tree/main/) |
| - | Interpolation and differentiation of alchemical degrees of freedom in machine learning interatomic potentials | Nature Communications, 2025 | [**Paper**](https://www.nature.com/articles/s41467-025-59543-2) · [**Code**](https://github.com/learningmatter-mit/alchemical-mlip) |
| - | Systematic softening in universal machine learning interatomic potentials | npj Computational Materials, 2025 | [**Paper**](https://www.nature.com/articles/s41524-024-01500-6?fromPaywallRec=false) |
| - | Cross-functional transferability in foundation machine learning interatomic potentials | npj Computational Materials, 2025 | [**Paper**](https://www.nature.com/articles/s41524-025-01796-y) · [**Code**](https://github.com/CederGroupHub/chgnet/tree/main/chgnet/pretrained/r2scan) |
| - | A foundation machine learning potential with polarizable long-range interactions for materials modelling | Nature Communications, 2025 | [**Paper**](https://www.nature.com/articles/s41467-025-65496-3) · [**Code**](https://github.com/reaxnet/reaxnet) |
| **SurFF** | SurFF: a foundation model for surface exposure and morphology across intermetallic crystals | Nature Computational Science, 2025 | [**Paper**](https://www.nature.com/articles/s43588-025-00839-0) · [**Code**](https://github.com/Long1Corn/SurFF) |
| - | Systematic softening in universal machine learning interatomic potentials | npj Computational Materials, 2025 | [**Paper**](https://www.nature.com/articles/s41524-024-01500-6) |
| **PET-MAD** | PET-MAD as a lightweight universal interatomic potential for advanced materials modeling | Nature Communications, 2025 | [**Paper**](https://www.nature.com/articles/s41467-025-65662-7) · [**Code**](https://github.com/lab-cosmo/pet-mad) |
| - | Data-efficient construction of high-fidelity graph deep learning interatomic potentials | npj Computational Materials, 2025 | [**Paper**](https://www.nature.com/articles/s41524-025-01550-4) |

### 2024

| Method | Paper | Venue | Links |
| :--- | :--- | :--- | :--- |
| **AdsorbDiff** | AdsorbDiff: Adsorbate Placement via Conditional Denoising Diffusion | ICML2024 | [**Paper**](https://openreview.net/forum?id=ZMgpE58PMj) · [**Code**](https://github.com/AdeeshKolluru/AdsorbDiff) |
| - | Multimodal language and graph learning of adsorption configuration in catalysis | Nature Machine Intelligence, 2024 | [**Paper**](https://www.nature.com/articles/s42256-024-00930-7) · [**Code**](https://github.com/hoon-ock/multi-view) |
| **DeepRelax** | Scalable crystal structure relaxation using an iteration-free deep generative model with uncertainty quantification | Nature Communications, 2024 | [**Paper**](https://www.nature.com/articles/s41467-024-52378-3) · [**Code**](https://github.com/Shen-Group/DeepRelax) |
| **DPA-1** | Pretraining of attention-based deep learning potential model for molecular simulation | npj Computational Materials, 2024 | [**Paper**](https://www.nature.com/articles/s41524-024-01278-7) · [**Code**](https://github.com/deepmodeling/deepmd-kit) |
| **DPA-2** | DPA-2: a large atomic model as a multi-task learner | npj Computational Materials, 2024 | [**Paper**](https://www.nature.com/articles/s41524-024-01493-2) · [**Code**](https://doi.org/10.5281/zenodo.13342300) |
| **EquiformerV2** | EquiformerV2: Improved Equivariant Transformer for Scaling to Higher-Degree Representations | ICLR2024 | [**Paper**](https://openreview.net/forum?id=mCOBKZmrzD) · [**Code**](https://github.com/atomicarchitects/equiformer_v2) |

### 2023

| Method | Paper | Venue | Links |
| :--- | :--- | :--- | :--- |
| **FAENet** | FAENet: Frame Averaging Equivariant GNN for Materials Modeling | ICML2023 | [**Paper**](https://proceedings.mlr.press/v202/duval23a.html) |
| **CHGNet** | CHGNet as a pretrained universal neural network potential for charge-informed atomistic modelling | Nature Machine Intelligence, 2023 | [**Paper**](https://www.nature.com/articles/s42256-023-00716-3) · [**Code**](https://github.com/CederGroupHub/chgnet) |
| - | Forces are not Enough: Benchmark and Critical Evaluation for Machine Learning Force Fields with Molecular Simulations | Transactions on Machine Learning Research, 2023 | [**Paper**](https://openreview.net/forum?id=A8pqQipwkt) |
| **DeepH-E3** | General framework for E (3)-equivariant neural network representation of density functional theory Hamiltonian | Nature Communications, 2023 | [**Paper**](https://www.nature.com/articles/s41467-023-38468-8) · [**Code**](https://github.com/Xiaoxun-Gong/DeepH-E3/tree/main) |
| **Equiformer** | Equiformer: Equivariant Graph Attention Transformer for 3D Atomistic Graphs | ICLR2023 | [**Paper**](https://openreview.net/forum?id=KwmPfARgOTD) · [**Code**](https://github.com/atomicarchitects/equiformer) |
| **eSCN** | Reducing SO(3) Convolutions to SO(2) for Efficient Equivariant GNNs | ICML2023 | [**Paper**](https://proceedings.mlr.press/v202/passaro23a.html) |
| **AdsorbML** | AdsorbML: a leap in efficiency for adsorption energy calculations using generalizable machine learning potentials | npj Computational Materials, 2023 | [**Paper**](https://www.nature.com/articles/s41524-023-01121-5) |

### 2022

| Method | Paper | Venue | Links |
| :--- | :--- | :--- | :--- |
| **NequIP** | E (3)-equivariant graph neural networks for data-efficient and accurate interatomic potentials | Nature Communications, 2022 | [**Paper**](https://www.nature.com/articles/s41467-022-29939-5) · [**Code**](https://github.com/mir-group/nequip) |
| **MACE** | MACE: Higher order equivariant message passing neural networks for fast and accurate force fields | NeurIPS2022 | [**Paper**](https://proceedings.neurips.cc/paper_files/paper/2022/hash/4a36c3c51af11ed9f34615b81edb5bbc-Abstract-Conference.html) · [**Code**](https://github.com/ACEsuit/mace) |
| **M3GNet** | A universal graph deep learning interatomic potential for the periodic table | Nature Computational Science, 2022 | [**Paper**](https://www.nature.com/articles/s43588-022-00349-3) · [**Code**](https://github.com/materialsvirtuallab/m3gnet) |
| - | Injecting domain knowledge from empirical interatomic potentials to neural networks for predicting material properties | NeurIPS2022 | [**Paper**](https://proceedings.neurips.cc/paper_files/paper/2022/hash/5ef1df239d6640a27dd6ed9a59f518c9-Abstract-Conference.html) · [**Code**](https://github.com/shuix007/EIP4NNPotentials) |
| **DeepH** | Deep-learning density functional theory Hamiltonian for efficient ab initio electronic-structure calculation | Nature Computational Science, 2022 | [**Paper**](https://www.nature.com/articles/s43588-022-00265-6) · [**Code**](https://github.com/mzjb/DeepH-pack) |

### 2021

| Method | Paper | Venue | Links |
| :--- | :--- | :--- | :--- |
| **GemNet** | GemNet: Universal Directional Graph Neural Networks for Molecules | NeurIPS2021 | [**Paper**](https://proceedings.neurips.cc/paper_files/paper/2021/hash/35cf8659cfcb13224cbd47863a34fc58-Abstract.html) |

### 2020

| Method | Paper | Venue | Links |
| :--- | :--- | :--- | :--- |
| **DimeNet** | Directional Message Passing for Molecular Graphs | ICLR2020 | [**Paper**](https://openreview.net/forum?id=B1eWbxStPH) · [**Code**](https://github.com/gasteigerjo/dimenet) |

### 2019

| Method | Paper | Venue | Links |
| :--- | :--- | :--- | :--- |
| **Cormorant** | Cormorant: Covariant molecular neural networks | NeurIPS2019 | [**Paper**](https://proceedings.neurips.cc/paper/2019/hash/03573b32b2746e6e8ca98b9123f2249b-Abstract.html) · [**Code**](https://github.com/risilab/cormorant) |

### 2018

| Method | Paper | Venue | Links |
| :--- | :--- | :--- | :--- |
| **DPMD** | Deep Potential Molecular Dynamics: A Scalable Model with the Accuracy of Quantum Mechanics | Physical Review Letters, 2018 | [**Paper**](https://doi.org/10.1103/PhysRevLett.120.143001) |

### 2010

| Method | Paper | Venue | Links |
| :--- | :--- | :--- | :--- |
| - | Gaussian approximation potentials: The accuracy of quantum mechanics, without the electrons | Physical Review Letters, 2010 | [**Paper**](https://journals.aps.org/prl/abstract/10.1103/PhysRevLett.104.136403) |

### 2007

| Method | Paper | Venue | Links |
| :--- | :--- | :--- | :--- |
| **BPNN** | Generalized neural-network representation of high-dimensional potential-energy surfaces | Physical Review Letters, 2007 | [**Paper**](https://journals.aps.org/prl/abstract/10.1103/PhysRevLett.98.146401) |

[Back to contents](#contents)

---

## Benchmark

**37 paper entries** · 2020–2026

### 2026

| Method | Paper | Venue | Links |
| :--- | :--- | :--- | :--- |
| **HSG-12M** | HSG-12M: A Large-Scale Dataset of Spatial Multigraphs from the Energy Spectra of non-Hermitian Crystals | ICLR2026 | [**Paper**](https://openreview.net/forum?id=YxuKCME576) · [**Code**](https://github.com/sarinstein-yan/HSG-12M) · [**Code**](https://github.com/sarinstein-yan/Poly2Graph) |
| **CatalystBench** | CatalystBench: A Comprehensive Multi-Task Benchmark for Advancing Language Models in Catalysis Science | ICLR2026 | [**Paper**](https://openreview.net/forum?id=tCFYwPdmT4) |
| **MOFSimBench** | MOFSimBench: evaluating universal machine learning interatomic potentials in metal-organic framework molecular modeling | npj Computational Materials, 2026 | [**Paper**](https://www.nature.com/articles/s41524-025-01872-3) · [**Code**](https://github.com/AI4ChemS/mofsim-bench) |
| **LAMBench** | LAMBench: A Benchmark for Large Atomistic Models | npj Computational Materials, 2026 | [**Paper**](https://www.nature.com/articles/s41524-025-01929-3) · [**Code**](https://github.com/deepmodeling/lambench) |
| **AtomWorld** | AtomWorld: A Benchmark for Evaluating Spatial Reasoning in Large Language Models on Material Structures | ICML2026 | [**Paper**](https://openreview.net/forum?id=tqr5sZlS6Y) · [**Code**](https://github.com/MasterAI-EAM/atomworld) |
| **MADE** | MADE: Benchmark Environments for Closed-Loop Materials Discovery | ICML2026 | [**Paper**](https://openreview.net/forum?id=nrXxVDYMMF) · [**Code**](https://github.com/diffractivelabs/MADE) |
| **SciAgentGym** | SciAgentGym: Benchmarking Multi-Step Scientific Tool-Use in LLM Agents | ICML2026 | [**Paper**](https://openreview.net/forum?id=0Moj0YgFEF) |
| **Metal-43** | Origin of the machine learning forces field errors across metal elements | npj Computational Materials, 2026 | [**Paper**](https://www.nature.com/articles/s41524-026-01977-3?fromPaywallRec=false) · [**Code**](https://archive.materialscloud.org/records/desfh-3ma25) |
| - | Benchmarking universal machine learning interatomic potentials on elemental systems | npj Computational Materials, 2026 | [**Paper**](https://www.nature.com/articles/s41524-026-02251-2?fromPaywallRec=false#code-availability) · [**Code**](https://rodare.hzdr.de/record/4596) |
| **UniFFBench** | UniFFBench: evaluating universal machine learning force fields against experimental measurements | Nature Computational Science, 2026 | [**Paper**](https://www.nature.com/articles/s43588-026-01019-4) · [**Code**](https://github.com/M3RG-IITD/UniFFBench) |
| **UniHam** | UniHam: A Large-Scale SOC-Complete Dataset and Benchmark for Hamiltonian Learning in Materials | KDD2026 | [**Paper**](https://dl.acm.org/doi/10.1145/3770855.3817531) |
| **MatSciBench** | MatSciBench: Benchmarking the Reasoning Ability of Large Language Models in Materials Science | KDD2026 | [**Paper**](https://dl.acm.org/doi/epdf/10.1145/3770855.3818888) · [**Code**](https://github.com/Jun-Kai-Zhang/MatSciBench) |
| **MatUQ** | MatUQ: A Benchmark for Uncertainty-Aware Out-of-Distribution Materials Property Prediction with Graph Neural Networks | npj Computational Materials, 2026 | [**Paper**](https://www.nature.com/articles/s41524-026-02272-x) · [**Code**](https://github.com/researchdev7/MatUQ) |
| **OMat24** | The Open Materials 2024 (OMat24) inorganic materials dataset and models | Nature Computational Science, 2026 | [**Paper**](https://www.nature.com/articles/s43588-026-00996-w) · [**Code**](https://doi.org/10.5281/zenodo.19687080) |
| - | Navigating order-disorder family trees via group-subgroup transitions | npj Computational Materials, 2026 | [**Paper**](https://www.nature.com/articles/s41524-026-02386-2) |
| **OPAL-Bench** | Quantitative Assessment of Crystal Structure Prediction | NeurIPS2026 | [**Paper**](https://openreview.net/forum?id=rtIvlv5N1r#discussion) · [**Code**](https://github.com/BCV-Uniandes/OPAL) |
| **MOOD** | MOOD: Benchmarking Post-Hoc OOD Detection for Materials Property Prediction | NeurIPS2026 | [**Paper**](https://openreview.net/forum?id=XD8uZJ05Fn#discussion) · [**Code**](https://github.com/vertaix/mood-benchmark) |
| **ZeoBench** | ZeoBench: A Benchmark for Self-Supervised Learning on 3D Zeolite Representations | NeurIPS2026 | [**Paper**](https://openreview.net/forum?id=HGGEjqZduv#discussion) · [**Code**](https://github.com/cvl-umass/ZeoBench) |
| **MaterialsSaddles** | MaterialsSaddles: 32 Million Transition States and a Flow-Matching Saddle-Point Predictor for Materials | NeurIPS2026 | [**Paper**](https://openreview.net/forum?id=5lFUOghgb2#discussion) · [**Code**](https://huggingface.co/datasets/SciLM/MaterialsSaddles) |
| **InformedXRD** | InformedXRD: Reproducible Benchmarks and Physics-Informed Evaluation for Powder Diffraction Symmetry Classification | NeurIPS2026 | [**Paper**](https://openreview.net/forum?id=snum235vrK#discussion) · [**Code**](https://github.com/scattering/InformedXRD) |
| **AET-Bench** | AET-Bench: Pixel-Accurate Atomic Tomography Is Not Atom-Accurate | NeurIPS2026 | [**Paper**](https://openreview.net/forum?id=GmdQ25dIWq#discussion) · [**Code**](https://github.com/pone7/4D-ATE) |
| **MatCurvs** | MatCurvs: Article Real-Coordinate Curve Extraction for Agent-Ready Materials Reasoning | NeurIPS2026 | [**Paper**](https://openreview.net/forum?id=uHECG4TS6s#discussion) · [**Code**](https://github.com/yinliang420/matcurvs) |
| **CME–SpectrumBench** | CME–SpectrumBench: Can LLMs Analyze Condensed Matter Spectral Data? | NeurIPS2026 | [**Paper**](https://openreview.net/forum?id=NHQBRaklRP#discussion) · [**Code**](https://huggingface.co/datasets/jingene/CMESpectrumBench) |


### 2025

| Method | Paper | Venue | Links |
| :--- | :--- | :--- | :--- |
| **SimXRD** | SimXRD-4M: Big Simulated X-ray Diffraction Data and Crystalline Symmetry Classification Benchmark | ICLR2025 | [**Paper**](https://openreview.net/forum?id=mkuB677eMM) · [**Code**](https://github.com/Bin-Cao/SimXRD) |
| **ECD** | ECD: A Machine Learning Benchmark for Predicting Enhanced-Precision Electronic Charge Density in Crystalline Inorganic Materials | ICLR2025 | [**Paper**](https://openreview.net/forum?id=SBCMNc3Mq3) · [**Code**](https://github.com/pincher-chen/ECDBench) |
| **MaCBench** | Probing the limitations of multimodal language models for chemistry and materials research | Nature Computational Science, 2025 | [**Paper**](https://www.nature.com/articles/s43588-025-00836-3) · [**Code**](https://github.com/lamalab-org/chembench/) |
| **Matbench Discovery** | A framework to evaluate machine learning crystal stability predictions | Nature Machine Intelligence, 2025 | [**Paper**](https://www.nature.com/articles/s42256-025-01055-1?fromPaywallRec=false) · [**Code**](https://github.com/janosh/matbench-discovery) |
| **MatGL** | Materials Graph Library (MatGL), an open-source graph deep learning library for materials science and chemistry | npj Computational Materials, 2025 | [**Paper**](https://www.nature.com/articles/s41524-025-01742-y) · [**Code**](https://github.com/materialsvirtuallab/matgl) |
| - | Mining extreme properties from a large metamaterial database | Nature Communications, 2025 | [**Paper**](https://www.nature.com/articles/s41467-025-64745-9) · [**Code**](https://data.4tu.nl/datasets/03961539-129b-43b6-9c55-cfd3f5d40a8d) |
| **LeMat-GenBench** | A Unified Evaluation Framework for Crystal Generative Models | NeurIPS2025 Workshop AI4Mat | [**Paper**](https://arxiv.org/pdf/2512.04562) · [**Code**](https://github.com/LeMaterial/lemat-genbench) |
| **METRe** | All that structure matches does not glitter | NeurIPS2025 | [**Paper**](https://openreview.net/forum?id=ig9ujp50D4) · [**Code**](https://openreview.net/forum?id=ig9ujp50D4) |
| **MP-ALOE** | MP-ALOE: an r2SCAN dataset for universal machine learning interatomic potentials | npj Computational Materials, 2025 | [**Paper**](https://www.nature.com/articles/s41524-025-01834-9) |
| **LeMat-Bulk** | LeMat-Bulk: Aggregating, and De-Duplicating Quantum Chemistry Materials Databases | ICLR2025 Workshop AI4Mat | [**Paper**](https://openreview.net/forum?id=w0AsJpgwKq) |

### 2024

| Method | Paper | Venue | Links |
| :--- | :--- | :--- | :--- |
| **JARVIS-Leaderboard** | JARVIS-Leaderboard: a large scale benchmark of materials design methods | npj Computational Materials, 2024 | [**Paper**](https://www.nature.com/articles/s41524-024-01259-w) · [**Code**](https://github.com/usnistgov/jarvis_leaderboard) |
| - | Structure-based out-of-distribution (OOD) materials property prediction: a benchmark study | npj Computational Materials, 2024 | [**Paper**](https://www.nature.com/articles/s41524-024-01316-4) · [**Code**](https://github.com/sadmanomee/OOD_Materials_Benchmark) |

### 2023

| Method | Paper | Venue | Links |
| :--- | :--- | :--- | :--- |
| **M² Hub** | M²Hub: Unlocking the Potential of Machine Learning for Materials Discovery | NeurIPS2023 | [**Paper**](https://proceedings.neurips.cc/paper_files/paper/2023/hash/f43380ca3f86cd989f3269583c3c8b55-Abstract-Datasets_and_Benchmarks.html) · [**Code**](https://github.com/yuanqidu/M2Hub) |

### 2020

| Method | Paper | Venue | Links |
| :--- | :--- | :--- | :--- |
| **MatBench** | Benchmarking materials property prediction methods: the Matbench test set and Automatminer reference algorithm | npj Computational Materials, 2020 | [**Paper**](https://www.nature.com/articles/s41524-020-00406-3) · [**Code**](https://github.com/materialsproject/matbench) |

[Back to contents](#contents)

---

## Common Dataset

**23 datasets and resources**

| Dataset | Description | URL |
| :--- | :--- | :--- |
| **Materials Project** | Materials Project encompasses over 120,000 materials, each accompanied by a comprehensive specification of its crystal structure and important physical properties. | [Materials Project](https://next-gen.materialsproject.org/) |
| **JARVIS-DFT** | JARVIS-DFT encompasses data for approximately 40,000 materials and includes around one million calculated properties. | [JARVIS-DFT](https://jarvis.nist.gov/) |
| **OQMD** | OQMD is a repository of thermodynamic and structural properties of inorganic materials, derived from high-throughput DFT calculations. | [OQMD](http://oqmd.org) |
| **Perov-5** | Perov-5 is a specialized dataset of perovskite crystal materials, containing 18,928 different perovskite materials. | [Perov-5](https://github.com/txie-93/cdvae/tree/main/data/perov_5) |
| **Carbon-24** | Carbon-24 is a specialized dataset of carbon materials, containing over 10,000 different carbon structures. | [Carbon-24](https://figshare.com/articles/dataset/Carbon24/22705192) |
| **Crystallography Open Database** | Crystallography Open Database is a crystallography database that specializes in collecting and storing crystal structure information for inorganic compounds, small organic molecules, metal-organic compounds, and minerals. | [Crystallography Open Database](https://www.crystallography.net/) |
| **Raman Open Database** | Raman Open Database is an open database that specializes in collecting and storing Raman spectroscopy data. | [Raman Open Database](https://solsa.crystallography.net/rod/index.php) |
| **Inorganic Crystal Structure Database** | Inorganic Crystal Structure Database is the world's largest database for completely identified inorganic crystal structures. | [Inorganic Crystal Structure Database](https://icsd.products.fiz-karlsruhe.de/en) |
| **Open Catalyst Project** | The goal of Open Catalyst Project is to utilize artificial intelligence to simulate and discover new catalysts for renewable energy storage. | [Open Catalyst Project](https://opencatalystproject.org/) |
| **Python Materials Genomics** | Python Materials Genomics is a robust, open-source Python library for materials analysis, offering a range of modules for handling crystal structures, band structures, phase diagrams, and material properties. | [Python Materials Genomics](https://pymatgen.org/) |
| **Phonon DOS Dataset** | Phonon DOS Dataset contains approximately 1,500 crystalline materials whose phonon DOS is calculated from DFPT. | [Phonon DOS Dataset](https://doi.org/10.6084/m9.figshare.c.3938023) |
| **Carolina Materials Database** | CMD primarily consists of ternary and quaternary materials generated by some AI methods. | [Carolina Materials Database](http://www.carolinamatdb.org/) |
| **Alexandria Database** | Alexandria Database includes a large quantity of hypothetical crystal structures generated by ML methods or other algorithmic methodologies. | [Alexandria Database](https://alexandria.icams.rub.de/) |
| **Materials Project Trajectory Dataset** | MPtrj contains 1,580,395 atomic configurations, corresponding energies, 7,944,833 magnetic moments, 49,295,660 forces, and 14,223,555 stress values. | [Materials Project Trajectory Dataset](https://figshare.com/articles/dataset/Materials_Project_Trjectory_MPtrj_Dataset/23713842?file=41619375) |
| **Quantum MOF** | QMOF is a dataset of over 20K metal-organic frameworks and coordination polymers derived from DFT. | [Quantum MOF](https://github.com/Andrew-S-Rosen/QMOF) |
| **Open Materials 2024** | OMat24 contains over 110 million DFT calculations focused on structural and compositional diversity. | [Open Materials 2024](https://huggingface.co/datasets/fairchem/OMAT24) |
| **SuperCon3D** | SuperCon3D contains 1,578 superconductor materials (includes 83 distinct elements), each with both Tc and crystal structure data. | [SuperCon3D](https://github.com/pincher-chen/SODNet/tree/main/datasets/SuperCon) |
| **Atomly** | The Atomly database provides an extensive collection of material data generated through high-throughput first-principles calculations. This includes 320,000 inorganic crystal structures, 310,000 bandgap and density of states profiles, 12,000 dielectric constant tensors, and 16,000 mechanical tensors. | [Atomly](https://atomly.net) |
| **LeMaterial** | LeMaterial is one of the largest databases. It aggregates and standardizes materials data from foundational sources such as the MP, OQMD, and Alexandria into unified datasets (e.g., LeMat-Bulk and LeMat-Traj) with consistent formats and identifiers to facilitate training and evaluation of ML models for crystalline materials. | [LeMaterial](https://lematerial.org/) |
| **C2DB** | C2DB organises a variety of structural, thermodynamic, elastic, electronic, magnetic, and optical properties of around 1500 two-dimensional materials distributed over more than 30 different crystal structures. [[**Paper**](https://iopscience.iop.org/article/10.1088/2053-1583/aacfc1)] | [C2DB](https://c2db.fysik.dtu.dk/) |
| **MC2D** | The database contains 3,077 candidate 2D materials and provides their crystal structures, electronic properties, binding energies, and information about the corresponding bulk parent structures.  [[**Paper1**](https://www.nature.com/articles/s41565-017-0035-5)]  [[**Paper2**](https://pubs.acs.org/ancac3/article/17/12/11268/313975/Expansion-of-the-Materials-Cloud-2D-Database)] | [MC2D](https://mc2d.materialscloud.org/) |
| **2D-TQCDB** | 2D-TQCDB is a database designed to support the systematic discovery and characterization of 2D topological materials. The database contains 8,872 material entries collected from the C2DB and MC2D databases. Based on topological quantum chemistry and first-principles calculations, it provides detailed information on crystal structures, electronic band structures, crystallographic symmetries, and topological properties.   [[**Paper1**](https://www.science.org/doi/10.1126/science.adu2107)]  [[**Paper2**](https://www.science.org/doi/10.1126/science.adu1550)] | [2D-TQCDB](https://topologicalquantumchemistry.com/topo2d/) |
| **ODAC25** | Open DAC 2025 (ODAC25) dataset comprises nearly 60 million DFT single-point calculations for CO2, H2O, N2 and O2 adsorption in ~15,000 metal–organic frameworks. [[**Paper**](https://www.nature.com/articles/s44286-026-00445-5)] | [ODAC25](https://huggingface.co/facebook/ODAC25) |

[Back to contents](#contents)
