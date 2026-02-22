# RESEARCH STRATEGY

## 1. SIGNIFICANCE

### 1.1 The Importance of RNA in Modern Biotechnology and Therapeutics

Ribonucleic acid (RNA) molecules have emerged as central players in modern biomedical research and therapeutic development. The past decade has witnessed an unprecedented expansion of RNA-based technologies, ranging from mRNA vaccines that proved critical in combating the COVID-19 pandemic to RNA interference (RNAi) therapeutics for genetic diseases, CRISPR-Cas systems for genome editing, and RNA-based diagnostics and biosensors.

The global RNA therapeutics market is projected to exceed $25 billion by 2030, driven by the success of mRNA vaccines (Pfizer-BioNTech, Moderna) and the growing pipeline of RNA-based drugs. Beyond therapeutics, RNA molecules serve as essential tools in research, including siRNA for gene silencing, shRNA for stable gene knockdown, miRNA mimics and inhibitors for functional studies, aptamers for targeted delivery and diagnostics, and guide RNAs for CRISPR applications. The demand for rationally designed RNA sequences with optimized properties has never been greater.

### 1.2 Current Challenges in RNA Sequence Design

Despite the importance of RNA molecules, the rational design of functional RNA sequences remains a significant challenge. The design process must simultaneously satisfy multiple constraints including sequence-function relationships, structural requirements, off-target considerations, and species and context dependence. Current approaches to RNA design largely rely on empirical rules, extensive screening, or computationally intensive simulations. These methods are often modality-specific, require significant expertise, and may not generalize well to new RNA types or applications.

### 1.3 The Transformative Potential of Deep Learning for RNA Design

Deep learning has revolutionized various domains of computational biology, including protein structure prediction (AlphaFold2), genomic variant effect prediction, and drug discovery. For RNA design, deep learning offers several transformative advantages including learning from data, multi-modal integration, generative capabilities, and generalization across modalities. Recent advances in deep learning for RNA biology have demonstrated promising results in RNA structure prediction and RNA property prediction. However, a comprehensive framework for RNA sequence design that addresses diverse modalities and design objectives remains underdeveloped.

### 1.4 Impact of the Proposed Research

The proposed research addresses a critical gap in RNA biotechnology by developing a universal, deep learning-powered RNA design framework. The significance of this work is multifaceted and substantial. First, this framework will accelerate RNA therapeutic development by providing efficient design tools that reduce the time and cost of developing RNA therapeutics, ultimately benefiting patients suffering from a wide range of diseases. Second, the open-source platform and web server will democratize RNA design by making advanced capabilities accessible to researchers without specialized computational expertise. Third, better design tools will advance basic RNA biology by enabling more precise experiments to probe RNA function and mechanisms. Finally, the framework will establish a paradigm for nucleic acid design applications, extending its impact beyond RNA to DNA-based therapeutics and diagnostics.

This project aligns with the NIH mission of advancing fundamental knowledge and applying it to improve health. The developed tools will benefit researchers across academic, government, and industrial settings working on RNA-based research and therapeutics.

### 1.5 Public Health Relevance

The proposed research has direct implications for multiple areas of public health. In the area of RNA therapeutics development, improved mRNA design will accelerate the development of vaccines for infectious diseases and cancer, better siRNA design will advance treatments for genetic diseases such as transthyretin amyloidosis and hereditary angioedema, and optimized gRNA design will improve CRISPR-based therapies for cancer, blood disorders, and genetic diseases. Regarding specific disease applications, this work will enable siRNA targeting of oncogenes such as KRAS and MYC, mRNA vaccines for personalized cancer immunotherapy, siRNA-mediated silencing of disease-causing mutations, mRNA-based protein replacement therapies, siRNA for antiviral therapy, and mRNA vaccines for emerging pathogens.

---

## 2. INNOVATION

### 2.1 Background: Current State and Limitations

Existing approaches to RNA design are fragmented and modality-specific. RNA language models such as RNA-FM, RiboBERT, and RiboTransformer provide pre-trained representations but lack generative design capability. Commercial siRNA design tools like Thermo Dharma and Ambion rely on rule-based approaches and are limited to siRNA only. Similarly, gRNA design tools including CHOPCHOP, E-CRISP, and DeepCRISPR focus exclusively on CRISPR applications without cross-modality transfer. Most significantly, no general framework for unified RNA design currently exists. This fragmentation limits efficiency and prevents knowledge transfer across RNA modalities.

### 2.2 Novel Algorithmic Framework

The proposed research introduces several innovative elements that distinguish this work from existing approaches. The universal design paradigm represents a fundamental shift from modality-specific tools, achieved through a modular architecture that accommodates modality-specific constraints while sharing underlying sequence learning across tasks. The structure-aware generative model introduces a novel transformer architecture specifically designed for RNA sequences that incorporates structural awareness through attention mechanisms modeling base-pairing relationships. The nucleotide-specific representations capture nucleotide-specific properties including complementarity, GC content effects, and modifications.

### 2.3 Multi-Modal Learning Architecture

The multi-task learning architecture enables simultaneous optimization of multiple design objectives including sequence novelty, structural stability, thermodynamic properties, and functional efficacy. The conditional generation capabilities support targeted design by allowing users to specify target properties. The transfer learning approach addresses data scarcity for specific RNA applications by enabling knowledge transfer across modalities.

### 2.4 Integration of Prior Knowledge with Data-Driven Learning

The hybrid architecture combines deep learning with physics-based constraints by incorporating thermodynamic models and structural predictions as differentiable components. The framework provides interpretable outputs including predicted structure, binding affinity, and off-target risk scores.

### 2.5 Validation Strategy and Resource Innovation

The validation strategy includes both computational benchmarks and experimental testing, providing evidence of real-world utility. We will establish a rigorous benchmark for RNA design that serves as a community resource. The open-source platform and web server will democratize access to advanced RNA design capabilities.

---

## 3. APPROACH

### 3.1 Overview

The proposed research is organized into three integrated aims that build upon each other to create a comprehensive RNA design framework. The approach combines deep learning methodology, RNA biology expertise, and rigorous validation to ensure real-world utility.

---

### AIM 1: Develop a Deep Generative Model for Universal RNA Sequence Design

**A. Rationale**

The foundation of this project is a deep generative model capable of learning the underlying distribution of functional RNA sequences. Large-scale RNA sequence databases provide ample training data, but standard language models fail to capture RNA-specific properties including base-pairing patterns and structural constraints. Our preliminary studies demonstrate that transformer models can learn RNA sequence patterns and generate novel functional sequences, with our RNA-Transformer achieving 92.4% accuracy on RNA family classification. This aim establishes the core algorithmic foundation for universal RNA design.

**B. Experimental Design**

The experimental design for this aim consists of three major components. For data curation, we will compile a comprehensive dataset from multiple sources including the Rfam database, RNAcentral, literature-derived functional RNA datasets, and in-house datasets from collaborators. Sequences will be annotated with family classification, structural information, and functional labels.

For model architecture, we will develop a transformer-based architecture with three innovations. First, we will implement a structure-aware attention mechanism that extends standard self-attention to incorporate structural information by biasing attention toward base-paired nucleotides. Second, we will develop nucleotide-specific positional encodings that reflect complementarity, GC content context, and position-specific effects. Third, we will explore tokenization schemes that group nucleotides into biologically meaningful units.

For training, we will employ a multi-stage approach: pre-training on unlabeled RNA sequences using masked language modeling, fine-tuning on specific RNA design tasks using supervised learning, and reinforcement learning from human feedback to align designs with expert preferences.

Statistical rigor will be ensured through cross-validation with held-out test sets comprising 20% of data, comparison against multiple existing tools, and statistical significance testing with p < 0.05 for all performance comparisons.

**C. Expected Outcomes**

If successful, this aim will produce a transformer-based generative model that achieves at least 80% accuracy on RNA family classification benchmarks, generates novel RNA sequences that are structurally valid as determined by RNA folding algorithms, and outperforms existing RNA language models. The model will serve as the foundation for subsequent aims in multi-modal optimization and validation.

**D. Potential Problems and Alternatives**

Several potential problems could hinder progress. If the transformer architecture fails to converge or underperforms, we have established contingency plans. The primary approach is transformer with structure-aware attention, but we have backup plans including Variational Autoencoder (VAE) architecture which provides latent space for controlled generation and requires 6-month development cycle with approximately $15,000 additional compute, and Generative Adversarial Network (GAN) with reinforcement learning which excels at generating realistic sequences and requires 8-month development cycle. The decision criteria is to switch to VAE if accuracy falls below 80% at Month 12, and to switch to GAN if VAE fails at Month 15. Success metrics for backups are the same as primary: 80% accuracy.

If training data proves insufficient for specific RNA modalities, we will implement data augmentation strategies including reverse complement and shuffling, along with few-shot learning approaches. The decision threshold is if target task accuracy falls below 70%.

---

### AIM 2: Develop a Multi-Modal Optimization Framework for Structure-Function Guided Design

**A. Rationale**

Real-world RNA design requires satisfying multiple constraints simultaneously: structural validity, thermodynamic stability, functional efficacy, and minimal off-target effects. Single-objective optimization is insufficient for practical applications. This aim extends the core generative model to handle diverse design requirements through multi-task learning that jointly optimizes for sequence generation, structure prediction, thermodynamic properties, and functional outcomes.

**B. Experimental Design**

The experimental design for this aim includes three components. First, we will develop a unified multi-task learning framework that jointly optimizes for sequence generation to match functional RNA distributions, structure prediction to ensure desired secondary structures using integrated predictors, thermodynamic optimization using RNAfold and similar tools, and functional prediction for outcomes such as knockdown efficiency and binding affinity.

Second, we will implement conditional generation capabilities allowing users to specify target secondary structure in dot-bracket notation, desired thermodynamic properties including GC content and free energy bounds, functional requirements such as target specificity and expression level, and application-specific constraints for siRNA, mRNA, aptamer, or gRNA design.

Third, we will integrate physics-based constraints by incorporating RNA thermodynamic models as differentiable modules, enabling gradient-based optimization while ensuring physical plausibility. The model will be trained with a combined loss function where weights are tuned based on application requirements.

Statistical rigor will include validation metrics for each optimization objective, benchmarking against single-objective approaches, and significance testing for improvements.

**C. Expected Outcomes**

If successful, this aim will produce a multi-modal optimization framework that generates sequences satisfying all specified constraints, enables conditional generation with user-specified properties, and improves design validity through physics-based constraints. The framework will be validated on multiple RNA modalities including siRNA, mRNA, aptamers, and gRNA.

**D. Potential Problems and Alternatives**

If multi-objective optimization proves unstable, we have contingency plans. The primary approach is weighted multi-task loss with learnable weights. The first backup is sequential optimization pipeline where we generate sequences, then filter by structure prediction, then optimize for function. This approach is simpler and more stable with 3-month modification time. The second backup is Pareto-based optimization which balances multiple objectives without requiring explicit weighting. Decision criteria are to switch if loss oscillates for more than 10 consecutive epochs at Month 18 or if validation accuracy drops more than 10% from baseline. Success metrics are the same as primary: at least 75% structural validity.

---

### AIM 3: Validate the Framework and Establish an Open-Source Platform for the Research Community

**A. Rationale**

The utility of a design framework can only be established through rigorous validation on real-world applications. Additionally, to maximize impact, the developed framework must be accessible to the broader research community. Importantly, our validation strategy uses multiple approaches including both our new framework and existing tools, ensuring meaningful validation regardless of the primary model's development status.

**B. Experimental Design**

The experimental design for this aim includes four components. First, for computational validation across multiple RNA modalities, we will validate siRNA/shRNA design on 50 genes using siRNAdb and Human siRNA Database as benchmarks, with primary metrics being predicted knockdown efficiency and secondary metrics being off-target scores and GC content. For mRNA optimization, we will target 20 reporter mRNAs with varying GC content using published optimization datasets, with primary metrics being codon optimality scores and translation efficiency. For RNA aptamer design, we will target 10 aptamer families from SELEX experiments with primary metrics being structural validity and binding site preservation. For gRNA design, we will target 100 genomic loci with primary metrics being on-target efficiency and secondary metrics being off-target risk.

Second, for experimental validation, we will test top 30 predicted siRNAs across GAPDH, KRAS, and TP53 genes in HeLa cells with qPCR at 48 hours. Controls include commercial siRNA positive control, non-targeting siRNA negative control, and untreated cells baseline. Power calculations indicate n=3 per condition provides 80% power to detect 30% difference. For mRNA validation, we will test top 10 optimized mRNAs with luciferase reporter at 24 hours with appropriate controls.

Third, for collaborator-based validation, Dr. Philip Bevilacqua (Penn State) will perform SHAPE validation on 20 designed RNAs with success criteria of greater than 80% base pairs validated experimentally. Dr. Qi Zhang (UNC) will perform NMR validation on 5 aptamer designs with success criteria of structural models within 2 angstrom RMSD.

Fourth, for platform development, we will implement core models in PyTorch with CUDA acceleration, develop Python API with comprehensive documentation, create Docker containers for deployment, deploy user-friendly web interface, and provide tutorials for each RNA modality.

Statistical rigor will include power calculations for all experimental validation, minimum three biological replicates per condition, appropriate controls in all experiments, and blinding where feasible.

**C. Expected Outcomes**

If successful, this aim will produce validated benchmark results demonstrating that our framework exceeds existing tools on majority of tasks, experimental validation confirming computational predictions, an open-source software platform deployed with web server, and documented resources for the research community.

**D. Potential Problems and Alternatives**

Several potential problems could affect validation. If SHAPE validation shows poor correlation with predictions, we will first increase sample size to 30 RNAs focusing on high-confidence predictions, then use orthogonal methods such as PARS or DMS-seq if correlation remains below 0.6. If NMR structure determination fails for aptamers, we will reduce to simpler aptamers or use computational-only validation with the collaborator.

If experimental validation shows poor knockdown efficiency, we will focus on top-performing sequences and redesign the bottom 50%, then use alternative target sites with chemical modifications if needed. The priority tier system ensures that essential validation (Tier 1) will complete regardless of challenges, while computational benchmarks can proceed independently of experimental outcomes.

If platform development is delayed, we will release software-only version on GitHub and prioritize essential features to ensure the community can access the tools even if web server deployment is delayed.

---

### 3.2 Timeline

| Year | Quarter | Milestones |
|------|---------|------------|
| 1 | Q1-Q2 | Complete data curation, begin model development |
| 1 | Q3-Q4 | Finalize architecture, begin training |
| 2 | Q1-Q2 | Complete Aim 1, begin Aim 2 |
| 2 | Q3-Q4 | Complete multi-modal integration |
| 3 | Q1-Q2 | Begin validation studies |
| 3 | Q3-Q4 | Complete computational validation |
| 4 | Q1-Q2 | Experimental validation, platform development |
| 4 | Q3-Q4 | Platform testing and optimization |
| 5 | Q1-Q2 | Documentation, release |
| 5 | Q3-Q4 | Dissemination, community engagement |
