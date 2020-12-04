### Image Processing for Single Particle Analysis

* **Theory**. Although not necessary for performing the practice, you may find useful the following theoretical explanations about the operations being performed:
      [Slides](http://i2pc.es/coss/Docencia/ImageProcessing/imageProcessingInEM.pdf)

   1. [Basic image processing operations](https://www.youtube.com/watch?v=cdIuLguRi8Q&list=PLQjWIcrmtc4JjyC-_BM99_XW-VsDa4_i3&index=31)
   1. [Micrograph acquisition and related ideas](https://www.youtube.com/watch?v=F3Uslh3v9J8&list=PLQjWIcrmtc4JjyC-_BM99_XW-VsDa4_i3&index=32)
   1. [Particle selection and pruning](https://www.youtube.com/watch?v=yVFvN2T_soQ&list=PLQjWIcrmtc4JjyC-_BM99_XW-VsDa4_i3&index=33)
   1. [Initial volume](https://www.youtube.com/watch?v=jzEXzW3VB1w&list=PLQjWIcrmtc4JjyC-_BM99_XW-VsDa4_i3&index=34)
   1. [Random Conical Tilt](https://www.youtube.com/watch?v=Nl934DTe8Xk&list=PLQjWIcrmtc4JjyC-_BM99_XW-VsDa4_i3&index=35)
   1. [3D Reconstruction](https://www.youtube.com/watch?v=taCREkFAPoE&list=PLQjWIcrmtc4JjyC-_BM99_XW-VsDa4_i3&index=36)
   1. [Validation](https://www.youtube.com/watch?v=gglZdNEskJs&list=PLQjWIcrmtc4JjyC-_BM99_XW-VsDa4_i3&index=37)
   1. [3D Heterogeneity](https://www.youtube.com/watch?v=MOMpQidqYco&list=PLQjWIcrmtc4JjyC-_BM99_XW-VsDa4_i3&index=38)
   1. [Resolution](https://www.youtube.com/watch?v=Bs4Ygpo9kLU&list=PLQjWIcrmtc4JjyC-_BM99_XW-VsDa4_i3&index=39)

* **Practice**. For the practical work, we will use a few micrographs of apoferritin to reconstruct a 3A resolution structure of this macromolecule. If you have your own machine, you will need to install [Scipion3](http://scipion.i2pc.es/) with the Xmipp, Cistem, Relion, Sphire, GCTF, and CryoSparc plugins (you will need to install the CryoSparc binaries before installing the plugin). You will find an explanation of the different parts of the workflow at:
   1. [From movies to micrographs](https://www.youtube.com/watch?v=O1sBrJbKh7I&list=PLQjWIcrmtc4JjyC-_BM99_XW-VsDa4_i3&index=26)
   1. [From micrographs to particles](https://www.youtube.com/watch?v=eVjQoZ8eohw&list=PLQjWIcrmtc4JjyC-_BM99_XW-VsDa4_i3&index=27)
   1. [From particles to initial volume](https://www.youtube.com/watch?v=ppZXg4B7Q7U&list=PLQjWIcrmtc4JjyC-_BM99_XW-VsDa4_i3&index=28)
   1. [Particle classification and structure refinement](https://www.youtube.com/watch?v=ial95OZJXU0&list=PLQjWIcrmtc4JjyC-_BM99_XW-VsDa4_i3&index=29)
   1. [Map enhancement](https://www.youtube.com/watch?v=d2Lm2H0T7cc&list=PLQjWIcrmtc4JjyC-_BM99_XW-VsDa4_i3&index=30)

### Model Building Course Material

* Presentation 
  * [PPT presentation (model building)](https://github.com/I2PC/scipion-courses/blob/master/presentations/Instruct_virtual_course_on_Single_Particle_Analysis_by_CryoEM_2020.zip)
  * [Scipion model building tutorial](https://github.com/I2PC/scipion/wiki/tutorials/tutorial_model_building_basic.pdf)

* Practical working sessions ([General modeling workflow](https://github.com/I2PC/scipion-courses/wiki/General-workflow))
   1. [Map Preprocessing](map_preprocessing)
   1. [From sequence to Model](https://github.com/I2PC/scipion-courses/wiki/From_sequence_to_model)
   1. [Rigid Fitting](Rigid_fitting)
   1. [Flexible fitting - validation](Flexible_fitting_validation)
   1. [Chain merge & symmetrization](Chain_merge_symmetrization)
   1. [Analysis: contacts](Analysis_contacts)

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

* [ChimeraX Tutorial](https://www.cgl.ucsf.edu/chimerax/docs/quickstart/index.html) 

* [EMDB submission  link](https://deposit-pdbe.wwpdb.org/deposition/) 
    * [Haemoglobin in PDB: ID 5ni1](https://www.rcsb.org/structure/5NI1)
        * [Haemoglobin PDB full validation report](https://files.rcsb.org/pub/pdb/validation_reports/ni/5ni1/5ni1_full_validation.pdf)

* [Contacts AD type V (Zhou)](adv_zhou_contacts.pdf)



09:30
* Introduction to Model building (Marta), present model building 
* Problem to solve: Hemoglobin (Marta), present tutorial data and aim


10:00
* Kahoot 000 (Roberto) (15m)


10:15
* Map Preprocessing (Roberto) (30m)

10:45
* From sequence to Model (Roberto) (25m)

11:10
* Rigid Fitting (Marta) (20m)

11:30
* Flexible fitting manual vs automatic (Roberto)
* coot tutorial (Roberto) (20m)
* Flexible Fit manual (coot)  (Roberto) (20m)
* Flexible Fit manual (automatic)  (Marta) (15m)
12:20
LUNCH

13:30

* Validation (Marta)(15m)
* Comparison (Marta) (15m)
* Review Kahoot (TOBEDONE)
14:30

