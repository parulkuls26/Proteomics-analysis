**Phosphoproteomic Analysis of LSD1 Inhibitor Pre-treatment Effects on Trametinib Response**

Overview

This project investigates how pre-treatment with an LSD1 inhibitor (GSK2879552) modulates the phosphoproteomic response to the MEK inhibitor trametinib. Using quantitative phosphoproteomics and kinase-substrate enrichment analysis (KSEA), we compare cellular responses between LSD1i-primed and control conditions to understand potential drug combination effects.
Background
Drug Mechanisms
GSK2879552 (LSD1 Inhibitor)

Orally active, selective, and irreversible inhibitor of lysine-specific demethylase 1 (LSD1/KDM1A)
Potential antineoplastic activity through epigenetic regulation

Trametinib (MEK Inhibitor)

Targets and inhibits MEK1 and MEK2 (MAP Kinase Kinase 1 & 2)
Blocks the RAS/RAF/MEK/ERK signaling pathway
Particularly effective in cancers with BRAF mutations (e.g., BRAF V600E/K)

Experimental Design
Dataset 1:

Pre-treatment (5 days): LSD1 inhibitor (GSK2879552)
Acute Treatment: Trametinib

Dataset 2:

Pre-treatment (5 days): Vehicle (DMSO)
Acute Treatment: Trametinib

Key Findings
Phosphosite-Level Changes
Dataset 1 (LSD1i + Trametinib):

Decreased phosphosites (FDR < 0.05): 78
Increased phosphosites (FDR < 0.05): 4

Dataset 2 (DMSO + Trametinib):

Decreased phosphosites (FDR < 0.05): 288
Increased phosphosites (FDR < 0.05): 48

Top Decreased Phosphorylation Sites
Dataset 1 (LSD1i pre-treatment):

ETV3 (S132)
MAPK3 (T207/Y204)
MAPK3 (Y204)
MAPK3 (T202)
MAPK1 (T185)
RAB3GAP1 (T542)
MAPK1 (Y187)
DUSP6 (S351)
ERF (T526)
NCAPD2 (S1330/T1331)

Dataset 2 (DMSO control):

ETV3 (S132)
MAPK1 (T185)
MAPK1 (Y187)
MAPK3 (T202)
MAPK3 (T207/Y204)
MAPK3 (Y204)
DNM1 (S774/S778)
BRAF (S750)
ARHGEF18 (T1157)
PTPN7 (S63)

Top Increased Phosphorylation Sites
Dataset 1: Only 4 sites passed FDR < 0.05 threshold:

LSP1 (T184)
OSTF1 (S213)
NASP (T700)
SLC12A2 (T75)

Dataset 2:

TBC1D10B (R648/S656/S661)
PPP1R2 (S72)
SON (S910)
ELL2 (S517)
KIAA1462 (T693)
SYNE1 (T8362)
KRT8 (Y25)
KRT8 (S24)
JUND (M263/S251)
BOD1L1 (S1280)

Kinase Activity Changes (KSEA)
Kinases with Decreased Activity:
Dataset 1:

MAP2K1 (MEK1)
MAPK1 (ERK2)
MAPK3 (ERK1)
PDGFRB
PLK1
TNK2 (ACK1)
PHKG2

Dataset 2:

PRKCI
LATS1
MAP2K1
MAP3K3
ERN1
MAP4K5
RPS6KA2
ARAF

Kinases with Increased Activity:
Dataset 1 (10 kinases):

IRAK1, CIT, TAOK3, CAMKK2, MAST1, CDK2, CSNK1E, ERN1, ARAF, YES1

Dataset 2 (3 kinases):

PIK3CA, CDK9, CDK2

Biological Interpretation
Trametinib Mechanism Validation
Both datasets confirm effective MEK-ERK pathway inhibition:

Strong suppression of ERK1/2 activation loop phosphorylation (MAPK3 Y204/T207, MAPK1 T185/Y187)
Reduced phosphorylation of downstream transcription factors (ETV3, ERF)
Decreased DUSP6 phosphorylation (ERK-regulated phosphatase)

LSD1i Pre-treatment Effect
LSD1 inhibitor pre-treatment dampens the phosphoproteomic response to trametinib:

Fewer phosphosites affected (82 vs 336 total significant changes)
Reduced compensatory signaling (4 vs 48 increased sites)
Fewer kinases with altered activity

This suggests LSD1 inhibition modifies the cellular signaling context, potentially blunting both the primary inhibitory effects and secondary compensatory responses to MEK-ERK pathway blockade.
Repository Contents

README.md - This file
analysis.Rmd - Complete R Markdown analysis, 
https://parulkuls26.github.io/Proteomics-analysis/Proteomics1.html

figures/

volcano_plots/ - Phosphosite differential analysis
ksea_plots/ - Kinase activity analysis
boxplots/ - Distribution comparisons


tables/

phosphosite_changes/ - Detailed phosphosite statistics
ksea_results/ - Kinase enrichment scores



Methods
QC and Normalization

limma: Used for quality control and normalization of both Dataset 1 and Dataset 2

Statistical Analysis

Differential phosphorylation: limma with FDR correction (< 0.05 threshold)
Direction filtering: Only positive differences retained for "increased" classification
KSEA: Kinase-Substrate Enrichment Analysis with z-score and p-value thresholds

Visualization

Volcano plots for phosphosite changes
KSEA activity plots for kinase-level inference
Box plots for distribution analysis

Requirements

limma (QC, normalization, differential analysis)
tidyverse
ggplot2
ggrepel
Additional packages as specified in .Rmd file

Usage

Clone this repository
Open https://parulkuls26.github.io/Proteomics-analysis/Proteomics1.html 
Ensure all required packages are installed in .rmd file in RStudio
Knit the document to generate figures and tables

Key Conclusions

Trametinib effectively inhibits MEK-ERK signaling in both conditions, as evidenced by decreased phosphorylation of pathway components
LSD1i pre-treatment attenuates trametinib response, reducing both the depth of MAPK/ERK suppression and compensatory kinase activity changes
Clinical implications: The interaction between LSD1 inhibition and MEK inhibition may have important consequences for combination therapy strategies in cancer treatment

License
This project is available for academic and research purposes.
Contact
For questions about this analysis, please open an issue in this repository.



