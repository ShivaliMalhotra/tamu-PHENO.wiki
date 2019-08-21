Welcome to the tamu-PHENO wiki!

![](https://github.com/athompson-tamu/monojet/blob/master/images/lagrangian.PNG)
In the following guide, we will generate Feynman diagrams for a monojet process, simulate proton-proton collisions in the CMS detector using the given BSM interactions, and analyze the data with ROOT.

Get the model here: https://github.com/athompson-tamu/monojet/blob/master/BaryogenX2N1Maj_withLeft.tar.gz and untar it in your <MG5_directory>/models/ folder.

****(1) MadGraph: Drawing the Feynman Diagrams****

Using the model linked above, we want MG5 to draw all the feynman diagrams for the final state (N,u,b) where N is the dark matter (DM), u is a light jet, and b is a BTagged jet. We specifically want the following diagram to be the dominate production mode among the diagrams generated:

![](https://github.com/athompson-tamu/monojet/blob/master/images/monojet_feyndiagram.png)

