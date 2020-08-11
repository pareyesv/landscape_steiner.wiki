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

## The Prize Collection Growing (as in) Tree Problem

Let $G=(V,E)$ be a graph and $t=1, 2, \ldots, T$ be time periods or steps. A growing tree within $G$ is a sequence $S_t=(V_t,E_t), t=1, \ldots, T$ of trees where $V_t \subset V_{t+1} \subset V$ and  $E_t \subset E_{t+1} \subset E$ for all $t=1, ..., T-1$

In the Prize Collection Growing Tree Problem (PCGTP) we are given the graph $G=(V,E)$ and time periods, but also two with weights functions $p(v), v \in V$ and $c(e), e \in E$, as well as a budget function $C(t), t=1, \ldots, T$.

We are looking for a growing tree such that

- It complies with the budget constraint, i.e.
$ (\forall t>0) \ \ \sum_{e\in E_{t}-E_{t-1}} c(e) \ \le \ C(t), $

- It has a maximum value
$
    \sum_{t=1}^{T} \sum_{v \in V_t} p(v)
$


\subsection{Comments}


- Let $S_0=(V_0,E_0)$ be a tree which is a subgraph of $G$. We say that $S$ is constructable if there exist a a growing tree $(S_t,E_t)$ that complies with the  budget constraints and such that $S_T=V_0, E_T=E_0$.

- If $p=c=1$ and $C(t)$ is integer, then all growing trees have the same value: They add $C(t)$ nodes per period and therefore achieve a value of $p |T|(|T|-1))/2 C(t)$.

- Complexity. Given an instance of the knapsack problem, i.e., $N$ objects with values $v(i)$ and weights $w(i), i=1, \ldots, N$, and a total capacity $W$, then we can consider a "star" Graph with nodes $0, 1, \ldots$, where node 0 is connected with an arc of weight $e(0,i)=w(i)$ and where $p(i)=v(i)$ for $i=1,\ldots,N$ and $p(0)=0$ and a unique time period. It follows that finding an optimal growing tree in this star graph also finds a set of objects that complies with the total capacity and therefore solves the knapsack problem, hence finding the best growing tree is NP-Hard. 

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
