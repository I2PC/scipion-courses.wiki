Modeling workflow to fit the first model of the alpha subunit of the human haemoglobin to the map asymmetric unit (middle part of the [alpha subunit modeling workflow](alpha_subunit_modeling_workflow)):


![Rigid fitting section](https://github.com/I2PC/scipion-courses/blob/master/images/Curso_Instruct_workflow_alpha_middle.png)

***


1. Step **7a**: Fitting with Phenix dock in map protocol  (details in p. 44-46 and Appendix 25 of the [modeling tutorial](https://github.com/I2PC/scipion/wiki/tutorials/tutorial_model_building_basic.pdf))


![Phenix dock in map (step 7.a)](https://github.com/I2PC/scipion-courses/blob/master/images/Curso_Instruct_dockinmap.png)

***

2. Step **8a**: Completing fitting (if needed) with ChimeraX rigid fit protocol (details in p. 46-50 and Appendix 7 of the [modeling tutorial](https://github.com/I2PC/scipion/wiki/tutorials/tutorial_model_building_basic.pdf))

![ChimeraX rigid fit (step 8.a)](https://github.com/I2PC/scipion-courses/blob/master/images/Curso_Instruct_chimerarigidfit.png)

***


***
Once ChimeraX GUI is opened:
> Go to **Tools** -> **Sequence** -> **Modeller Comparative**
***

At this point wait for a while until the retrieved models appear.
***
Once you have the retrieved models, select one of them, for instance #3.2. Complete the model with the HEME group from the atomic structure used as template, and save it in Scipion with the next command lines:
*  rename #3.2 id #4
*  save /tmp/chainA.cif format mmcif models #4 
*  open /tmp/chainA.cif
*  select #2/A:144
*  save /tmp/HEME.cif format mmcif models #2 selectedOnly true
*  open /tmp/HEME.cif
*  scipioncombine #4,5
*  scipionwrite #6 prefix Hgb_alpha_

***
