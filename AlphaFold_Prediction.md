**Getting the initial model with AlphaFold**


![Summary of AlphaFold2 workflow](https://github.com/I2PC/scipion-courses/blob/master/images/Curso_2024/alphafold_1.png) 

* Presentation 

 * [Introduction to AlphaFold](https://github.com/I2PC/scipion-courses/blob/master/presentations/Introduction_to_AlphaFold_2024.zip)

  * [Alphafold 3](https://alphafoldserver.com) (access the server in AWS not in your computer)

     * [Here](https://www.nature.com/articles/s41586-024-07487-w) you can find the advantages of AlphaFold 3 over previous versions
     * Alphafold server [form](alphafold_form) completed with the alpha and beta subunits of the hemoglobin
     * Expected [results](alphafold_results)
     * Models [displayed](chimerax_alphafold) with chimerax after running "matchmaker #!2-5 to #1"; alphafold colors running "color by bfactor palette alphafold"
 


![Import Alphafold results](https://github.com/I2PC/scipion-courses/blob/master/images/1000_import_alpha.png?raw=true)
<!--
* You can download AlphaFold predictions with SCIPION directly from the EBI AlphaFOld Database (AFDB): prediction:
   ![alphafold in chimerax](https://github.com/I2PC/scipion-courses/blob/master/images/Curso_2024/alphafold_EBI_download.png). 

   
* Alphafold 3 code is released we will access directly through the protocol of ChimeraX chimerax -alphafold prediction:
   ![alphafold in chimerax](https://github.com/I2PC/scipion-courses/blob/master/images/Curso_2024/alphafold_chimerax.png). 


* The ChimeraX GUI gives you also the option of downloading structures from the AFDB (AlphaFold Data Base) and ESMFold and predictions as well (Tools -> Structure prediction -> AlphaFold).
* NOTE: The initial processing of AlphaFold predictions can be accomplished with specific [Phenix protocols](Phenix_protocol_to_process_AlphaFold_predictions)
* NOTE: Backup link to [alphafold 2](https://colab.research.google.com/github/deepmind/alphafold/blob/main/notebooks/AlphaFold.ipynb)

-->