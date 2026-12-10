# Simulation and Synthetic Data Generation of Deformable Objects
Bc. Tomáš Barančok

Supervisor: doc. RNDr. Martin Madaras, PhD. (https://dai.fmph.uniba.sk/w/Martin_Madaras/en)

In this project we focus on expanding a previous work regarding synthetic data generation.
The previous works focused on arbitrary non-transparent objects and transparent objects.
Our goal is to expand these works by intoducing generation of deformable transparent objects.
At the minimum we seek to propose a pipeline that takes parameters as input and outputs a realistic rendition of a conweyor belt with crushed up plastic bottles.(old)

Currently the whole work focuses on different experiments with transparent objects as a whole.
We explore multiview reconstruction and how it behaves towards transparent objects.
We then take these reconstructions and use them to train robots to try and pick these objects based on these reconstructions.
And we also explore the synthesis of transparent deformable data.

During the whole time  we had project seminars where we discussed the progress.

Progress:
November 2025: finished reading the relevant literature and conducted initial tests with ai generations of our models,
	       this idea was screpped as it was slow, expensive and unfit for our work

December 2025: we finilized our current pipeline and explored several possible engines for our work,
	       in this part we decided to part ways with ISAAC Sim as it was too hardware costly

Januray 2026: we learned how to operate in blender and prepared a model of a plastic bottle for later parametrization

February 2026: we finalized the bottle parametrization, allowing us to simply input scale values and color and get any desired plastic bottle

March 2026: we started experimenting with crushing physics simulation in blender,
	    first we used cloth physics which were unsucessful,
	    we then moved onto soft-body physics

April 2026: we finilezed the crushing part of the pipeline,
	    we presented parts of our work on CESCG 2026

May 2026: preparations for the Project Seminar Presentation

-------------------------------------------------------------------------------------------------------------------------------------------------------------------

July - November 2026: Working on a VISAPP 2027 paper with Lukas Gajdosech, Martin Madaras and Viktor Kocur - Multi-View Surface Reconstruction of Transparent Objects from RGB
Images in Industrial Settings

December 2026: Adding all data and research conducted from this paper to the diploma thesis

January 2027: Exploring Robot Picking for evaluation of 3D reconstructions

February - May 2027: Finalizing work

--------------------------------------------------------------------------------------------------------------------------------------------------------------------

Relevant literature:

https://www.semanticscholar.org/paper/Automated-3D-Dataset-Generation-for-Arbitrary-Schulz-Hempel/83f9d58116e5f820e49c55afb37bedebf3047e74

https://davinci.fmph.uniba.sk/~kubirita1/Bachelor_Thesis.pdf (accessed on 15.5.2026)

rest can be found in latex/references.bib

--------------------------------------------------------------------------------------------------------------------------------------------------------------------

Scripts: (https://github.com/Sonein/transparent-reconstructon)
