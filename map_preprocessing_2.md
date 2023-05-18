  ![Summary of homology modeling workflow](https://github.com/I2PC/scipion-courses/blob/master/images/Curso_Instruct_homology_workflow_1.png) 

* Specimen:
  * [Human haemoglobin](https://scipion-em.github.io/docs/release-3.0.0/docs/user/tutorials/modelBuilding/Homology/020-problem2solve.html)

**0.- Map preprocessing**

Modeling workflow to perform the map preprocessing ([location in the general workflow](general_workflow_map_preprocessing)):


![Import 3D map human Hemoglobine (step 1.a)](https://github.com/I2PC/scipion-courses/blob/master/images/Curso_Instruct_workflow_vol_2.png)

***


1. Step **1a**: Import human haemoglobin map (details in [modeling tutorial](https://scipion-em.github.io/docs/release-3.0.0/docs/user/tutorials/modelBuilding/Homology/040-importInputData.html) and protocol [appendix](https://scipion-em.github.io/docs/release-3.0.0/docs/user/tutorials/modelBuilding/Homology/a100-importvolume.html))


![Import 3D map human haemoglobin (step 1.a)](https://github.com/I2PC/scipion-courses/blob/master/images/Curso_Instruct_vol.png)

***

2. Step **2a**: Mask creation method (details in [modeling tutorial](https://scipion-em.github.io/docs/release-3.0.0/docs/user/tutorials/modelBuilding/Homology/050-volumeScenario.html) and protocol [appendix](https://scipion-em.github.io/docs/release-3.0.0/docs/user/tutorials/modelBuilding/Homology/a061-create3DMask.html))

![Mask creation (step 2.a)](https://github.com/I2PC/scipion-courses/blob/master/images/Curso_Instruct_workflow_mask.png)

***

3. Step **2b**: Local MonoRes method to compute local resolution (details in [modeling tutorial](https://scipion-em.github.io/docs/release-3.0.0/docs/user/tutorials/modelBuilding/Homology/050-volumeScenario.html) and protocol [appendix](https://scipion-em.github.io/docs/release-3.0.0/docs/user/tutorials/modelBuilding/Homology/a102-localMonoRes.html))

![Local MonoRes (step 2.b)](https://github.com/I2PC/scipion-courses/blob/master/images/Curso_Instruct_workflow_monores.png)

***

4. Step **2c**: Localdeblur sharpening method(details in [modeling tutorial](https://scipion-em.github.io/docs/release-3.0.0/docs/user/tutorials/modelBuilding/Homology/050-volumeScenario.html) and protocol [appendix](https://scipion-em.github.io/docs/release-3.0.0/docs/user/tutorials/modelBuilding/Homology/a101-localDeblurSharpening.html))

![Local MonoRes (step 2.b)](https://github.com/I2PC/scipion-courses/blob/master/images/Curso_Instruct_workflow_localdeblur.png)

***

5. Steps **2d** and **4a**: Extraction of the map asymmetric unit (details in [modeling tutorial](https://scipion-em.github.io/docs/release-3.0.0/docs/user/tutorials/modelBuilding/Homology/050-volumeScenario.html) and protocol [appendix](https://scipion-em.github.io/docs/release-3.0.0/docs/user/tutorials/modelBuilding/Homology/a070-extractUnitCell.html))

![Extract asymmetric unit (step 2.d)](https://github.com/I2PC/scipion-courses/blob/master/images/Curso_Instruct_workflow_extract_asym_2.png)

***

![Extract asymmetric unit (step 4.a)](https://github.com/I2PC/scipion-courses/blob/master/images/Curso_Instruct_workflow_extract_asym_1.png)