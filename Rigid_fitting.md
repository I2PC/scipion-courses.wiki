* **Rigid fitting of homology models**

Modeling workflow to fit the first model of the alpha subunit of the human haemoglobin to the map asymmetric unit (middle part of the [alpha subunit modeling workflow](alpha_subunit_modeling_workflow)):


![Rigid fitting section](https://github.com/I2PC/scipion-courses/blob/master/images/Curso_Instruct_workflow_alpha_middle.png)

***


1. Step **7a**: Fitting with Phenix dock in map protocol  (details in [modeling tutorial]([https://scipion-em.github.io/docs/release-3.0.0/docs/user/tutorials/modelBuilding/](https://scipion-em.github.io/docs/release-3.0.0/docs/user/tutorials/modelBuilding/Homology/080-rigidFit.html) and protocol [appendix]([https://scipion-em.github.io/docs/release-3.0.0/docs/user/tutorials/modelBuilding/](https://scipion-em.github.io/docs/release-3.0.0/docs/user/tutorials/modelBuilding/Homology/a160-dockInMapProtocol.html))


![Phenix dock in map (step 7.a)](https://github.com/I2PC/scipion-courses/blob/master/images/Curso_Instruct_dockinmap.png)

***

2. Step **8a**: Completing fitting (if needed) with ChimeraX rigid fit protocol (details in [modeling tutorial]([https://scipion-em.github.io/docs/release-3.0.0/docs/user/tutorials/modelBuilding/](https://scipion-em.github.io/docs/release-3.0.0/docs/user/tutorials/modelBuilding/Homology/080-rigidFit.html) and protocol [appendix]([https://scipion-em.github.io/docs/release-3.0.0/docs/user/tutorials/modelBuilding/](https://scipion-em.github.io/docs/release-3.0.0/docs/user/tutorials/modelBuilding/Homology/a040-chimeraRigidFit.html))

![ChimeraX rigid fit (step 8.a)](https://github.com/I2PC/scipion-courses/blob/master/images/Curso_Instruct_chimerarigidfit.png)

***

Complete the fitting and save the fitted atomic structure in Scipion with the next command lines:
*  fitmap #3 inMap #2
*  scipionwrite #3 prefix Hgb_alpha_

***


