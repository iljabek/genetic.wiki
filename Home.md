Example of genetic algorithm:
* 11 Genes, 10 floating point range + 1 tuple
* 100 individuals, max. 500 generations
* adoptive Reproduction: take individuals making 50% of the generation fitness
* Mutate random 50 by 3 genes each
* Crossover all genes across all individuals
* Evaluate, Sort

![Fitness of the Fittest per Generation](http://i.imgur.com/ssMhe3N.png)
![Mean Fitness per Generation](http://i.imgur.com/akcfq6M.png)

* Ideal Genome with gaussian Mean, Sigma:

1. 25.,5.
1. 5.,1.
1. "myBeryllium"
1. 4.,0.5
1. 80.,10.
1. 14043.,3.
1. 225.,30.
1. 225.,30.
1. 200.,15.
1. 300.,100.
1. 5.,1.

* Recovered Genome after 234 generations

1. 25.4868131832 
1. 4.97817102581 
1. myBeryllium 
1. 3.9851669444
1. 79.8413385755 
1. 14043.1807813 
1. 224.218046061 
1. 225.219166708 
1. 203.013448816 
1. 296.675962235 
1. 5.04446313393