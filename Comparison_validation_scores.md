Modeling workflow to detail the structure of the whole molecule of the human Hgb that we have obtained [previously](https://github.com/I2PC/scipion-courses/wiki/Chain_merge_symmetrization) by applying symmetry.

![Validation section](https://github.com/I2PC/scipion-courses/blob/master/images/Curso_Instruct_validation_Hgb_complete.png)

*** 
Run the validation protocols detailed in [modeling tutorial](https://scipion-em.github.io/docs/docs/user/tutorials/modelBuilding/Homology/100-validation.html): [Phenix Validation cryoEM](https://scipion-em.github.io/docs/docs/user/tutorials/modelBuilding/Homology/a131-valCryoEMProtocol.html) and [Phenix EMRinger](https://scipion-em.github.io/docs/docs/user/tutorials/modelBuilding/Homology/a120-emRingerProtocol.html). Then, compare your validation results with those obtained with the pair map and structure downloaded from databases using the following workflow:

![Workflow (workflow_5ni1)](https://github.com/I2PC/scipion-courses/blob/master/images/Curso_Instruct_validation_workflow_5ni1.png)   

***

1. Step **30**: Import the structure of PDB ID 5NI1 using the protocol **pwem-import atomic structure** ([appendix](https://scipion-em.github.io/docs/docs/user/tutorials/modelBuilding/Homology/a080-importAtomicStructure.html)):

![Importing structure 5NI1 (step 30)](https://github.com/I2PC/scipion-courses/blob/master/images/Curso_Instruct_validation_workflow_5ni1_30.png)   

***

2. Step **31**: Import the map of EMDB ID EMD-3488 using the protocol **pwem-import volumes** according to the original map header coordinates ([appendix](https://scipion-em.github.io/docs/docs/user/tutorials/modelBuilding/Homology/a100-importvolume.html)):

![Importing map EMD-3488 (step 31)](https://github.com/I2PC/scipion-courses/blob/master/images/Curso_Instruct_validation_workflow_5ni1_31.png) 

***

3. Step **32**: Check that map and structure are fitted with the protocol **chimerax-rigid fit** ([appendix](https://scipion-em.github.io/docs/docs/user/tutorials/modelBuilding/Homology/a020-chimeraOperate.html)):

![Fitting model in map (step 32)](https://github.com/I2PC/scipion-courses/blob/master/images/Curso_Instruct_validation_workflow_5ni1_32.png) 


Complete the fitting and save the fitted atomic structure in *Scipion* with the next command lines:
*  fitmap #3 inMap #2
*  scipionwrite #3 prefix 5ni1_fitted_

***

4. Step **33**: Validation of the refined atomic structure with Phenix Validation cryoEM protocol ([appendix](https://scipion-em.github.io/docs/docs/user/tutorials/modelBuilding/Homology/a131-valCryoEMProtocol.html)):

![Validation cryo-EM (step 33)](https://github.com/I2PC/scipion-courses/blob/master/images/Curso_Instruct_validation_workflow_5ni1_33.png)

*Scipion* Summary:
![Summary (summary validation cryoem)](https://github.com/I2PC/scipion-courses/blob/master/images/Curso_Instruct_validation_workflow_5ni1_33_summary.png)

Compare these validation values with those observed in the [Haemoglobin PDB full validation report](https://files.rcsb.org/pub/pdb/validation_reports/ni/5ni1/5ni1_full_validation.pdf). Are they identical?
***

5. Step **34**: Validation of the refined atomic structure regarding to the map EMD-3844 with Phenix EMRinger protocol (details in [modeling tutorial](https://scipion-em.github.io/docs/docs/user/tutorials/modelBuilding/Homology/100-validation.html) and protocol [appendix](https://scipion-em.github.io/docs/docs/user/tutorials/modelBuilding/Homology/a120-emRingerProtocol.html))

![EM-Ringer Validation (step 34)](https://github.com/I2PC/scipion-courses/blob/master/images/Curso_Instruct_validation_workflow_5ni1_34.png)

*Scipion* Summary:
![Summary (summary validation cryoem)](https://github.com/I2PC/scipion-courses/blob/master/images/Curso_Instruct_validation_workflow_5ni1_34_summary.png)

***

**Comparison of validation scores**
Compare the validation scores obtained in steps **9c**, **9d**, **10e**, **10f**, **10g** and **10h** with those score values obtained for the published human Hgb alpha subunit (PDB ID 5ni1). If you want to compute those values, follow this [workflow](general_workflow_comparison_analysis) (steps **18a**, **21a**, **22a**, **22b**, **23a** and **23b**; Look at **12.4. Model comparison** in  the [modeling tutorial](https://scipion-em.github.io/docs/docs/user/tutorials/modelBuilding/Homology/100-validation.html)).

Try to complete the next validation [table](https://github.com/I2PC/scipion-courses/blob/master/other_additional_materials/Validation_table.xlsx) with the scores obtained in steps **9c**, **9d**, **10e**, **10f**, **10g** and **10h**. Is your model of the human Hgb alpha subunit better or worse than the published one?



![Validation table](https://github.com/I2PC/scipion-courses/blob/master/images/Curso_Instruct_validation_table.png)

***



