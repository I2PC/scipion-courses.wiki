* Protocols included in the AlphaFold & Modelangelo modeling [workflow](alphafold_modelangelo_workflow_1)

![](https://github.com/I2PC/scipion-courses/blob/master/images/Curso_Instruct_alphafold_modelangelo_comparison.png)


6a. **Import the published atomic structure**: [7F3U](https://www.rcsb.org/structure/7F3U)
For details look at the [Modeling tutorial](https://scipion-em.github.io/docs/release-3.0.0/docs/user/tutorials/modelBuilding/Homology/070-movingFromSequence.html) and the protocol [appendix](https://scipion-em.github.io/docs/release-3.0.0/docs/user/tutorials/modelBuilding/Homology/a080-importAtomicStructure.html)

![Import 7F3U](https://github.com/I2PC/scipion-courses/blob/master/images/Curso_Instruct_alphafold_modelangelo_comparison_2.png)

***

7a. **Comparison among the published structure 7F3U and AlphaFold and ModelAngelo predictions**: For details look at the [appendix](https://scipion-em.github.io/docs/release-3.0.0/docs/user/tutorials/modelBuilding/Homology/a020-chimeraOperate.html)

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

