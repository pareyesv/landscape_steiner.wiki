Welcome to the landscape_steiner wiki!

## Motivation

## Introduction to Steiner Trees

- definition
- applications
    - (capacitated) network design

### Prize-collecting Steiner Tree

- Intro to [prize-collecting Steiner Tree](https://homepage.univie.ac.at/ivana.ljubic/research/pcstp/)
- [Solving the Prize-Collecting Steiner Tree Problem to Optimality](https://archive.siam.org/meetings/alenex05/papers/06iljubic.pdf)

## Methodology

### graph reduction & clustering

#### quotient graphs

- methods
    - selection/benchmark

#### landscape function

- threshold: parameter tuning
    - Bayesian Optimization
- metrics
    - time
    - total length

#### parallel?

## Case Studies

### Distribution network design

- given an undirected, connected graph, with (multi)edges
    - nodes: junctions, clients, suppliers
    - subset of the nodes to be connected (terminal): clients & suppliers
    - edges: cost of connecting nodes a to b (either clients or suppliers)
- goal
    - a subgraph connecting all the terminals with minimum cost

- [TFM: Diseño de herramienta de expansión óptima de red de gas natural](https://upcommons.upc.edu/handle/2117/98465)

### Application in Mining

- [Underground mine plan optimisation](https://minerva-access.unimelb.edu.au/handle/11343/228864)

### benchmark

- SteinLib
    - code STP format parser
    - documentation
        - [web](http://steinlib.zib.de/showset.php?ALUE)
        - [paper](https://www.researchgate.net/publication/234053614_SteinLib_An_Updated_Library_on_Steiner_Tree_Problems_in_Graphs)
    - types
        - rectilinear graphs
        - VLSI
- baseline: networkx
- our pre-processing methodology

## Future Work

- Dynamic Steiner Tree

## Notes

- [Practical Approach to a Steiner Tree Problem](https://gis.stackexchange.com/questions/307336/generating-steiner-tree-using-network-x-in-python)

## References

- [Optimal Interconnection Trees in the Plane: Theory, Algorithms and Applications - Marcus Brazil, Martin Zachariasen - Google Books](https://books.google.es/books?id=TPNICAAAQBAJ&printsec=frontcover&dq=inauthor:%22Martin+Zachariasen%22&hl=en&sa=X&ved=2ahUKEwi0krbdpM3qAhXV8OAKHTauDrcQuwUwAHoECAMQCA#v=onepage&q&f=false)
- [Network Design, Theory and Application](https://depositonce.tu-berlin.de/bitstream/11303/4265/1/matuschke_jannik.pdf)
- [A Compendium on Steiner Tree Problems](http://theory.cs.uni-bonn.de/info5/steinerkompendium/netcompendium.pdf)
  - Different _flavours_ of Steiner Trees Problems, with definitions and complexity results.
- [Steiner Tree Problems With Profits](https://www.researchgate.net/profile/Alysson_Costa/publication/228351834_Steiner_Tree_Problems_With_Profits/links/0912f507e99938b143000000.pdf)
- [Aplicaciones en la industria del problema de Steiner y su resolución mediante algoritmos genéticos](http://bibing.us.es/proyectos/abreproy/92106/fichero/TFG-2106-MARTINEZ.pdf)
