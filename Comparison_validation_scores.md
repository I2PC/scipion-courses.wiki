Modeling workflow to detail the structure of the whole molecule of the human Hgb that we have obtained [previously](https://github.com/I2PC/scipion-courses/wiki/Chain_merge_symmetrization) by applying symmetry. Validate it in the same way as we have [validated](Validation) previously each one of the Hgb subunits.

![Validation section](https://github.com/I2PC/scipion-courses/blob/master/images/Curso_Instruct_validation_Hgb_complete.png)

*** 
Run the validation protocols detailed in [modeling tutorial](https://scipion-em.github.io/docs/release-3.0.0/docs/user/tutorials/modelBuilding/Homology/100-validation.html): [Phenix Validation cryoEM](https://scipion-em.github.io/docs/release-3.0.0/docs/user/tutorials/modelBuilding/Homology/a131-valCryoEMProtocol.html) and [Phenix EMRinger](https://scipion-em.github.io/docs/release-3.0.0/docs/user/tutorials/modelBuilding/Homology/a120-emRingerProtocol.html). Then, compare your validation results with those obtained with the pair map and structure downloaded from databases using the following workflow:

![Workflow (workflow_5ni1)](https://github.com/I2PC/scipion-courses/blob/master/images/Curso_Instruct_validation_workflow_5ni1.png)   

***

1. Step **30**: Import the structure of PDB ID 5NI1 using the protocol **pwem-import atomic structure** ([appendix](https://scipion-em.github.io/docs/release-3.0.0/docs/user/tutorials/modelBuilding/Homology/a080-importAtomicStructure.html)):

![Importing structure 5NI1 (step 30)](https://github.com/I2PC/scipion-courses/blob/master/images/Curso_Instruct_validation_workflow_5ni1_30.png)   

***

2. Step **1a**: Import the map of EMDB ID EMD-3488 using the protocol **pwem-import volumes** according to the original map header coordinates ([appendix](https://scipion-em.github.io/docs/release-3.0.0/docs/user/tutorials/modelBuilding/Homology/a100-importvolume.html)):

![Importing map EMD-3488 (step 1.a)](https://github.com/I2PC/scipion-courses/blob/master/images/Curso_Instruct_vol.png) 

***

3. Step **31**: Automatic fitting of map and structure with the protocol **phenix-dock in map** ([appendix](https://scipion-em.github.io/docs/release-3.0.0/docs/user/tutorials/modelBuilding/Homology/a160-dockInMapProtocol.html)):

![Docking model to map (step 31)](https://github.com/I2PC/scipion-courses/blob/master/images/Curso_Instruct_validation_workflow_5ni1_31.png) 

3. Step **32**: Check that map and structure are fitted with the protocol **chimerax-rigid fit** ([appendix](https://scipion-em.github.io/docs/release-3.0.0/docs/user/tutorials/modelBuilding/Homology/a020-chimeraOperate.html)):

![Fitting model in map (step 32)](https://github.com/I2PC/scipion-courses/blob/master/images/Curso_Instruct_validation_workflow_5ni1_32.png) 


Complete the fitting and save the fitted atomic structure in *Scipion* with the next command lines:
*  fitmap #3 inMap #2
*  scipionwrite #3 prefix 5ni1_fitted_

***

4. Step **33**: Validation of the refined atomic structure with Phenix Validation cryoEM protocol ([appendix](https://scipion-em.github.io/docs/release-3.0.0/docs/user/tutorials/modelBuilding/Homology/a131-valCryoEMProtocol.html)):

![Validation cryo-EM (step 33)](https://github.com/I2PC/scipion-courses/blob/master/images/Curso_Instruct_validation_workflow_5ni1_33.png)

*Scipion* Summary:
![Summary (summary validation cryoem)](https://github.com/I2PC/scipion-courses/blob/master/images/Curso_Instruct_validation_workflow_5ni1_33_summary.png)

Compare these validation values with those observed in the [Haemoglobin PDB full validation report](https://files.rcsb.org/pub/pdb/validation_reports/ni/5ni1/5ni1_full_validation.pdf). Are they identical?
***

5. Step **34**: Validation of the refined atomic structure regarding to the map EMD-3844 with Phenix EMRinger protocol (details in [modeling tutorial](https://scipion-em.github.io/docs/release-3.0.0/docs/user/tutorials/modelBuilding/Homology/100-validation.html) and protocol [appendix](https://scipion-em.github.io/docs/release-3.0.0/docs/user/tutorials/modelBuilding/Homology/a120-emRingerProtocol.html))

![EM-Ringer Validation (step 34)](https://github.com/I2PC/scipion-courses/blob/master/images/Curso_Instruct_validation_workflow_5ni1_34.png)

*Scipion* Summary:
![Summary (summary validation cryoem)](https://github.com/I2PC/scipion-courses/blob/master/images/Curso_Instruct_validation_workflow_5ni1_34_summary.png)

***

**Comparison of validation scores**
Compare the validation scores obtained for your own whole structure with those score values obtained for the published human Hgb (PDB ID 5ni1). 

Try to complete the next validation table with your own scores. Is your model of the human Hgb better or worse than the published one?



![Validation table](https://github.com/I2PC/scipion-courses/blob/master/images/Curso_Instruct_validation_workflow_5ni1_table.png)

***



