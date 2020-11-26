### Model Building Course Material

* Presentation 
  * [PPT presentation (model building)](Instruct_course_Lisbon_ITQB_september_2019.pptx)
  * [Scipion model building tutorial](https://github.com/I2PC/scipion/wiki/tutorials/tutorial_model_building_basic.pdf)

* Practical work sessions
   1. [Map Preprocessing 1](map_preprocessing)
   1. [Rigid Fitting](https://github.com/I2PC/scipion-courses/wiki/Modeling-practice-2)
   1. [Flexible fitting - validation](https://github.com/I2PC/scipion-courses/wiki/Modeling-practice-3)
   1. [Chain merge & symmetrization](https://github.com/I2PC/scipion-courses/wiki/Modeling-practice-4)
   1. [Analysis: contacts and comparison]

* Data resources and IDs

  * [BlastP (search for homologues)](https://blast.ncbi.nlm.nih.gov/Blast.cgi)
  * Human haemoglobin 
    * 3D map: [emd_3488.map](https://www.ebi.ac.uk/pdbe/entry/emdb/EMD-3488), available directory Data
    * sequence:
      * alpha subunit: UniProt ID [P69905](https://www.uniprot.org/uniprot/P69905) (Homologous sequences: P01958, P01948, P81023, P83134)
      * beta subunit: UniProt ID [P68871](https://www.uniprot.org/uniprot/P68871) (Homologous sequences: P02062, P02057, G1U9Q8, P83133)
    * PDB reference: [1pbx](http://www.ebi.ac.uk/pdbe/entry/pdb/1pbx) (antartic fish: Pagothenia bernacchii)

* [Coot Tutorial](coot_tutorial) 
    * [3D map](coot_tutorial.mtz)
    * [atomic model](coot_tutorial.pdb)

* [ChimeraX Tutorial](https://www.cgl.ucsf.edu/chimerax/docs/quickstart/index.htmll) 

* [EMDB submission  link](https://deposit-pdbe.wwpdb.org/deposition/) 
    * [Haemoglobin in PDB: ID 5ni1](https://www.rcsb.org/structure/5NI1)
        * [Haemoglobin PDB full validation report](https://files.rcsb.org/pub/pdb/validation_reports/ni/5ni1/5ni1_full_validation.pdf)

* [Contacts AD type V (Zhou)](adv_zhou_contacts.pdf)

======
======
11:00
1. Introduction to Model building (Marta), present model building 
1. Problem to solve: Hemoglobin (Marta), present tutorial data and aim
11:30
---
1. Kahoot 000
SCIPION
1. Import volume and sequence  data (Roberto)
1. 3D Map preprocessing (sharpening, unit cell) (Roberto)
13:00

14:00
1. Structure Prediction by Sequence Homology. Searching for Homologues (web site) (Roberto)
1. import reference atom struct
1, kahoot 100 
15:00
1. Moving from sequence to atomic structure scenario chimera modeller (Marta) 
1. Merging 3D Maps and Atomic Structures: Rigid Fitting (Marta)
1. kahoot 200
16:00

16:30
1. extra tutorial coot (Roberto)
1. Refinement: Flexible fitting (Roberto), coot, refmac
in each step validate 
(refmac if needed)
1. real space refine (tomorrow?)
1. Structure validation and comparison(Marta)(tomorrow?)
18:30

9:00
1. Building the unit cell (Marta) use our very own beta
1. The whole macromolecule (Marta)
1, EMDB (Marta)
11:00

11:30
1. contacts (Roberto)
1. Subunidad beta (work by yourself) 
1. survey?
13:00

-
-
-
====