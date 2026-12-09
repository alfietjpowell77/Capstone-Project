# Capstone-Project
Does BAX respond to TP53 loss in Liver Hepatocellular Carcinoma (LIHC)?

Gene - BAX

Cancer Type - Liver Hepatocellular Carcinoma (LIHC)

How to run the notebooks

When opening either notebook, ensure Student ID is set to "ap988"

Click runtime -> Restart and run all

In Liver Hepatocellular Carcinoma, BAX epression is slightly lower in TP53 mutant tumours than wild-type, however the difference is statistically insignificant (-0.09 log2 TPM, p = 0.76), suggesting TP53 loss doesnt decrease BAX levels in liver cancer.


In notebook 3 i ran the TP53-mutant vs wild-type comparison across all 12 cancer types, each type having a minimum sample size of 20 per group to ensure statistically reliable results. Following this, over all 12 cancer types, 4 had a statistically significant drop in BAX expression when tp53 was miutated, COAD (p = 6.82 x 10-7), GBM (p = 7.50 x 10-4), STAD (p = 1.09 x 10-2) and LUAD (p = 4.2 x 10-2). The other 8 cancer types showed a non-significant change with LIHC falling at the botto of the cohort with a p-value of 7.58 x 10-1. This shows that mutating tp53 has no statistically significant effect on BAX levels in liver cancer. A slight limitation is that some results such as LUAD were borderline statistically significant and because 12 statistical tests were carried out at p<0.05, it heavily increases the likeihood of false positives, therefore it may not be accurately representing the response of LUAD as accurately as in COAD which was very strongly statsitically significant. My conclusion from notebook 2 therefore wasnt wrong however it lacked certain details due to only looking at liver cancer. When looking at all 12 cancer types, BAX does respond to tp53 loss in specific tissues, especially COAD and GBM showing that P53 does control BAX in certain organs but not in the liver.

References
Expression - Vivian J et al. Toil enables reproducible, open source, big biomedical data analyses. Nat Biotechnol 35, 314-316 (2017).
Access - Goldman MJ et al. Visualizing and interpreting cancer genomics data via the Xena platform. Nat Biotechnol 38, 675-678 (2020).
TP53 mutation calls - Ellrott K et al. Scalable open science approach for mutation calling of tumor exomes using multiple genomic pipelines. Cell Syst 6, 271-281 (2018).
Copy number - Hoadley KA et al. Cell-of-origin patterns dominate the molecular classification of 10,000 tumors from 33 types of cancer. Cell 173, 291-304 (2018).
Clinical follow-up - Liu J et al. An integrated TCGA pan-cancer clinical data resource to drive high-quality survival outcome analytics. Cell 173, 400-416 (2018).
