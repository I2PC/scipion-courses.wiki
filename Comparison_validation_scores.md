Modeling workflow to detail the structure of the whole molecule of the human Hgb that we have obtained [previously](https://github.com/I2PC/scipion-courses/wiki/Chain_merge_symmetrization) by applying symmetry.

![Validation section](https://github.com/I2PC/scipion-courses/blob/master/images/Curso_Instruct_validation_Hgb_complete.png)

*** 
Run the validation protocols dtailed in [modeling tutorial](https://scipion-em.github.io/docs/docs/user/tutorials/modelBuilding/Homology/100-validation.html):

   
chimera-operate
fit #3 inMap #2
scipionwrite #3 prefix 5ni1_fitted_

***

4. Step **9c**: Validation of the refined atomic structure with Phenix Validation cryoEM protocol (details in [modeling tutorial](https://scipion-em.github.io/docs/docs/user/tutorials/modelBuilding/Homology/100-validation.html) and protocol [appendix](https://scipion-em.github.io/docs/docs/user/tutorials/modelBuilding/Homology/a131-valCryoEMProtocol.html))

![Validation cryo-EM (step 9.c)](https://github.com/I2PC/scipion-courses/blob/master/images/Curso_Instruct_validation_cryoem.png)

***

5. Step **9d**: Validation of the refined atomic structure regarding to the map asymmetric unit with Phenix EMRinger protocol (details in [modeling tutorial](https://scipion-em.github.io/docs/docs/user/tutorials/modelBuilding/Homology/100-validation.html) and protocol [appendix](https://scipion-em.github.io/docs/docs/user/tutorials/modelBuilding/Homology/a120-emRingerProtocol.html))

![EM-Ringer Validation (step 9.d)](https://github.com/I2PC/scipion-courses/blob/master/images/Curso_Instruct_emringer.png)

***

**Comparison of validation scores**
Compare the validation scores obtained in steps **9c**, **9d**, **10e**, **10f**, **10g** and **10h** with those score values obtained for the published human Hgb alpha subunit (PDB ID 5ni1). If you want to compute those values, follow this [workflow](general_workflow_comparison_analysis) (steps **18a**, **21a**, **22a**, **22b**, **23a** and **23b**; Look at **12.4. Model comparison** in  the [modeling tutorial](https://scipion-em.github.io/docs/docs/user/tutorials/modelBuilding/Homology/100-validation.html)).

Try to complete the next validation [table](https://github.com/I2PC/scipion-courses/blob/master/other_additional_materials/Validation_table.xlsx) with the scores obtained in steps **9c**, **9d**, **10e**, **10f**, **10g** and **10h**. Is your model of the human Hgb alpha subunit better or worse than the published one?



![Validation table](https://github.com/I2PC/scipion-courses/blob/master/images/Curso_Instruct_validation_table.png)

***



