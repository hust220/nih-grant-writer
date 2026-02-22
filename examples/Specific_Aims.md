# SPECIFIC AIMS

Ribonucleic acid (RNA) molecules have emerged as versatile tools in modern biotechnology and therapeutics, including mRNA vaccines, RNAi therapeutics, CRISPR guide RNAs, and RNA diagnostics. However, the rational design of functional RNA sequences remains challenging due to complex sequence-structure-function relationships and the vast design space. Current approaches are fragmented and modality-specific, lacking a unified framework for universal RNA design. This creates a critical barrier to advancing RNA therapeutics and limiting basic research capabilities.

The long-term goal of this project is to develop a comprehensive deep learning framework for universal RNA sequence design that can be applied across diverse RNA modalities. Our central hypothesis is that a transformer-based generative model with structure-aware attention, combined with multi-modal optimization, can effectively design functional RNA sequences for multiple applications including siRNA, mRNA, aptamers, and gRNA. We propose to test this hypothesis through the following three specific aims.

**Aim 1. Develop a deep generative model for universal RNA sequence design.**
We will build a transformer-based generative model that learns underlying sequence patterns from large RNA sequence databases, incorporating structure-aware attention mechanisms and nucleotide-specific positional encodings to establish the core algorithmic foundation for universal RNA design.

**Aim 2. Develop a multi-modal optimization framework for structure-function guided design.**
We will develop a multi-task learning framework that jointly optimizes for sequence design and structural/functional constraints, enabling conditional generation of RNA sequences with specified properties for diverse applications.

**Aim 3. Validate the framework and establish an open-source platform for the research community.**
We will validate designed RNA sequences through computational benchmarks and experimental validation, leveraging collaborations with Dr. Philip Bevilacqua (Penn State) for SHAPE-seq and Dr. Qi Zhang (UNC) for NMR structure validation, while developing a user-friendly software platform and web server.

The successful completion of this project will provide a transformative tool for RNA design that accelerates research in RNA biology, therapeutics, and biotechnology. Even partial success will yield valuable resources including benchmark datasets, validated design protocols, and an open-source platform for the community.
