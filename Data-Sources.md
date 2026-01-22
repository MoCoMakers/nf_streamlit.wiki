## Applied Data Sources
1. Info on pulling the data is in the ReadMe - https://github.com/MoCoMakers/nf_streamlit
1. Guide to Pharmacology - https://www.guidetopharmacology.org/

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
TYPE: src (source), im (intermediate), fnl (final)<br>
SOURCE:<br>
g2p - guide2phamacology<br>
dep - DepMap <br>
sprime - used in basic S' calculations of DepMap <br>
etc..<br>
NAME - the actual table table name<br>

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