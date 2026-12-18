# CodeAlpha Bioinformatics Internship — Completion Checklist

## Stage 1: Inspect Existing Files & Workspace
- [x] Inspected workspace (`/Users/vikramaditya/.gemini/antigravity/scratch`); no prior Task 1 files were present.
- [x] Created structured `CodeAlpha_Bioinformatics_Internship/` directory hierarchy.

## Stage 2: Task 1 — DNA/Protein Sequence Analysis
- [x] Retrieved verified Human Hemoglobin Beta (`NP_000509.1`, 147 aa) in FASTA and GenPept formats.
- [x] Executed NCBI BLASTP (`2.17.0+` against official `swissprot` database).
- [x] Extracted top 15 homologous hits with Accession, Organism, Query Coverage, % Identity, E-value, Bit Score, Alignment Length, and Gaps into `NP_000509.1_hit_table.csv` and `NP_000509.1_pairwise_alignments.txt`.
- [x] Generated data-driven homology & alignment figures (`BLASTP_Homologs_Chart.png`, `NCBI_FASTA_and_BLAST_Alignment.png`).
- [x] Built `Task1_Report.pdf` (2 pages).

## Stage 3: Task 2 — Multiple Sequence Alignment
- [x] Retrieved 6 curated globin-family sequences from UniProtKB (`P68871`, `P02088`, `P02070`, `P02112`, `P69905`, `P02144`).
- [x] Performed MSA using MUSCLE v3.8.31 (`globin_muscle_alignment.clw`, `.fasta`, `.dnd`, `globin_percent_identity_matrix.txt`).
- [x] Identified 23 fully identical (`*`), 29 strongly conserved (`:`), and 17 weakly conserved (`.`) positions across 155 alignment columns, including invariant `His F8`, `His E7`, and `Phe CD1`.
- [x] Generated `MSA_Identity_Heatmap.png` and `MSA_Alignment_Output.png`.
- [x] Built `Task2_Report.pdf` (3 pages).

## Stage 4: Task 3 — Protein Structure Prediction
- [x] Retrieved AlphaFold DB model `AF-P68871-F1` (`.pdb` & `.cif`) and experimental X-ray crystal structure `1HHO` (`.pdb`).
- [x] Computed per-residue pLDDT confidence (mean = 97.18; 143/147 residues ≥ 90) and Cα superposition RMSD (**0.716 Å** across 146 aligned residues vs. `1HHO` Chain B).
- [x] Clearly distinguished pre-computed AlphaFold DB prediction from experimental X-ray structure.
- [x] Generated `HBB_AlphaFold_3D_pLDDT.png`, `HBB_AlphaFold_vs_1HHO_Superposition.png`, and `HBB_pLDDT_and_Helix_Profile.png`.
- [x] Built `Task3_Report.pdf` (4 pages).

## Stage 5: Task 4 — Bioinformatics Mini-Project
- [x] Researched and authored 5-page comparative study of **NCBI, UniProt, and PDB**.
- [x] Generated `Database_Ecosystem_Architecture.png` and `Database_Capability_Comparison.png`.
- [x] Documented authentic NAR references and working URLs in `References/references.txt`.
- [x] Built `Task4_Report.pdf` (5 pages).

## Stage 6: Final Documentation & Organization
- [x] Created `README.md`, `requirements.txt`, `.gitignore`.
- [x] Compiled `Final_Submission/Final_Project_Report.pdf` (15 pages).
- [x] Verified all PDFs are readable and non-empty.

## Stage 7: GitHub & Google Drive
- [x] Initialized local Git repository and committed all deliverables cleanly (excluding `.venv/` via `.gitignore`).
- [x] Created complete ZIP archive `CodeAlpha_Bioinformatics_Internship.zip` for Google Drive upload.
- [ ] Remote GitHub push & Google Drive upload (see `FINAL_SUMMARY.md` for exact authentication/upload status).
