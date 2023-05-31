**Introduction to AlphaFold workflow**

* Presentation 
  
  * [Introduction to AlphaFold2 ](https://github.com/I2PC/scipion-courses/blob/master/presentations/Presentation_AlphaFold_2023.zip)


   ![Summary of AlphaFold2 workflow](https://github.com/I2PC/scipion-courses/blob/master/images/Curso_Instruct_alphafold_workflow_1.png) 

* Specimen:
  * [Human ion channel-like protein TACAN](https://scipion-em.github.io/docs/release-3.0.0/docs/user/tutorials/modelBuilding/Alphafold/011-problem2solve.html)

***

* Protocols included in the AlphaFold modeling [workflow](alphafold_modelangelo_workflow_1)
![](https://github.com/I2PC/scipion-courses/blob/master/images/Curso_Instruct_alphafold_10.png)

1. **Import the sequence**: Protocols **1a** and **1b** import the same sequence of TACAN protein. For details look at the [Modeling tutorial](https://scipion-em.github.io/docs/release-3.0.0/docs/user/tutorials/modelBuilding/Homology/040-importInputData.html) and the protocol [appendix](https://scipion-em.github.io/docs/release-3.0.0/docs/user/tutorials/modelBuilding/Homology/a090-importSequence.html)

![Import sequence](https://github.com/I2PC/scipion-courses/blob/master/images/Curso_Instruct_alphafold_workflow_import_sequence.png)

***

2. **Import the atomic structure**: For details look at the [Modeling tutorial](https://scipion-em.github.io/docs/release-3.0.0/docs/user/tutorials/modelBuilding/Homology/070-movingFromSequence.html) and the protocol [appendix](https://scipion-em.github.io/docs/release-3.0.0/docs/user/tutorials/modelBuilding/Homology/a080-importAtomicStructure.html)

![Import structure](https://github.com/I2PC/scipion-courses/blob/master/images/Curso_Instruct_alphafold_workflow_import_structure.png)

***

3. **Import the map**: For details look at the [Modeling tutorial](https://scipion-em.github.io/docs/release-3.0.0/docs/user/tutorials/modelBuilding/Alphafold/040-dockModel.html) and the protocol [appendix](https://scipion-em.github.io/docs/release-3.0.0/docs/user/tutorials/modelBuilding/Homology/a100-importvolume.html)

![Import map](https://github.com/I2PC/scipion-courses/blob/master/images/Curso_Instruct_alphafold_workflow_import_volume.png)

***

4. **AlphaFold prediction of a dimer with ChimeraX Google Colab**: For details look at the [Modeling tutorial](https://scipion-em.github.io/docs/release-3.0.0/docs/user/tutorials/tutorials/modelBuilding/Alphafold/020-initialModel.html) and the protocol [appendix](https://scipion-em.github.io/docs/release-3.0.0/docs/user/tutorials/modelBuilding/Alphafold/a010-alphafoldPredictionProtocol.html)

* NOTE: A Google account is needed

![Prediction monomer](https://github.com/I2PC/scipion-courses/blob/master/images/Curso_Instruct_alphafold_workflow_chimerax_prediction_colab_dimer.png)

***

5. **Change the name of a chain**: For details look at atomstructutils operate protocol [appendix](https://scipion-em.github.io/docs/release-3.0.0/docs/user/tutorials/modelBuilding/Homology/a011-atomStructUtilsOperatorProtocol.html)

![Change name of chain](https://github.com/I2PC/scipion-courses/blob/master/images/Curso_Instruct_alphafold_workflow_atomstruct_1.png)

***

6. **Extract a chain**: For details look at atomstructutils operate protocol [appendix](https://scipion-em.github.io/docs/release-3.0.0/docs/user/tutorials/modelBuilding/Homology/a011-atomStructUtilsOperatorProtocol.html)

![Extract a chain](https://github.com/I2PC/scipion-courses/blob/master/images/Curso_Instruct_alphafold_workflow_atomstruct_2.png)

***

7. **Processing an AlphaFold prediction model**: For details look at the [Modeling tutorial](https://scipion-em.github.io/docs/release-3.0.0/docs/user/tutorials/modelBuilding/Alphafold/030-processModel.html) and the protocol [appendix](https://scipion-em.github.io/docs/release-3.0.0/docs/user/tutorials/modelBuilding/Alphafold/a020-processPredictedProtocol.html)

![Process_prediction](https://github.com/I2PC/scipion-courses/blob/master/images/Curso_Instruct_alphafold_workflow_process.png)

***

8. **Docking an AlphaFold prediction model**: For details look at the [Modeling tutorial](https://scipion-em.github.io/docs/release-3.0.0/docs/user/tutorials/modelBuilding/Alphafold/040-dockModel.html) and the protocol [appendix](https://scipion-em.github.io/docs/release-3.0.0/docs/user/tutorials/modelBuilding/Alphafold/a020-processPredictedProtocol.html)

![Docking_prediction](https://github.com/I2PC/scipion-courses/blob/master/images/Curso_Instruct_alphafold_workflow_docking.png)

***

9. **Rebuild the docked AlphaFold prediction model**: For details look at the [Modeling tutorial](https://scipion-em.github.io/docs/release-3.0.0/docs/user/tutorials/modelBuilding/Alphafold/050-rebuildModel.html) and the protocol [appendix](https://scipion-em.github.io/docs/release-3.0.0/docs/user/tutorials/modelBuilding/Alphafold/a040-rebuildPredictedModelProtocol.html)

![Rebuild](https://github.com/I2PC/scipion-courses/blob/master/images/Curso_Instruct_alphafold_workflow_rebuild.png)

***

10. **Dock and Rebuild the AlphaFold prediction model**: For details look at the [Modeling tutorial](https://scipion-em.github.io/docs/release-3.0.0/docs/user/tutorials/modelBuilding/Alphafold/060-dockAndRebuildModel.html) and the protocol [appendix](https://scipion-em.github.io/docs/release-3.0.0/docs/user/tutorials/modelBuilding/Alphafold/a050-dockAndRebuildProtocol.html)

![Dock and rebuild](https://github.com/I2PC/scipion-courses/blob/master/images/Curso_Instruct_alphafold_workflow_dock_and_rebuild_1.png)

***







