## Applied Data Sources
1. See the Data Sources from the ReadMe - https://github.com/MoCoMakers/nf_streamlit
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