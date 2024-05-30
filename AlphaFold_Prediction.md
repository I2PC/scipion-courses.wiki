**Getting the initial model with AlphaFold**


![Summary of AlphaFold2 workflow](https://github.com/I2PC/scipion-courses/blob/master/images/Curso_2024/alphafold_1.png) 

* Presentation 

 * [Introduction to AlphaFold](https://github.com/I2PC/scipion-courses/blob/master/presentations/Introduction_to_AlphaFold_2024.zip)

  * [Alphafold 3](https://golgi.sandbox.google.com/about)

     * Alphafold server [form](alphafold_form) completed
     * Expected [results](alphafold_results)
 


   
* Specimen:
  * [Human ion channel-like protein TACAN](https://scipion-em.github.io/docs/release-3.0.0/docs/user/tutorials/modelBuilding/Alphafold/011-problem2solve.html)

***

* Protocols included in the AlphaFold & Modelangelo modeling [workflow](alphafold_modelangelo_workflow_1)

![](https://github.com/I2PC/scipion-courses/blob/master/images/Curso_Instruct_alphafold_10.png)

1. **Import the sequence**: Protocols **1a** and **1b** import the same sequence of TACAN protein. For details look at the [Modeling tutorial](https://scipion-em.github.io/docs/release-3.0.0/docs/user/tutorials/modelBuilding/Homology/040-importInputData.html) and the protocol [appendix](https://scipion-em.github.io/docs/release-3.0.0/docs/user/tutorials/modelBuilding/Homology/a090-importSequence.html)

![Import HUMAN_TACAN sequence](https://github.com/I2PC/scipion-courses/blob/master/images/Curso_Instruct_alphafold_workflow_import_sequence.png)
***
2. **Getting AlphaFold predictions**: For details look at the [Modeling tutorial](https://scipion-em.github.io/docs/release-3.0.0/docs/user/tutorials/tutorials/modelBuilding/Alphafold/020-initialModel.html) and the protocol [appendix](https://scipion-em.github.io/docs/release-3.0.0/docs/user/tutorials/modelBuilding/Alphafold/a010-alphafoldPredictionProtocol.html)

***
2a. Downloading of **AlphaFold prediction from** [AlphaFold Protein Structure Database](https://alphafold.ebi.ac.uk/): Monomer of HUMAN_TACAN protein.

![Prediction monomer](https://github.com/I2PC/scipion-courses/blob/master/images/Curso_Instruct_alphafold_prediction_monomer_TACAN.png)

***
2b. **AlphaFold prediction of the HUMAN_TACAN protein dimer** using Google Colab and Chimera21 Jupiter notebook: 

* **NOTE: A Google account is needed**

![Prediction dimer](https://github.com/I2PC/scipion-courses/blob/master/images/Curso_Instruct_alphafold_prediction_dimer_TACAN.png)


You should see something like this:

![Prediction dimer](https://github.com/I2PC/scipion-courses/blob/master/images/Curso_Instruct_alphafold_prediction_dimer_TACAN_2.png)

This prediction can be compared [with the published structure and with the ModelAngelo prediction]( Comparison_between_AlphaFold_and_ModelAngelo_predictions)
***



* NOTE: The initial processing of AlphaFold predictions can be accomplished with specific [Phenix protocols](Phenix_protocol_to_process_AlphaFold_predictions)