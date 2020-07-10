## Enrichment Analysis using GTEx

This pipeline performs enrichment analysis of GWA results using cis-eQTL results from GTEx.

The pipeline uses a hyper-geometric test. A good reference for this test is [Falcon and Gentelman](https://link.springer.com/chapter/10.1007/978-0-387-77240-0_14). 

Briefly, in this test we have two urns (the study and GTEx), in each bag we have significant (red-balls) and non-significant (blue-balls) results. The p-value for enrichment is obtained using

```r
   pval=phyper(m=m,n=n,k=k,q=q,lower.tail=F)
```

Where: 

    - m: number of SNPs that are eQTL in GTEx (red balls in GTEx)
    - n: number of SNPs that are not eQTL in GTEx (blue balls in GTEx)
    - k: number of SNPs significant in the study (red balls in the study)
    - q:  number of SNPs significant in both GTEx and the study.

### Location

```r 
  /mnt/research/quantgen/projects/POST_GWAS/GTEX_EQTL/
```

### Structure

The pipeline has three folder:

  - code 
  - jobs
  - parameters

The **code** folder contains two R scripts, one rungs the jobs (across tissues) and one collects results. 

The **parameters** file contains files specifying parameters for a particular analysis, you should generate your own parameter file.

The **jobs** file contains script for submission, you should generate your own submission file.


### Input data

This pipeline uses four main inputs:
   - GTEx files (both association results and a MAP)
   - A study-file containing the results of the study for which enrichment will be performed
   - A parameter file specifying the location of the above data plus other parameters

**GTEx Files** are located at 
```r
/mnt/research/quantgen/datasets/GTEx/source/cis_eQTL_all_associations/'
/mnt/research/quantgen/datasets/GTEx/source/reference/GTEx_Analysis_2017-06-05_v8_WholeGenomeSeq_838Indiv_Analysis_Freeze.lookup_table.txt.gz'
```
The above files may change as new versions of GTEx results are released. 

Also, check the existence of these files before running the pipeline as some folders may have been renamed or updated.

**Study files**: There study file must be an ASCII file with SNPs in rows and at least two columns, one with the `rs-IDs` and one with the statistic used to determine "significance" (e.g., `pvalue`).

**Parameter file**: 

This file defines the location of the input files, the location for the output files (do not save your results in the folder pipeline!) and other important parameters, including the name of the columns containing the `rs-id` and the name of the column with the statistic. 

