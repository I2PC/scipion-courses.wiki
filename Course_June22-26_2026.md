## Model Building

![Summary:](https://github.com/I2PC/scipion-courses/blob/master/images/Curso_2024/cartel_inicial.png)  

## Model Building Agenda 
### June 24th
   * 14:00 - 14:45: [General introduction to model building in cryo-EM](https://github.com/I2PC/scipion-courses/blob/master/presentations/I2PC-INSTRUCT_Course_Introduction_to_Model_building_2026.pdf) (M)
      * Example 1: Naive model with [Coot](model_with_coot) 
   * 14:45 - 15:15: Introduction to the [data](human_haemoglobin) used in the practical sessions (human_haemoglobin) (details [here](https://scipion-em.github.io/docs/release-3.0.0/docs/user/tutorials/modelBuilding/Homology/020-problem2solve.html)) (M)
      * Review Kahoot [students](https://kahootparticipant.onrender.com/), [teacher](https://kahootclone-nnao.onrender.com/services/) (R 000)
   * 15:15:16:00 
        * [Homology modeling workflow](https://github.com/I2PC/scipion-courses/wiki/General-workflow) (R)
        * [Import map and sequence](import_map_and_sequence). [Input data](https://scipion-em.github.io/docs/release-3.0.0/docs/user/tutorials/modelBuilding/Homology/030-inputDataDescription.html) (R)
        * [Map preprocessing](map_preprocessing_2) (M)
     #### TAKE HOME MESSAGE: Try to improve the visual aspect of your map in terms of connectivity and/or details before tracing it.
   * 16:00 - 16:30: coffee break
   * 16:30 - 17:30: Getting a first estimate of the model "de novo" ([AlphaFold](AlphaFold_Prediction) & [ModelAngelo](ModelAngelo_Prediction)) and by [sequence homology](https://github.com/I2PC/scipion-courses/wiki/From_sequence_to_model). (R-R-M)
     #### TAKE HOME MESSAGE: Use the structure of a good homologous sequence if you have it, otherwise try ModelAngelo if your map's resolution is good enough, alternatively try to predict the structure with AlphaFold. Remember to double check the model with the experimental data. (Note: may times using the tree approaches in parallel is the right option.)
   * 17:30: End of the day

### June 25th
   * 09:30-09:45: Review yesterday's work (R)
   * 09:45-10:30: Structure analysis: [Structure comparison](Comparison_among_predictions) (M)
   * 10:30-11:00: [Rigid Fitting of Initial Models](https://github.com/I2PC/scipion-courses/wiki/Rigid_fitting) (R)
   * 11:00-11:30: Coffee break
   * 11:30-13:00: [Flexible fitting (Coot)](Flexible_fitting) and [Validation](Validation)
      * 11:30-12:15 [Coot Tutorial](coot_tutorial) (R)
      * 12:15-13:00: [Flexible fitting (Phenix & Refmac)](Flexible_fitting) and [Validation](Validation) (M-M)
   * 13:00-14:00: Lunch Break
      * 14:00-15:00: [Flexible fitting (Phenix & Refmac)](Flexible_fitting) and [Validation](Validation) (M-M) (cont)
      * 15:00-15:30: Review Kahoot [students](https://kahootparticipant.onrender.com/), [teacher](https://kahootclone-nnao.onrender.com/services/) (R: 0001 - revision)
   * 15:30-16:00: [Model building of human Hgb beta subunit](Model_building_of_human_Hgb_beta_subunit) (R-M)
   * 16:00-16:30: Coffee break
   * 16:30-17:00: [Model building of human Hgb beta subunit](Model_building_of_human_Hgb_beta_subunit) (R-M) (cont)
   * 17:00-17:30 Building the model of the whole protein
      * [Chain merge & symmetrization](Chain_merge_symmetrization) (R)
   * 17:30:End of the day
     #### TAKE HOME MESSAGE: Models are always wrong... but some are useful.

### June 26th
   * 09:30-09:45: Review yesterday's work (R)
   * 9:45-10:00: [Submission of structures to EMDB](submission). Understanding the validation report: [2026 UPDATED Haemoglobin PDB full validation report](https://github.com/I2PC/scipion-courses/blob/master/other_additional_materials/5ni1_full_validation_anotated_2026.pdf);     [2022 Haemoglobin PDB full validation report WITH NOTES](https://github.com/I2PC/scipion-courses/blob/master/other_additional_materials/5ni1_full_validation_anotated.pdf) (R)
      * [Comparison validation scores PDB structure](Comparison_validation_scores)(M)
   * 10:00-11:00: Structure analysis: [chain contacts](Analysis_contacts)  Structural search with [DALI](http://ekhidna2.biocenter.helsinki.fi/dali/) Structural search with [FOLDSEEK](https://search.foldseek.com/search) (M)
   * 11:00-11:30: Coffee break
   * 11:30-13:00: AI new developments (M)
     * Introduction to protein design
     * Example with [CARBonAra](carbonara)
   * 13:00-13:00: [Course Questionnaire]( https://forms.gle/8UGgZBRxqJkbWcjP9) (R)
   * 13:00-14:00: Lunch 
   * 14:00:  End of the Course 
   * XX:XX:       * Review Kahoot [students](https://kahootparticipant.onrender.com/), [teacher](https://kahootclone-nnao.onrender.com/services/) (R: Review Model Building)


***
### Course Material

* Presentations 
  * [Introduction to Model Building](https://github.com/I2PC/scipion-courses/blob/master/presentations/Presentation_model_building_2023.zip)
  * [Introduction to AlphaFold2](https://github.com/I2PC/scipion-courses/blob/master/presentations/Presentation_AlphaFold_2023.zip)
  * [Introduction to ModelAngelo](https://github.com/I2PC/scipion-courses/blob/master/presentations/Presentation_ModelAngelo_2023.zip)
  * Scipion model building tutorials:
    1. [Build initial model by Homology](https://scipion-em.github.io/docs/release-3.0.0/docs/user/tutorials/modelBuilding/Homology/index.html)
    1. [Build initial model with AlphaFold](https://scipion-em.github.io/docs/release-3.0.0/docs/user/tutorials/modelBuilding/Alphafold/index.html)
    1. [Build initial model with ModelAngelo](https://scipion-em.github.io/docs/release-3.0.0/docs/user/tutorials/modelBuilding/ModelAngelo/index.html)
  * Specimens:
    1. [Human haemoglobin](https://scipion-em.github.io/docs/release-3.0.0/docs/user/tutorials/modelBuilding/Homology/020-problem2solve.html)
    2. [Human ion channel-like protein TACAN](https://scipion-em.github.io/docs/release-3.0.0/docs/user/tutorials/modelBuilding/Alphafold/011-problem2solve.html) 

* Practical working sessions: 
  1. [Homology modeling workflow](https://github.com/I2PC/scipion-courses/wiki/General-workflow)
  1. [AlphaFold & ModelAngelo modeling workflow](alphafold_and_modelangelo_workflow)


### Data resources and IDs
  * [How to access to the remote desktop](Intro_to_AWS)
  * [BlastP (search for homologues)](https://blast.ncbi.nlm.nih.gov/Blast.cgi?PROGRAM=blastp&PAGE_TYPE=BlastSearch&LINK_LOC=blasthome)
  * Human haemoglobin 
    * 3D map: [emd_3488.map](https://www.ebi.ac.uk/emdb/EMD-3488), available directory Data
    * sequence:
      * alpha subunit: UniProt ID [P69905](https://www.uniprot.org/uniprot/P69905) (Homologous sequences: P01958, P01948, P81023, P83134)
      * beta subunit: UniProt ID [P68871](https://www.uniprot.org/uniprot/P68871) (Homologous sequences: P02062, P02057, G1U9Q8, P83133)
    * PDB reference: [1pbx](http://www.ebi.ac.uk/pdbe/entry/pdb/1pbx) (antartic fish: Pagothenia bernacchii)

  * Human ion channel-like protein TACAN
    * 3D map: [emd-31482.map](https://www.ebi.ac.uk/emdb/EMD-31482), available directory Data
    * sequence:
      * UniProt ID [Q9BXJ8](https://www.uniprot.org/uniprot/Q9BXJ8)

* [Coot Tutorial](coot_tutorial) 
    * [3D map](coot_tutorial.mtz)
    * [atomic model](coot_tutorial.pdb)

* [ChimeraX Tutorial](https://www.cgl.ucsf.edu/chimerax/docs/quickstart/index.html) 

* [EMDB submission  link](https://deposit-pdbe.wwpdb.org/deposition/) 
    * [Haemoglobin in PDB: ID 5ni1](https://www.rcsb.org/structure/5NI1)
        * [Haemoglobin PDB full validation report](https://files.rcsb.org/validation/view/5ni1_full_validation.pdf)

* [Contacts AD type V (Zhou)](adv_zhou_contacts.pdf)
