* **Flexible Fitting for AlphaFold2 predicted models**

***

* **Flexible Fitting in general**

 Modeling workflow to refine the initial model of the alpha subunit of the human haemoglobin according to the map asymmetric unit (lower part of the [alpha subunit modeling workflow](alpha_subunit_modeling_workflow)):


![Flexible fitting in general section](https://github.com/I2PC/scipion-courses/blob/master/images/Curso_Instruct_flexible_fitting_general.png)

***


1. Step **9a**: Interactive flexible fitting or refinement with CCP4 Coot protocol (details in [modeling tutorial](https://scipion-em.github.io/docs/docs/user/tutorials/modelBuilding/Homology/090-flexibleFit.html) and protocol [appendix](https://scipion-em.github.io/docs/docs/user/tutorials/modelBuilding/Homology/a050-ccp4CootRefinement.html))


![Coot refinement protocol (step 9.a)](https://github.com/I2PC/scipion-courses/blob/master/images/Curso_Instruct_coot.png)

***
Relevant information:
* To display a specific map and select its density level (**Fig. 11.3 (A)** of the [modeling tutorial](https://scipion-em.github.io/docs/docs/user/tutorials/modelBuilding/Homology/090-flexibleFit.html))
* To select a specific map for refinement (**Fig. 11.3 (B, C)** of the [modeling tutorial](https://scipion-em.github.io/docs/docs/user/tutorials/modelBuilding/Homology/090-flexibleFit.html))
* To assess the fitting of the atomic structure regarding a specific map (**Fig. 11.3 (D)** of the [modeling tutorial](https://scipion-em.github.io/docs/docs/user/tutorials/modelBuilding/Homology/090-flexibleFit.html))
* To remove the MET first residue of the atomic structure (**Fig. 11.4** of the [modeling tutorial](https://scipion-em.github.io/docs/docs/user/tutorials/modelBuilding/Homology/090-flexibleFit.html))
* To edit the coot.ini file to perform a semi-automatic refinement (**Fig. 11.5** of the [modeling tutorial](https://scipion-em.github.io/docs/docs/user/tutorials/modelBuilding/Homology/090-flexibleFit.html))
* To observe the rearrangement of the TYR residue 141 in the atomic structure (**Fig. 11.6** of the [modeling tutorial](https://scipion-em.github.io/docs/docs/user/tutorials/modelBuilding/Homology/090-flexibleFit.html))
* To save the refined atomic structure in Scipion: Press key **w**

***

2. Step **10a**: Automatic flexible fitting or refinement with Phenix Real space refine protocol (details in [modeling tutorial](https://scipion-em.github.io/docs/docs/user/tutorials/modelBuilding/Homology/090-flexibleFit.html) and protocol [appendix](https://scipion-em.github.io/docs/docs/user/tutorials/modelBuilding/Homology/a140-realSpaceRefineProtocol.html))

![Phenix Real space refinement (step 10.a)](https://github.com/I2PC/scipion-courses/blob/master/images/Curso_Instruct_phenixRSR.png)

***

3. Step **10b**: Automatic flexible fitting or refinement with CCP4 Refmac protocol (details in [modeling tutorial](https://scipion-em.github.io/docs/docs/user/tutorials/modelBuilding/Homology/090-flexibleFit.html) and protocol [appendix](https://scipion-em.github.io/docs/docs/user/tutorials/modelBuilding/Homology/a060-ccp4Refmac.html))

![Refmac refinement (step 10.b)](https://github.com/I2PC/scipion-courses/blob/master/images/Curso_Instruct_refmac.png)

***

4. Step **9c**: Validation of the refined atomic structure with Phenix Validation cryoEM protocol (details in p. 80-82 and Appendix 22 of the [modeling tutorial](https://raw.githubusercontent.com/scipion-em/docs/release-3.0.0/docs/pdfs/tutorial_model_building_basic.pdf))

![Validation cryo-EM (step 9.c)](https://github.com/I2PC/scipion-courses/blob/master/images/Curso_Instruct_validation_cryoem.png)

***

