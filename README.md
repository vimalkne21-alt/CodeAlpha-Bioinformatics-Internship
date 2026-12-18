# CodeAlpha Bioinformatics Internship — Complete Project

## Overview
This repository contains the complete, reproducible computational biology and bioinformatics deliverables for the **CodeAlpha Bioinformatics Internship**. All four core tasks—spanning sequence homology analysis, multiple sequence alignment (MSA), 3D protein structure prediction & validation, and a comparative biological database mini-project—were executed end-to-end using authentic public biological datasets (NCBI, UniProtKB, AlphaFold DB, and RCSB PDB) and programmatic Python/bioinformatics pipelines.

## Project Objectives
1. **Sequence Analysis & Homology Search (Task 1):** Retrieve Human Hemoglobin Subunit Beta (`NP_000509.1`), validate FASTA/GenPept records, perform NCBI BLASTP homology search, and analyze conservation and biological relevance.
2. **Multiple Sequence Alignment (Task 2):** Align six curated vertebrate globin-family proteins using MUSCLE v3.8.31 to identify invariant catalytic residues, conserved motifs, and evolutionary divergence.
3. **3D Protein Structure Prediction & Validation (Task 3):** Retrieve the AlphaFold DB structure for Human HBB (`AF-P68871-F1`), analyze per-residue pLDDT confidence and 8-helix globin architecture, and validate against the experimental 2.1 Å X-ray crystal structure (`1HHO`, Chain B).
4. **Bioinformatics Mini-Project (Task 4):** Conduct a 5-page comparative study of **NCBI, UniProt, and PDB** covering curation models, identifier interoperability, programmatic APIs, applications, and limitations.

## Tools & Technologies
- **Databases & Web Services:** NCBI Entrez / Protein / BLASTP, UniProtKB (Swiss-Prot), AlphaFold Protein Structure Database, RCSB Protein Data Bank (PDB).
- **Bioinformatics Software:** MUSCLE v3.8.31, Biopython (`Bio.Entrez`, `Bio.SeqIO`, `Bio.Blast`, `Bio.AlignIO`, `Bio.PDB`).
- **Visualization & Reporting:** Python 3.12, Matplotlib, Seaborn, NumPy, Pandas, ReportLab, PyPDF.

## Key Scientific Findings
- **Task 1 (NCBI BLASTP):** Human HBB (`NP_000509.1`, 147 aa) shows 99–100% identity across primate orthologs and ~79–87% identity across non-primate mammalian β-globins with 100% query coverage and zero gaps.
- **Task 2 (MUSCLE v3.8.31 MSA):** Across 6 vertebrate globins (`P68871`, `P02088`, `P02070`, `P02112`, `P69905`, `P02144`), the 155-column alignment reveals **23 fully identical positions (`*`)**, **29 strongly conserved positions (`:`)**, and **17 weakly conserved positions (`.`)**, including invariant proximal (`His F8`) and distal (`His E7`) histidines and `Phe CD1`.
- **Task 3 (AlphaFold DB vs. 1HHO):** `AF-P68871-F1` achieves a mean pLDDT of **97.18** (143/147 residues ≥ 90) and superimposes onto experimental X-ray structure `1HHO` Chain B with a Cα RMSD of **0.716 Å** across 146 aligned residues.
- **Task 4 (Database Comparative Study):** Demonstrates how `NP_000509.1` ↔ `P68871` ↔ `1HHO` / `AF-P68871-F1` cross-referencing resolves numbering offsets (e.g., initiator Met1 cleavage in mature HbS `Glu6` vs. precursor `Glu7`).

## Repository Structure
```text
CodeAlpha_Bioinformatics_Internship/
├── README.md
├── requirements.txt
├── .gitignore
├── Task_1_Sequence_Analysis/
│   ├── FASTA/
│   ├── BLAST_Results/
│   ├── Alignment/
│   ├── Screenshots/
│   └── Task1_Report.pdf
├── Task_2_Multiple_Sequence_Alignment/
│   ├── FASTA/
│   ├── MSA_Results/
│   ├── Screenshots/
│   └── Task2_Report.pdf
├── Task_3_Protein_Structure/
│   ├── Structure_Files/
│   ├── Structure_Images/
│   └── Task3_Report.pdf
├── Task_4_Mini_Project/
│   ├── References/
│   ├── Figures/
│   └── Task4_Report.pdf
└── Final_Submission/
    ├── Final_Project_Report.pdf
    └── Completion_Checklist.md
```

## References
1. Sayers EW, et al. (2024). Database resources of the National Center for Biotechnology Information. *Nucleic Acids Research*, 52(D1): D33–D43.
2. The UniProt Consortium (2023). UniProt: the Universal Protein Knowledgebase in 2023. *Nucleic Acids Research*, 51(D1): D523–D531.
3. Burley SK, et al. (2023). RCSB Protein Data Bank (RCSB.org). *Nucleic Acids Research*, 51(D1): D488–D508.
4. Varadi M, et al. (2024). AlphaFold Protein Structure Database in 2024. *Nucleic Acids Research*, 52(D1): D368–D375.
5. Edgar RC. (2004). MUSCLE: multiple sequence alignment with high accuracy and high throughput. *Nucleic Acids Research*, 32(5): 1792–1797.
6. Shaanan B. (1983). Structure of human oxyhaemoglobin at 2.1 Å resolution. *Journal of Molecular Biology*, 171(1): 31–59. (PDB: `1HHO`).
