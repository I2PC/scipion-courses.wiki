***
Once we have the refined atomic structure of the human Hgb alpha-subunit, the beta-subunit should being modeled in a similar way. Follow the next workflow steps and repeat the process to generate the structure of the **human Hgb beta-subunit**, highligthed in the general [workflow](general_workflow_beta_subunit) and detailed below. Take into account UniPROTKB sequence IDs and recommendations for the human Hgb beta-subunit in [modeling tutorial](https://scipion-em.github.io/docs/release-3.0.0/docs/user/tutorials/modelBuilding/Homology/070-movingFromSequence.html) and do not forget to validate your structure (validation steps are omitted in this schema).

***
***
![Modeling_beta_subunit](https://github.com/I2PC/scipion-courses/blob/master/images/Curso_Instruct_workflow_beta_subunit_detail.png)


***
***
5. Modeller menu to retrieve human Hgb alpha subunit models based on sequence homology (details in [modeling tutorial](https://scipion-em.github.io/docs/release-3.0.0/docs/user/tutorials/modelBuilding/Homology/070-movingFromSequence.html) and protocol [appendix](https://scipion-em.github.io/docs/release-3.0.0/docs/user/tutorials/modelBuilding/Homology/a110-modelFromTemplate.html))

![Modeller menu (step 6.b)](https://github.com/I2PC/scipion-courses/blob/master/images/Curso_instruct_import_modeller.png)

***
To get the homology model of the haemoglobin beta subunit follow the same steps applied to get the first model of the alpha subunit (Scipion protocol chimerax-model from template. Complete the small form to get access to Modeller:

![Modeller menu (step 6.b)](https://github.com/I2PC/scipion-courses/blob/master/images/Curso_2024/modeller_beta_subunit.png)
***
Once you have the retrieved models, select one of them, for instance #3.2. 
Realize that in this case you are going to have HEME groups also:
![Modeller menu (step 6.b)](https://github.com/I2PC/scipion-courses/blob/master/images/Curso_2024/chimerax_beta_subunit.png)

Complete the model with the HEME group from the atomic structure used as template, and save it in Scipion with the next command lines:

1.- Rename model #3.2 as #4.
* #### rename #3.2 id #4 
2.- Save chain A of the renamed model in tmp folder.
* #### save /tmp/chainA.cif format mmcif models #4
3.- Open saved chain A as model #4; hide the rest of the models and observe that HEME group is still missing.
* #### open /tmp/chainA.cif                                            
4.- Borrow HEME group from template model #2. First select it.                                                              
* #### select #2/A:144
5.- Then save it in tmp folder.
* #### save /tmp/HEME.cif format mmcif models #2 selectedOnly true
5.- Open HEME group as model #5.
* #### open /tmp/HEME.cif
6.- Combine chain A and its respective HEME group (models #4 and #5 to generate model #6).                                          
* #### scipioncombine #4,5 modelid 6
7.- Save this new model #6 as the alpha subunit of the human Haemoglobin.                                        
* #### scipionwrite #6 prefix Hgb_alpha_                              
