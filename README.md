# 🧠 Alzheimer's Disease — RNA-seq Differential Expression Pipeline

**Author:** Bhavya Sevak — M.S. Biomedical Informatics, Arizona State University  
**Disease:** Alzheimer's Disease vs Healthy Controls  
**Data:** Simulated from published AD transcriptomic signatures (GSE48350, GSE5281, ROSMAP)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/bsevakstark/rnaseq-alzheimers/blob/main/rnaseq_alzheimers_pipeline.ipynb)

---

## Overview

A complete RNA-seq differential expression analysis pipeline identifying transcriptomic signatures of Alzheimer's disease in human brain tissue. The pipeline mirrors real-world pharmaceutical bioinformatics workflows used in drug target discovery and biomarker identification.

---

## Pipeline

```
Count Matrix → QC → Filtering → Normalization (CPM+log2)
    → PCA → DEG Analysis (Wilcoxon + BH correction)
    → Volcano Plot → Heatmap → Pathway Enrichment → Export
```

---

## Key Findings

| Category | Genes | Direction |
|---|---|---|
| Neuroinflammation | GFAP, AIF1, C1QA/B/C, TYROBP | ↑ Upregulated |
| Amyloid pathway | APP, APOE, PSEN1/2, TREM2 | ↑ Upregulated |
| Synaptic proteins | SNAP25, SYP, VAMP2, SYT1 | ↓ Downregulated |
| Neurotrophic factors | BDNF, NGF, NTRK2 | ↓ Downregulated |

**Most enriched pathways:** Neuroinflammation, Microglial Activation, Amyloid Processing  
**Most depleted pathways:** Synaptic Function, Neurotransmission

---

## Outputs

```
rnaseq-alzheimers/
├── rnaseq_alzheimers_pipeline.ipynb  ← Full analysis notebook
├── requirements.txt
├── README.md
├── plots/
│   ├── qc_metrics.png          ← Library size, gene detection, correlation
│   ├── pca.png                 ← PCA + scree plot
│   ├── volcano_plot.png        ← DEG volcano plot with gene labels
│   ├── heatmap_degs.png        ← Clustered heatmap of top 40 DEGs
│   ├── pathway_enrichment.png  ← Pathway bar chart
│   └── ma_plot.png             ← MA plot
└── results/
    ├── deg_results_all.csv          ← All tested genes
    ├── deg_results_significant.csv  ← Significant DEGs only
    └── pathway_enrichment.csv       ← Pathway analysis results
```

---

## Production Pipeline

In a real pharma setting this extends to:

```
Raw FASTQ → FastQC → STAR → featureCounts → DESeq2 → gseapy (MSigDB) → Report
```

| Tool | Purpose |
|---|---|
| FastQC / MultiQC | Read quality control |
| STAR / HISAT2 | Genome alignment |
| featureCounts / Salmon | Gene quantification |
| DESeq2 / PyDESeq2 | Differential expression |
| gseapy / clusterProfiler | Pathway enrichment |

---

## Run Locally

```bash
git clone https://github.com/bsevakstark/rnaseq-alzheimers.git
cd rnaseq-alzheimers
pip install -r requirements.txt
jupyter notebook rnaseq_alzheimers_pipeline.ipynb
```

---

## Skills Demonstrated

`Python` `RNA-seq` `Differential Expression` `Bioinformatics` `scipy` `statsmodels` `PCA` `Volcano Plot` `Pathway Enrichment` `Biomarker Discovery` `pandas` `seaborn`

---

*Part of my portfolio: [bsevakstark.github.io](https://bsevakstark.github.io)*
