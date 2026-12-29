# 🐯 PantheraRescue — Tiger Conservation Genomics & CDV Drug Repurposing

Interactive web workbench for the **RV College of Engineering** Biotechnology PBL project:
> *Structural Bioinformatics Pipeline for Tiger Conservation Genomics and Drug Repurposing Against Canine Distemper Virus Hemagglutinin*

**Authors:** Rajarajeshwari V (1RV24BT047) & Reshmi M (1RV24BT048)  
**Guide:** Dr. S. Narendra Kumar  
**Department:** Department of Biotechnology, RV College of Engineering, Bengaluru (ACY 2026–27)

## 🌐 Live Demo
Once GitHub Pages is enabled, your site will be live at:  
`https://<your-username>.github.io/pantherarescue-rvce/`

## ✨ What's Inside
1. **Part A — Conservation Genomics (`Bengal Tiger`):** Trimmomatic retention (`93.95%`), variant calling (`142,850` SNPs), and PLINK `--homozyg` Runs of Homozygosity (`342` segments, `218.45 Mb`, $F_{ROH} = 0.089$).
2. **Part B — CDV Hemagglutinin Target (`AF378738.1` / `Q03411`):** BLASTp conservation (`98.7%`), SWISS-MODEL (`7KMS.1.A`, GMQE `0.74`), PROCHECK validation (`89.5%` most favoured), and CASTp/fpocket Pocket 1 (`1,648.3 Å³`, drug score `0.884`).
3. **Drug Repurposing & Docking Lab:** SwissADME profile and AutoDock Vina v1.2.0 ranked poses for **Ribavirin** (`-8.7 kcal/mol`), plus queued SDF ligands (**Favipiravir**, **Remdesivir**).
4. **Interactive Tiger Genome Explorer (5 Examples):** Compare inbreeding ($F_{ROH}$), CDV status, and conservation actions across 5 tiger entries.
5. **Query-to-Flowchart Generator:** Copy any of the 3 genome examples into the query box to pop up a step-by-step execution flowchart showing *what was done* and *what result was obtained*.

## 🚀 Run Locally
No installation or server required — just open `index.html` in any web browser.
