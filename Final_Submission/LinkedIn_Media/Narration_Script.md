# Narration Script — CodeAlpha Bioinformatics Internship Explainer Video

## Slide 1: Computational Characterization of Human Hemoglobin Beta (HBB)
Welcome to my CodeAlpha Bioinformatics Internship project presentation. In this project, I conducted an end-to-end computational characterization of Human Hemoglobin Subunit Beta, integrating primary sequence homology, evolutionary multiple sequence alignment, three-dimensional structural validation, and a comparative study of major biological databases.

## Slide 2: NCBI Sequence Retrieval & Homology Search
In Task 1, I retrieved the verified Human Hemoglobin Beta sequence NP_000509.1 from NCBI and executed a BLASTP homology search against the curated Swiss-Prot database. The results confirm strong vertebrate conservation, with 99 to 100 percent identity in primates, 79 to 87 percent identity in other mammals with zero gaps, and clear evolutionary links to human globin paralogs.

## Slide 3: Globin-Family Conservation via MUSCLE v3.8.31
In Task 2, I aligned six vertebrate globin-family proteins from UniProtKB using MUSCLE version 3.8.31. Across the 155-column alignment, 23 amino acid positions remain 100 percent identical across all six sequences, including the proximal and distal histidines and phenylalanine CD1, which are essential for heme binding and oxygen transport.

## Slide 4: AlphaFold DB Model Architecture & Confidence
In Task 3, I retrieved the pre-computed AlphaFold structure for Human Hemoglobin Beta, AF-P68871-F1, and analyzed its three-dimensional architecture. The model exhibits a mean pLDDT confidence score of 97.18, with 143 of 147 residues above 90, clearly resolving the eight-helix globin fold and key heme-pocket histidines.

## Slide 5: AlphaFold vs. X-Ray Crystal Structure (PDB 1HHO)
To validate the AlphaFold prediction, I superimposed it onto the experimental 2.1-angstrom X-ray crystal structure 1HHO Chain B. Accounting for N-terminal methionine cleavage, the two structures align with a sub-angstrom C-alpha RMSD of 0.716 angstroms across 146 residues, demonstrating remarkable structural fidelity.

## Slide 6: Comparative Study of NCBI, UniProt, and PDB
In Task 4, I authored a comparative study of NCBI, UniProt, and the Protein Data Bank. Rather than competing, these three infrastructures form a coupled ecosystem: NCBI powers sequence archiving and BLAST, UniProt delivers gold-standard functional curation, and PDB anchors biology in three-dimensional space.

## Slide 7: Reproducible Computational Biology Workflow
Across all four tasks, I built a reproducible Python pipeline combining NCBI BLAST+, MUSCLE, Biopython, Matplotlib, and ReportLab. Thank you to CodeAlpha for this hands-on bioinformatics internship experience. All reports, datasets, and scripts are available in my project repository.
