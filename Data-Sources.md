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