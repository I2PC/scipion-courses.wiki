* Here we are going to compare the different types of predictions by AlphaFold, Modelangelo and homology modeling with the submitted structure of the human hemoglobin  with PDB ID 5ni1.

1. **Import the published atomic structure**: [5ni1](https://www.rcsb.org/structure/5ni1)
For details look at the [Modeling tutorial](https://scipion-em.github.io/docs/release-3.0.0/docs/user/tutorials/modelBuilding/Homology/070-movingFromSequence.html) and the protocol [appendix](https://scipion-em.github.io/docs/release-3.0.0/docs/user/tutorials/modelBuilding/Homology/a080-importAtomicStructure.html)

![Import 5ni1](https://github.com/I2PC/scipion-courses/blob/master/images/Curso_2024/5ni1_structure.png)

***
2. **Comparison among the published structure 5NI1 and AlphaFold, ModelAngelo and the homology modeling  predictions**: For details look at the [appendix](https://scipion-em.github.io/docs/release-3.0.0/docs/user/tutorials/modelBuilding/Homology/a020-chimeraOperate.html)

Compare structures with: ![ChimeraX- operate protocol](https://github.com/I2PC/scipion-courses/blob/master/images/Curso_2024/structure_comparison_protocol.png):




Recommended actions:
1.- Align any prediction to the published structure:
* #### mmaker #put_here_modelId to #2/A
2.- Make movements easier with:
* #### ~cofr
3.- Select the same part of the structure:
* #### sel #2/A:46-75
4.- At the end save session:
* #### scipionss

You should see something like this:

![](https://github.com/I2PC/scipion-courses/blob/master/images/Curso_2024/comparacion_estructuras.png)

***

**Another way of superposing and comparing structures:**

1. **Superposition of one structure to other**: For details look at the [appendix](https://scipion-em.github.io/docs/release-3.0.0/docs/user/tutorials/modelBuilding/Homology/a150-superposePdbsProtocol.html)

***

2. **Superposition of AlphaFold prediction to 5NI1 structure**

![AlphaFold vs. 5NI1](https://github.com/I2PC/scipion-courses/blob/master/images/Curso_2024/protocol_superpose_pdbs.png)

***

3. **Superposition Result, including RMSD before and after the superposition**

![Result of superposing AlphaFold to 5NI1](https://github.com/I2PC/scipion-courses/blob/master/images/Curso_2024/result_superpose_pdbs.png)

***
** ###QUIZZ: 
***
** ###What's wrong here?
***
** ##What can we do to solve it?

