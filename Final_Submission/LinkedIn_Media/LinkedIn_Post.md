# LinkedIn Project Announcement Post

**Attachment:** `Final_Submission/LinkedIn_Media/CodeAlpha_Bioinformatics_Explainer.mp4`  
**Thumbnail (optional):** `Final_Submission/LinkedIn_Media/CodeAlpha_Video_Thumbnail.png`

---

🧬 Excited to share my completed **Bioinformatics Internship Project** with **@CodeAlpha**!

Over the course of this internship, I built an end-to-end, reproducible computational biology pipeline characterizing **Human Hemoglobin Subunit Beta (HBB)**—bridging primary sequence homology, evolutionary conservation, 3D structural validation, and biological database architecture:

🔹 **Task 1 — Sequence Analysis & NCBI BLASTP:**
Retrieved Human HBB (`NP_000509.1`, 147 aa) from NCBI and ran BLASTP (`2.17.0+`) against the curated `swissprot` database, confirming 99–100% identity across primate orthologs, 79–87% identity across non-primate mammalian β-globins (0 gaps), and evolutionary links to human globin paralogs (`HBD`, `HBG1/2`, `HBA1`).

🔹 **Task 2 — Multiple Sequence Alignment (MSA):**
Aligned 6 vertebrate globin-family proteins from UniProtKB (`P68871`, `P02088`, `P02070`, `P02112`, `P69905`, `P02144`) using **MUSCLE v3.8.31**. Across 155 alignment columns, 23 residues are 100% invariant (`*`), preserving the essential proximal (`His F8`), distal (`His E7`), and `Phe CD1` heme-pocket residues.

🔹 **Task 3 — 3D Protein Structure Prediction & Validation:**
Analyzed the AlphaFold DB structure `AF-P68871-F1` (mean pLDDT = **97.18**; 143/147 residues ≥ 90) and superimposed it onto the experimental 2.1 Å X-ray crystal structure `1HHO` (Chain B), achieving a sub-angstrom **Cα RMSD of 0.716 Å** across 146 aligned residues.

🔹 **Task 4 — Bioinformatics Mini-Project:**
Authored a 5-page comparative study of **NCBI, UniProt, and PDB**, examining their curation models, REST APIs, and cross-database identifier interoperability (`NP_000509.1` ↔ `P68871` ↔ `1HHO`).

🛠️ **Tools & Stack:** NCBI Entrez & BLAST+, UniProtKB, AlphaFold DB, RCSB PDB, MUSCLE v3.8.31, Python 3.12, Biopython, Matplotlib, Seaborn, ReportLab.

🔗 **GitHub Repository:** `<PASTE_YOUR_GITHUB_REPO_URL_HERE>`

Thank you to **@CodeAlpha** for the structured learning experience and hands-on computational biology challenges!

#CodeAlpha #Bioinformatics #ComputationalBiology #Biopython #AlphaFold #NCBI #UniProt #RCSBPDB #ProteinStructure #SequenceAnalysis #DataScience
