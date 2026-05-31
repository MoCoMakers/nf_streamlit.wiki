## Applied Data Sources
1. Info on pulling the data is in the ReadMe - https://github.com/MoCoMakers/nf_streamlit
1. DepMap / PRISM - https://depmap.org/ - cancer cell line drug sensitivity and somatic mutations; feeds the S′ pipeline (warehouse: `im_dep_*`, `im_sprime_*`, `fnl_sprime_*`)
1. Synapse NF1 qHTS (syn5522627) - https://sageb.io/OtGe5S - NF1 plexiform neurofibroma dose–response data; primary dataset for the Streamlit app ([paper](https://pubmed.ncbi.nlm.nih.gov/38136356/))
1. Guide to Pharmacology - https://www.guidetopharmacology.org/ - curated targets, ligands, and interactions (warehouse: `guide2pharma` database, `g2p` prefix)
1. NCI/DTP NCI-60 cell line screen - https://dtp.cancer.gov/discovery_development/nci-60/cell_data_download.htm - concentration/response and endpoint data (warehouse: `raw_nci_nci60_*`)
1. NCI/DTP HTS384 screen - https://wiki.nci.nih.gov/spaces/NCIDTPdata/pages/998965250/HTS384+Growth+Inhibition+Data - 384-well follow-on to NCI60 (warehouse: `raw_nci_hts384_*`)
1. NCI SCLC Project - https://sclccelllines.cancer.gov/sclc/downloads.xhtml - SCLC drug response, expression, and methylation (proposed: `raw_nci_sclc_*`, not yet loaded)

## Upcoming/Propspective Data Sources
1. BioGrid - https://thebiogrid.org/
1. SynLethDB - https://synlethdb.sist.shanghaitech.edu.cn
1. String
1. Stitch
1. CREAMIST - https://creammist.mtms.dev/ - an integrative probabilistic database for cancer drug response prediction
1. Reactome would be good for mechanisms of action, it could be joined with ChemBL for info on drugs themselves.


# Data Warehouse
## Table Naming Convention <br>
TYPE_SOURCE_NAME ie>><br>
TYPE: raw (raw source load), src (source), im (intermediate), fnl (final)<br>
SOURCE:<br>
g2p - guide2pharmacology<br>
dep - DepMap <br>
nci - NCI/DTP cell line screen (NCI60, HTS384, SCLC)<br>
sprime - used in basic S' calculations of DepMap <br>
etc..<br>
NAME - the actual table name<br>

## Established Data sources:
im_dep_sprime_secondary_dose_curve - 19Q4 secondary-screen-dose-response-curve-parameters.csv<br>
im_dep_sprime_damaging_mutations - 24Q2 OmicsSomaticMutationsMatrixDamaging.csv<br>
im_sprime_solved_s_prime<br>
im_sprime_s_prime_with_mutations<br>
fnl_sprime_pooled_delta_sprime<br>


## Raw Data - 

### DepMap Data Sets
DepMap - We use Prism19Q4 
Downloads -> All Data (tab) -> PRISM Repurposing Secondary Screen (dropdown value) - > sendary-screen-dose-response-curve-parameteres
https://depmap.org/portal/data_page/?tab=allData&releasename=PRISM%20Secondary%20Repurposing%2020Q2&filename=secondary-screen-dose-response-curve-parameters.csv


<!DOCTYPE><HTML><HEAD></HEAD><BODY><!--StartFragment -->
Field | Definition | Data Type | Example
-- | -- | -- | --
broad_id | Broad Institute compound identifier | string | BRD‑K03273112‑001‑01‑8
depmap_id | DepMap cell line identifier | string | ACH‑000007
ccle_name | CCLE cell line name | string | LS513_LARGE_INTESTINE
screen_id | Identifier for the HTS experiment or batch | string | HTS002
upper_limit | Upper asymptote of dose–response curve | numeric | 1
lower_limit | Lower asymptote of dose–response curve | numeric | 1.888516806
slope | Hill slope of the dose–response curve | numeric | −0.643156796
r2 | Goodness‑of‑fit (coefficient of determination) | numeric | 0.306946993
auc | Area under the dose–response curve | numeric | 1.200721234
ec50 | Concentration producing 50% of maximal effect | numeric | 0.003581157
ic50 | Concentration producing 50% inhibition | numeric or NA | NA
name | Compound name | string | 1‑azakenpaullone
moa | Mechanism of action | string | glycogen synthase kinase inhibitor
target | Molecular targets (genes/proteins) | string | CCNB1, CDK1, CDK5, GSK3B
disease.area | Broad disease category | string or NA | NA
indication | Specific disease indication | string or NA | NA
smiles | SMILES chemical structure string | string | Brc1ccc2[nH]c‑3c(CC(=O)Nc4cccnc‑34)c2c1
phase | Drug development phase | string | Preclinical
passed_str_profiling | Structural profiling QC flag | boolean | TRUE
row_name | Row identifier | string | ACH‑000007


<!--EndFragment --></BODY></HTML>


Public24Q2 - get also the mutations file -https://depmap.org/portal/data_page/?tab=allData&releasename=DepMap%20Public%2024Q2&filename=OmicsSomaticMutations.csv

OmicsSomaticMutationsMatrixDamaging.csv 
DepMap Public (dropdown) -> Version: DepMap Public 24Q2 (dropdown)


Rows represent gene IDs, and columns are CCLE cell lines (eg ACH‑000007)  - the values in the matrix then are the number of 'damaged' alleles between 0,1, or 2 out of 2 possible alleles. This data is merged with drug outcomes data to find trend effects by mutation (groups where 2/2 alleles are damaged compared to groups where 0/2 are damaged; at this time 1/2 is ignored for having indeterminate behavior).

### NCI Cell Line Screen Data Sets

Source: NCI/DTP Development Therapeutics Program — [NCI-60 Growth Inhibition Bulk Data Download](https://dtp.cancer.gov/discovery_development/nci-60/cell_data_download.htm) (April 2026 release).

See also [HTS384 Growth Inhibition Data](https://wiki.nci.nih.gov/spaces/NCIDTPdata/pages/998965250/HTS384+Growth+Inhibition+Data) for HTS384-specific documentation.

Local CSV paths (CompBio shared drive):
- NCI60: `...\Datasets\NCI\NCI60\NCI60\`
- HTS384: `...\Datasets\NCI\NCI60\HTS384\`

Bulk load into PostgreSQL via `scripts/csv_to_datawarehouse.py` (see `scripts/docker-compose.yml` for local testing).

#### Warehouse tables — NCI60 (`raw_nci_nci60_*`)

| Table | Source CSV | Rows (Apr 2026 load) |
| -- | -- | -- |
| raw_nci_nci60_doseresp | DOSERESP/DOSERESP.csv | 24,492,523 |
| raw_nci_nci60_gi50 | GI50.csv | 4,830,235 |
| raw_nci_nci60_ic50 | IC50.csv | 4,855,198 |
| raw_nci_nci60_lc50 | LC50.csv | 4,798,853 |
| raw_nci_nci60_tgi | TGI.csv | 4,813,067 |
| raw_nci_nci60_oneconc | ONECONC.csv | 5,282,542 |

#### Warehouse tables — HTS384 (`raw_nci_hts384_*`)

| Table | Source CSV | Rows (Apr 2026 load) |
| -- | -- | -- |
| raw_nci_hts384_doseresp | HTS384_DOSERESP.csv | 444,705 |
| raw_nci_hts384_gi50 | HTS384_GI50.csv | 87,921 |
| raw_nci_hts384_ic50 | HTS384_IC50.csv | 87,921 |
| raw_nci_hts384_lc50 | HTS384_LC50.csv | 87,921 |
| raw_nci_hts384_tgi | HTS384_TGI.csv | 87,921 |
| raw_nci_hts384_oneconc | HTS384_ONECONC.csv | 3,494 |

#### Background

- The [NCI cell line screen overview](https://dtp.cancer.gov/discovery_development/nci-60/screening/screening.htm) describes screening methods, data processing, and compound submission.
- **NSC numbers** identify compounds in the NCI/DTP Open Chemicals Repository series. Most represent single small molecules; some represent biological agents, mixtures, or extracts.
- **NCI60 cell lines**: 60 cell lines in the current screen; 11 additional lines were part of the historical NCI60 panel. This release also includes other cell lines assayed with the same protocols.
- **EXPID** format: `YYMMLLSS` — last 2 digits of year, month (01–12), internal process letters, 2-digit sequence. All cell lines for one EXPID are grown and assayed together.
- Data are reported per individual experiment (EXPID), not aggregated across experiments. Values are reported to 4 decimal places.
- **CONCENTRATION_UNIT**: `M` (molar) for most small molecules; `u` (µg/ml) for some biological agents; `V` (volume-based) for mixtures/extracts.
- **GIPRCNT**: percent treated growth relative to control, corrected for cell count at drug addition. 100 = control growth, 0 = cytostasis, −100 = complete cell kill. GI50, TGI, and LC50 are interpolated from GIPRCNT at 50, 0, and −50 respectively.
- **PTC**: Percent of Treated cell growth as a fraction of Control. IC50 values are interpolated from PTC data. PTC was recalculated for this release (not stored historically).
- Cancelled experiments (lab QC failures) are in separate `*_Cancelled.csv` files and are excluded from the main release files.

#### CONCENTRATION/RESPONSE columns (DOSERESP)

| Field | Definition | Data Type |
| -- | -- | -- |
| RELEASE_DATE | Date of this data release | string |
| EXPID | Experiment identifier (see above) | string |
| PREFIX | NSC sequence prefix (public data: S series) | string |
| NSC | Numeric compound identifier | string |
| CONCENTRATION_UNIT | M, u, or V (see above) | string |
| LOG_HI_CONCENTRATION | log10 of highest concentration in dilution series | numeric |
| CONCENTRATION | log10 of concentration in dilution series | numeric |
| PANEL_NUMBER | Internal panel ID (with CELL_NUMBER identifies cell line) | string |
| CELL_NUMBER | Internal cell ID (with PANEL_NUMBER identifies cell line) | string |
| PANEL_NAME | NCI cell line panel (cancer type) | string |
| CELL_NAME | NCI cell line name | string |
| PANEL_CODE | Abbreviation for panel name | string |
| COUNT_GIPRCNT | Count of GIPRCNT values | string |
| AVERAGE_GIPRCNT | Average GIPRCNT | numeric |
| STDDEV_GIPRCNT | Standard deviation of GIPRCNT | numeric |
| COUNT_PTC | Count of PTC values | string |
| AVERAGE_PTC | Average PTC | numeric |
| STDDEV_PTC | Standard deviation of PTC | numeric |

#### GI50, TGI, LC50, IC50 columns

| Field | Definition | Data Type |
| -- | -- | -- |
| RELEASE_DATE | Date of this data release | string |
| EXPID | Experiment identifier | string |
| PREFIX | NSC sequence prefix | string |
| NSC | Numeric compound identifier | string |
| CONCENTRATION_UNIT | M, u, or V | string |
| LOG_HI_CONCENTRATION | log10 of highest concentration | numeric |
| PANEL_NUMBER | Internal panel ID | string |
| CELL_NUMBER | Internal cell ID | string |
| PANEL_NAME | NCI cell line panel | string |
| CELL_NAME | NCI cell line name | string |
| PANEL_CODE | Panel abbreviation | string |
| COUNT | Count of interpolated values | string |
| AVERAGE | Average interpolated endpoint value | numeric |
| STDDEV | Standard deviation | numeric |

#### ONECONC (prescreen) columns

| Field | Definition | Data Type |
| -- | -- | -- |
| RELEASE_DATE | Date of this data release | string |
| EXPID | Experiment identifier | string |
| PREFIX | NSC sequence prefix | string |
| NSC | Numeric compound identifier | string |
| CONCENTRATION_UNIT | M, u, or V | string |
| CONCENTRATION | Prescreen assay concentration | numeric |
| PANEL_NUMBER | Internal panel ID | string |
| CELL_NUMBER | Internal cell ID | string |
| PANEL_NAME | NCI cell line panel | string |
| CELL_NAME | NCI cell line name | string |
| PANEL_CODE | Panel abbreviation | string |
| COUNT_GIPRCNT | Count of GIPRCNT values | string |
| AVERAGE_GIPRCNT | Average GIPRCNT | numeric |
| STDDEV_GIPRCNT | Standard deviation of GIPRCNT | numeric |

#### HTS384 column naming

HTS384 files use abbreviated headers (e.g. `CONCUNIT`, `LHICONC`, `LCONC`, `M_GIPRCNT`, `M_PTC`, `PANELCDE`, `CELLNBR`, `PANELNBR`) but represent the same assay endpoints as the NCI60 files. See the HTS384 CSV headers for the exact column mapping.

See also: [HTS384 Growth Inhibition Data (NCI DTP wiki)](https://wiki.nci.nih.gov/spaces/NCIDTPdata/pages/998965250/HTS384+Growth+Inhibition+Data)

### NCI Small Cell Lung Cancer (SCLC) Project

Source: [Small Cell Lung Cancer Project — Downloads](https://sclccelllines.cancer.gov/sclc/downloads.xhtml)

The SCLC project provides molecular characterization and drug response data for small cell lung cancer cell lines assayed by NCI/DTP. Use the **December 2019 CURRENT** release files; March 2015 files are **OBSOLETE**.

#### Important: cell line label correction (December 2019)

Mislabeling of **SW-1271** and **NCI-H2066** was discovered after initial data collection. The December 2019 release corrects these labels in all drug response, transcript expression, and miRNA expression files. DNA methylation data always had correct designations. If using March 2015 data, swap labels between SW-1271 and NCI-H2066, or re-download the December 2019 files.

#### Available download files (December 2019 CURRENT)

| File | Description |
| -- | -- |
| Concentration/Response Data | Drug response dose–response curves for SCLC cell lines |
| Affymetrix Exon Microarray Data | Raw exon-level microarray expression |
| NanoString microRNA Expression Data | Raw miRNA expression (NanoString platform) |
| NanoString microRNA Identifier Annotations | Probe/target annotations for miRNA data |
| Methylation beta-values (760,637 probes) | QC-filtered EPIC BeadChip beta-values for 66 SCLC lines; SNP-overlapping probes removed |
| Methylation beta-values (866,091 probes) | QC-filtered EPIC BeadChip beta-values for 66 SCLC lines; before SNP-overlap filtering |
| Methylation of gene regions | Region-averaged methylation for 108,795 regions across 26,239 genes/transcripts/miRNAs in 66 lines |
| Transcript expression (batch-adjusted) | 18,690 transcripts in 67 SCLC lines (Affymetrix GeneChip Human Exon 1.0 ST Array) |
| miRNA expression (batch-adjusted) | 800 miRNAs in 67 SCLC lines (NanoString platform) |

#### Proposed warehouse naming (`raw_nci_sclc_*`)

Not yet loaded. Suggested table prefix: `raw_nci_sclc_` + file type, e.g.:

| Proposed table | Source file |
| -- | -- |
| raw_nci_sclc_doseresp | Concentration/Response Data |
| raw_nci_sclc_exon_array | Affymetrix Exon Microarray Data |
| raw_nci_sclc_mirna | NanoString microRNA Expression Data |
| raw_nci_sclc_mirna_annotations | NanoString microRNA Identifier Annotations |
| raw_nci_sclc_methylation_beta | Methylation beta-values (760,637 probes) |
| raw_nci_sclc_methylation_beta_unfiltered | Methylation beta-values (866,091 probes) |
| raw_nci_sclc_methylation_regions | Methylation of gene regions |
| raw_nci_sclc_transcripts | Batch-adjusted transcript expression |
| raw_nci_sclc_mirna_adjusted | Batch-adjusted miRNA expression |

Load with `scripts/csv_to_datawarehouse.py` once files are on the shared drive.

### Synapse NF1 datasets:
<!DOCTYPE><HTML><HEAD></HEAD><BODY><!--StartFragment -->
Field | Definition | Data Type | Example
-- | -- | -- | --
NCGC protocol | Assay or protocol identifier used by NCGC | string | s‑ntap‑1PNO‑1
NCGC SID | Substance ID assigned by NCGC | string | NCGC00013226‑15
Cell line | Name of the cell line tested | string | ipNF02.3 2l
CRC | Curve response class | integer | 4
LAC50 | Log AC50 value | numeric | −4.429209439
HILL | Hill slope of the dose–response curve | numeric | 4.954917313
INF | Top asymptote (infinite concentration response) | numeric | 92.59926802
ZERO | Bottom asymptote (zero concentration response) | numeric | 102.6075896
MAXR | Maximum response observed | numeric | 94.93398829
FAUC | Fitted area under the curve | numeric | 491.1035453
TAUC | Total area under the curve | numeric | 492.7357905
R2 | Goodness‑of‑fit for the curve | numeric | 0.432470526
PHILL | Pseudo‑Hill coefficient | numeric | 0.323786031
NPT | Number of points tested | integer | 11
DATA0–DATA10 | Raw response values at each dose | numeric | 99.10758963
C0–C10 | Concentration values for each dose | numeric | 0.000780415
name | Compound name | string | Stelazine / trifluoperzine
target | Known or predicted biological target | string | DRD2
smi | SMILES chemical structure | string | CN1CCN(CCCN2C3=C(SC4=C2C=C(C=C4)C(F)(F)F)C=CC=C3)CC1


<!--EndFragment --></BODY></HTML>

Note that all data is from Synapse project syn5522627 -  https://sageb.io/OtGe5S
Each cell line has it's own data file, so you need to know which files you are working with, refer to the original paper for a table of which cell lines are what (also in the project's metadata file) - https://pubmed.ncbi.nlm.nih.gov/38136356/