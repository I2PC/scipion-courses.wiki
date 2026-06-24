**1.- Get the initial model looking for homologous proteins**

   Basics in homology modeling: We need look for a template to provide the structure to borrow and build a MSA to stablish the best sequence correlation between template and target. 

  ![](https://github.com/I2PC/scipion-courses/blob/master/images/Curso_Instruct_homology_workflow_2a.png) 

  ![](https://github.com/I2PC/scipion-courses/blob/master/images/Curso_Instruct_homology_workflow_2b.png) 

  ![](https://github.com/I2PC/scipion-courses/blob/master/images/Curso_Instruct_homology_workflow_2c.png) 

***
**Modeling workflow** to get the first model of the alpha subunit of the human haemoglobin using a sequence homologous template (upper part of the [alpha subunit modeling workflow](alpha_subunit_modeling_workflow)):

 ![From sequence to model section](https://github.com/I2PC/scipion-courses/blob/master/Images_course_2026/workflow_homology_modeling.png)

**IMPORTANT: Skeep step 5.b if you are using ChimeraX 1.7 (your case)**

Auxiliary information

| Specimen     | PDB  | UniProt    | EMDB   |
| ------------ |:-----| :----------| ------:| 
| HEMOBLOGIN   | 1PBX (fish)| P69905 (human) | 3488 (human)|

***

**If after completing this exercise you would like to do some practice on your own:**


Modeling workflow to get the first model of the alpha subunit of the human haemoglobin using a sequence homologous template and **several sequences to improve the sequence alignment** (upper part of the [alpha subunit modeling workflow](alpha_subunit_modeling_workflow)):



![From sequence to model section](https://github.com/I2PC/scipion-courses/blob/master/images/Curso_Instruct_workflow_alpha_sub_upper.png)
Steps **5b**, **5c**, **5d**  and **5e**: Import additional sequences to prepare your sequence alignment (details in [modeling tutorial](https://scipion-em.github.io/docs/release-3.0.0/docs/user/tutorials/modelBuilding/Homology/070-movingFromSequence.html) and protocol [appendix](https://scipion-em.github.io/docs/release-3.0.0/docs/user/tutorials/modelBuilding/Homology/a090-importSequence.html)). Step **6a**: ChimeraX model_from_template protocol to get the first approximation to the atomic structure of the human Hgb alpha subunit (details in [modeling tutorial](https://scipion-em.github.io/docs/release-3.0.0/docs/user/tutorials/modelBuilding/Homology/070-movingFromSequence.html) and protocol [appendix](https://scipion-em.github.io/docs/release-3.0.0/docs/user/tutorials/modelBuilding/Homology/a110-modelFromTemplate.html))

***


1. Step **1b**: Import human haemoglobin alpha subunit sequence (details in [modeling tutorial](https://scipion-em.github.io/docs/release-3.0.0/docs/user/tutorials/modelBuilding/Homology/040-importInputData.html) and protocol [appendix](https://scipion-em.github.io/docs/release-3.0.0/docs/user/tutorials/modelBuilding/Homology/a090-importSequence.html))


![Import human haemoglobin alpha subunit sequence (step 1.b)](https://github.com/I2PC/scipion-courses/blob/master/images/Curso_Instruct_import_sequence.png)

***

2. Step **5a**: Import atomic structure to be used as model template (details in [modeling tutorial](https://scipion-em.github.io/docs/release-3.0.0/docs/user/tutorials/modelBuilding/Homology/070-movingFromSequence.html) and protocol [appendix](https://scipion-em.github.io/docs/release-3.0.0/docs/user/tutorials/modelBuilding/Homology/a080-importAtomicStructure.html))

![Import atomic structure (step 5.a)](https://github.com/I2PC/scipion-courses/blob/master/images/Curso_Instruct_import_pdb.png)


***
<!--
3. Step **5b**: Correction of the atomic structure sequence to be used as model template (not needed in chimera 1.7). Use of chimerax-operate protocol [appendix](https://scipion-em.github.io/docs/release-3.0.0/docs/user/tutorials/modelBuilding/Homology/a020-chimeraOperate.html))

![Correction of atomic structure (step 5.a)](https://github.com/I2PC/scipion-courses/blob/master/Images_course_2026/chimerax_operate_form.png)

***
![ChimeraX GUI](https://github.com/I2PC/scipion-courses/blob/master/Images_course_2026/chimerax_operate_commands.png)
***

****ChimeraX command lines****: 

1.- Select the residue at position 0 in chain A of model #2:
* #### sel #2/A:0

2.- Remove it:
* ### del sel

3.- Save the corrected structure:
* ### scipionwrite #2 prefix deleted_X_
***
-->
4. Step **6a**: ChimeraX model_from_template protocol to get the first approximation to the atomic structure of the human Hgb alpha subunit (details in [modeling tutorial](https://scipion-em.github.io/docs/release-3.0.0/docs/user/tutorials/modelBuilding/Homology/070-movingFromSequence.html) and protocol [appendix](https://scipion-em.github.io/docs/release-3.0.0/docs/user/tutorials/modelBuilding/Homology/a110-modelFromTemplate.html))

**IMPORTANT: If you are using ChimeraX 1.7 (your case), replace 5.b by 5.a**

![Model_from_template protocol (step 6.a)](https://github.com/I2PC/scipion-courses/blob/master/Images_course_2026/chimerax_model_from_template_form.png)

***
Once ****ChimeraX GUI**** is opened:
> Go to **Tools** -> **Sequence** -> **Modeller Comparative**
***

5. Modeller menu to retrieve human Hgb alpha subunit models based on sequence homology (details in [modeling tutorial](https://scipion-em.github.io/docs/release-3.0.0/docs/user/tutorials/modelBuilding/Homology/070-movingFromSequence.html) and protocol [appendix](https://scipion-em.github.io/docs/release-3.0.0/docs/user/tutorials/modelBuilding/Homology/a110-modelFromTemplate.html))

![Modeller menu (step 6.a)](https://github.com/I2PC/scipion-courses/blob/master/images/Curso_instruct_import_modeller.png)

***
At this point ****wait for a while**** until the retrieved models appear.
***
Once you have the retrieved models, select one of them, for instance #3.2. Complete the model with the HEME group from the atomic structure used as template, and save it in Scipion with the next command lines:

1.- Rename model #3.2 as #4.
* #### rename #3.2 id #4 

Does model #4 have HEM group?
###
If YES:
###
2.- Save chain A with HEM group:
* ### scipionwrite #4 prefix Hgb_alpha_
###
If NOT:
###
2.- Save chain A of the renamed model in tmp folder.
* #### save /tmp/chainA.cif format mmcif models #4
3.- Open saved chain A as model #4; hide the rest of the models and observe that HEME group is still missing.
* #### open /tmp/chainA.cif                                            
4.- Borrow HEME group from template model #2. First select it.                                                              
* #### select #2/A:144      (or B:/148)
5.- Then save it in tmp folder.
* #### save /tmp/HEME.cif format mmcif models #2 selectedOnly true
5.- Open HEME group as model #5.
* #### open /tmp/HEME.cif
6.- Combine chain A and its respective HEME group (models #4 and #5 to generate model #6).                                          
* #### scipioncombine #4,5 
7.- Save this new model #6 as the alpha subunit of the human Haemoglobin.                                        
* #### scipionwrite #6 prefix Hgb_alpha_                              

ALTERNATIVE TO COMMANDS 1-7:

* #### rename #3.2 id #4
* #### select #4
* #### select add #2/A:144
* #### delete ~ sel
* #### combine #2,4 modelid 10
* #### scipionwrite #10 prefix Hgb_alpha_

QUIZ: Is the result identical to the previous one? Answer this question after running the next step of the workflow (**6c**).

***

6. Step **6c**: Recovering of previous ChimeraX session (details in [modeling tutorial](https://scipion-em.github.io/docs/release-3.0.0/docs/user/tutorials/modelBuilding/Homology/070-movingFromSequence.html) and protocol [appendix](https://scipion-em.github.io/docs/release-3.0.0/docs/user/tutorials/modelBuilding/Homology/a030-chimeraRestoreSession.html))

![Recover session (step 6.c)](https://github.com/I2PC/scipion-courses/blob/master/images/Curso_Instruct_recoversession.png)


#### NOTE: homologous sequences can be obtained using [BLAST](https://blast.ncbi.nlm.nih.gov/Blast.cgi?PROGRAM=blastp&PAGE_TYPE=BlastSearch&LINK_LOC=blasthome)