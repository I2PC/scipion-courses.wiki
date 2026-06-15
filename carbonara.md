****CARBonAra in Protein Design: Predicting sequence from carbon skeleton****

***


1. Step **1**: Import human haemoglobin atom structure using the protocol import atomic structure [appendix](https://scipion-em.github.io/docs/release-3.0.0/docs/user/tutorials/modelBuilding/Homology/a080-importAtomicStructure.html))


![Import human haemoglobin atomic structure (step 1)](https://github.com/I2PC/scipion-courses/blob/master/Images_course_2026/import_atom_struct_5ni1.png)

***

2. Step **2**: Extract chain A using the protocol chimerax operate [appendix](https://scipion-em.github.io/docs/release-3.0.0/docs/user/tutorials/modelBuilding/Homology/a020-chimeraOperate.html))

![Import atomic structure (step 2)](https://github.com/I2PC/scipion-courses/blob/master/Images_course_2026/chimerax_operate_extract_chain_A.png)

****ChimeraX command lines****: 

1.- Select everything except the chain A of model #2:
* ### sel ~ #2/A

2.- Remove it:
* ### del sel

3.- Mutate all resiudes to Gly:
* ### swapaa #2/A  gly 

4.- Save the structure of chain A:
* ### scipionwrite #2 prefix Hgb_chainA_
***
![Import atomic structure (step 2)](https://github.com/I2PC/scipion-courses/blob/master/Images_course_2026/Hgb_chainA_mutated_to_Gly.png)

***
3. Step **3**: Correction of the atomic structure sequence to be used as model template. Use of chimerax-operate protocol [appendix](https://scipion-em.github.io/docs/release-3.0.0/docs/user/tutorials/modelBuilding/Homology/a020-chimeraOperate.html))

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
