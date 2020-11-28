Modeling workflow to built the structure of the asymmetric unit and the structure of the whole molecule of the human Hgb by applying symmetry (detailed in the general modeling [workflow](general_workflow_merge_symmetryze)):


![Merging and symmetrization workflow](https://github.com/I2PC/scipion-courses/blob/master/images/Curso_Instruct_merge_sym.png)

***


1. Step **11a**: Merging of chains A and B of human Hgb alpha and beta subunits, respectively, with ChimeraX operate protocol  (details in p. 83-87 and Appendix 5 of the [modeling tutorial](https://github.com/I2PC/scipion/wiki/tutorials/tutorial_model_building_basic.pdf))


![Merging of chains A and B (step 11.a)](https://github.com/I2PC/scipion-courses/blob/master/images/Curso_Instruct_merge.png)

***
2. Step **12a**: Manual flexible fitting with CCP4 Coot, if needed, in the overlapping area between chains A and B


![CCP4 Coot flexible fitting (step 12.a)](https://github.com/I2PC/scipion-courses/blob/master/images/Curso_Instruct_coot_12a.png)

***
3. Step **13a**: Automatic flexible fitting with Phenix Real space refine, if needed, in the overlapping area between chains A and B


![Phenix Real space refine (step 13.a)](https://github.com/I2PC/scipion-courses/blob/master/images/Curso_Instruct_PRSR_13a.png)

***

4. Step **14a**: Building of the whole human Hgb molecule by applying symmetry to the asymmetric unit with ChimeraX operate protocol  (details in p. 87-90 and Appendix 5 of the [modeling tutorial](https://github.com/I2PC/scipion/wiki/tutorials/tutorial_model_building_basic.pdf))


![Whole human Hgb molecule (step 14.a)](https://github.com/I2PC/scipion-courses/blob/master/images/Curso_Instruct_symmetrize.png)

***

5. Step **15a**: Manual flexible fitting with CCP4 Coot, if needed, in the overlapping area between asymmetric units


![CCP4 Coot flexible fitting (step 15.a)](https://github.com/I2PC/scipion-courses/blob/master/images/Curso_Instruct_coot_15a.png)

***
6. Step **16a**: Automatic flexible fitting with Phenix Real space refine, if needed, in the overlapping area between asymmetric units


![Phenix Real space refine (step 16.a)](https://github.com/I2PC/scipion-courses/blob/master/images/Curso_Instruct_PRSR_16a.png)

***
Once we have the asymmetric unit or the whole macromolecule modeled, we can submit our map and model to databases:


7. Step **17a**: Preparation of files to send them to databases (all of them are saved in the appropriate format in a specific folder). (Details in p. 94-96 and Appendix 27 of the [modeling tutorial](https://github.com/I2PC/scipion/wiki/tutorials/tutorial_model_building_basic.pdf))


![Submission to data bases (step 17.a)](https://github.com/I2PC/scipion-courses/blob/master/images/Curso_Instruct_submit.png)

***

8. Step **17b**: Identification of unmodeled parts of the map using the map subtraction protocol (Details in p. 90-93 and Appendix 4 of the [modeling tutorial](https://github.com/I2PC/scipion/wiki/tutorials/tutorial_model_building_basic.pdf))


![Map subtraction (step 17.b)](https://github.com/I2PC/scipion-courses/blob/master/images/Curso_Instruct_subtract.png)

