* Here we are going to compare the different types of predictions by AlphaFold, Modelangelo and homology modeling with the submitted structure of the human hemoglobin  with PDB ID 5ni1.

1. **Import the published atomic structure**: [5ni1](https://www.rcsb.org/structure/5ni1)
For details look at the [Modeling tutorial](https://scipion-em.github.io/docs/release-3.0.0/docs/user/tutorials/modelBuilding/Homology/070-movingFromSequence.html) and the protocol [appendix](https://scipion-em.github.io/docs/release-3.0.0/docs/user/tutorials/modelBuilding/Homology/a080-importAtomicStructure.html)

![Import 5ni1](https://github.com/I2PC/scipion-courses/blob/master/images/Curso_2024/5ni1_structure.png)

***
2. **Comparison among the published structure 5NI1 and AlphaFold, ModelAngelo and the homology modeling  predictions**: For details look at the [appendix](https://scipion-em.github.io/docs/release-3.0.0/docs/user/tutorials/modelBuilding/Homology/a020-chimeraOperate.html)

Compare structures with ![ChimeraX- operate protocol](https://github.com/I2PC/scipion-courses/blob/master/images/Curso_2024/structure_comparison_protocol.png):

![Triple comparison](https://github.com/I2PC/scipion-courses/blob/master/images/Curso_Instruct_alphafold_modelangelo_comparison_3.png)


Recommended actions:
1.- Align the AlphaFold prediction to the published structure:
* #### mmaker #3 to #2
2.- Make movements easier with:
* #### ~cofr
3.- Select the same part of the structure:
* #### sel #2/B:320-334
* #### sel #3/B:320-334
* #### sel #4/Ae:225-240
4.- At the end save session:
* #### scipionss

You should see something like this:

![](https://github.com/I2PC/scipion-courses/blob/master/images/Curso_Instruct_alphafold_modelangelo_comparison_4.png)

***

7. **Superposition of one structure to other**: For details look at the [appendix](https://scipion-em.github.io/docs/release-3.0.0/docs/user/tutorials/modelBuilding/Homology/a150-superposePdbsProtocol.html)

***

7b. **Superposition of ModelAngelo prediction to 7F3U structure**

![ModelAngelo vs. 7F3U](https://github.com/I2PC/scipion-courses/blob/master/images/Curso_Instruct_alphafold_modelangelo_comparison_5.png)

***

7c. **Superposition of AlphaFold prediction to 7F3U structure**

![AlphaFold vs. 7F3U](https://github.com/I2PC/scipion-courses/blob/master/images/Curso_Instruct_alphafold_modelangelo_comparison_6.png)

