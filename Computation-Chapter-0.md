# Theory Of Computation  - Chapter 0 

## Complexity Theory
 - Computer problems come in different varieties in difficulty.
 - **Sorting** is considered easy.
 - **Scheduling** is considered difficult.
> *What makes some problems computationally hard and others easy?*
 - Researches have discovered an `elegant scheme` for classifying problems according to their`computational difficulty`.
 - We can `demonstrate` a `method` for giving `evidence` that certain problems are `computationally hard`, even if we are `unable to prove` that they are.\
 &nbsp;
  - **Solutions when confronted by a problem that appears to be computationally hard:**
      1. By understanding which `aspect of the problem` is at the `root of difficulty`, you may be able to `alter it` so that the problem is `easily solvable`.
      2. Settle for less than a perfect solution for the problem.
      3. Some problems are hard only for `worst-case scenarios`, and easy `otherwise`. You may satisfied with a procedure that is `occasionally slow` but `usually runs quickly`.
      4. You may consider alternative types of computation, such as `randomized computation`.

## Computability Theory
 - Certain basic problems cannot be solved by computers.
 - For example, determining whether a mathematical statement is `true` or `false`.
 - The objective is to classify problems by those that are `solvable` and those that are `not solvable`.

## Automata Theory
 - Automata theory deals with the `definitions` and `properties` of `mathematical models` of `computation`.
 - ***finite automaton*** model is used in:
      1. Text Processing.
      2. Compilers.
      3. Hardware Design.
 - ***context-free grammar*** model is used in:
      1. Programming Languages.
      2. Artificial Intelligence.

## Mathematical Notions and Terminology
### SETS

> A **set** is a `group` of `objects/elements/memebers (including numbers, symbols and other concrete things)` represented as a `unit` and `described formally in different ways` including `listing the elements inside curly brackets`.

![enter image description here](https://lh3.googleusercontent.com/RbNaGK-2TtsqNwwkcOio3OBFxBiV5fGQigbusNtXX29BVt85hr_iqVWIyT_GXbG0Wx8P4BRVkZlm)\
&nbsp;
 - The (1) **order of describing a set** doesn't matter, nor does (2) **repetition of its members**.
  - If we do want to take the number of occurrences of members into account, we call the set a `multiset` instead of a set.
 - An `infinite set` contains infinitely many members, thus we sometime use the "..." notation to mean "continue the sequence forever".
 - **Set of natural numbers <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\mathbbb&space;N" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\mathbbb&space;N" title="\large \mathbbb N" /></a>:** {1,2,3,...}.
-  **Set of integers <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\mathbbb&space;Z" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\mathbbb&space;Z" title="\large \mathbbb Z" /></a>:** {...,-2,-1,0,1,2,...}.
 - When we want to describe a set containing elements according to some rule, we write {n| rule about n}. Thus, {<a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;n" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;n" title="\large n" /></a>| <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;n&space;=&space;m^{2}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;n&space;=&space;m^{2}" title="\large n = m^{2}" /></a> for <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;m&space;\in&space;\mathbbb&space;N" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;m&space;\in&space;\mathbbb&space;N" title="\large m \in \mathbbb N" /></a>} describes the set of perfect squares.\
&nbsp;
 - A **Power Set** of a set is the `set of all subsets of that set`.
 - For example, if A = {0,1}, the power set P = {<a href="https://www.codecogs.com/eqnedit.php?latex=\emptyset" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\emptyset" title="\emptyset" /></a>, {0}, {1}, {0,1}}.

| Symbol | Definition | 
|--|--|
| 1. <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\mathbb&space;U" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\mathbb&space;U" title="\large \mathbb U" /></a>| The **universe of discourse**, or the set of all entities in consideration.  |
| 2. <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\emptyset" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\emptyset" title="\large \emptyset" /></a> | Empty set {} |
| 3. <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;x&space;\in&space;A" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;x&space;\in&space;A" title="\large x \in A" /></a>| x is a **member** of set A. |
| 4. <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;x&space;\notin&space;A" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;x&space;\notin&space;A" title="\large x \notin A" /></a> | x is **not a member** of set A. |
| 5. <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;A&space;\subset&space;B" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;A&space;\subset&space;B" title="\large A \subset B" /></a> | Set A is a **subset** of set B. If <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;x&space;\in&space;A" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;x&space;\in&space;A" title="\large x \in A" /></a>, then <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;x&space;\in&space;B" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;x&space;\in&space;B" title="\large x \in B" /></a>  |
| 6. <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;A&space;\subseteq&space;B" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;A&space;\subseteq&space;B" title="\large A \subseteq B" /></a> | Set A is **equal** to set B. <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;A&space;\subset&space;B" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;A&space;\subset&space;B" title="\large A \subset B" /></a>, and <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;B&space;\subset&space;A" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;B&space;\subset&space;A" title="\large B \subset A" /></a>. |
| 7. <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;A&space;\subsetneq&space;B" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;A&space;\subsetneq&space;B" title="\large A \subsetneq B" /></a>| Set A is a **proper subset** of set B. <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;A&space;\subset&space;B" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;A&space;\subset&space;B" title="\large A \subset B" /></a>, and <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;B&space;\not\subset&space;A" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;B&space;\not\subset&space;A" title="\large B \not\subset A" /></a>. |
| 8. <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;A&space;\cap&space;B" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;A&space;\cap&space;B" title="\large A \cap B" /></a>| Set of **intersection** of set A with set B.{x\|<a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;x&space;\in&space;A" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;x&space;\in&space;A" title="\large x \in A" /></a> and <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;x&space;\in&space;B" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;x&space;\in&space;B" title="\large x \in B" /></a>}.|
| 9. <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;A&space;\cup&space;B" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;A&space;\cup&space;B" title="\large A \cup B" /></a> | Set of **union** of set A with set B.{x\|<a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;x&space;\in&space;A" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;x&space;\in&space;A" title="\large x \in A" /></a> or <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;x&space;\in&space;B" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;x&space;\in&space;B" title="\large x \in B" /></a>}. |
|10. <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;A&space;\mathrm{C}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;A&space;\mathrm{C}" title="\large A \mathrm{C}" /></a>  | Set of **complement** of set A.{x\|<a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;x&space;\in&space;\mathbbb&space;U" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;x&space;\in&space;\mathbbb&space;U" title="\large x \in \mathbbb U" /></a> and <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;x&space;\notin&space;A" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;x&space;\notin&space;A" title="\large x \notin A" /></a>}. |

###  SEQUENCES AND TUPES
> A **sequence** is a set where the `order` and `repetition` of members is important, and is usually designated by writing the list inside `parentheses`.
> 
![enter image description here](https://lh3.googleusercontent.com/anIqkX7l0SuSpj4aC2EmY-g-_wCoKge9KPMM73_9b6x5-3PvbPrvuibS_uvS2jHL6ELH9YBkqzNL)

 - **Finite sequences** are often called `tuples`.
 - A `tuple` with `k elements` is called a `k-tuple`.
 - A `tuple` with `2 elements` is called a `pair`.\
&nbsp;
 - The **Cartesian product** or  **cross product** or  of `two or more sets (k sets)` is a set of  (k-tuples) where the first element is from the first set and the second element is from the second set and so one.
 - For example:\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/JYrVSz3_7_2m9npCzQuqZ6Dk1twNVqg0jah_DMNGgqYZZIHYO-89JTLuC9EgjZJHtiaA6WE6NX0C)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/J_ZkmRMDorCdFq4FnLDL0oU9d2vyRZDKh0iwXJ3AIQYVxffNizBIsX7LxAsJgpvHevjJ-TwKz6yG)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/QEEUjsq96trDyFfU4a10uF9M9Tng-g5gnDoOZhNqO5eTtEGEgNd0YkugYMModhEVh_oyvufqAgk-)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/egVAbvIlX3ciQdNySUu01xPZ9Jyqckyezp7zV_hVRtslll3v9PC_jMXRds4yMnL1Z0LA8FktovKO)

### GRAPHS
> An **undirected graph** is a `set` of `points` with `lines` `connecting` the points.
> 
> The points are called `nodes` or `vertices`.
>
>The lines are called `edges`.
>
![enter image description here](https://lh3.googleusercontent.com/QoUbFToesEnvqhJ6Pfl_chuWuSq5aRizOxF4vvi4yjszZvuJE_qb6WqVnhYkfRyYpbRwzdzOETZ_)\
&nbsp;
 - The number of edges at a particular node is called the ***degree*** of that node.
 -  In a **labelled graph** --> the nodes and edges are labelled.
 - In an **undirected graph** -->  the order of members of the pair of an edge is not important, (i,j) is just like (j,i), thus we use sets instead {i,j}.
    - **A connected graph** --> if every two nodes have a path between them.
 - In a **directed graph** --> arrows replace the lines, thus the order of members of the pair of an edge is important,(i,j) is not the same as (j,i), and we use the pair instead of a set.
   - The number of arrows pointing from a particular node is called the **outdegree** of that node.
   - The number of arrows pointing to a particular node is called the **indegree** of that node.
   - **A directed path** is a path in which all the arrows point in the same direction.
   - **A strongly connected path** is a directed path that connects every two nodes.
   - A directed graph is a handy way to depict binary relations. If <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;R" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;R" title="\large R" /></a> is a binary relation whose domain is DxD, then <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;G&space;=&space;(D,E)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;G&space;=&space;(D,E)" title="\large G = (D,E)" /></a>, and <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;E&space;=" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;E&space;=" title="\large E =" /></a>{<a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;(x,y)&space;|&space;xRy" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;(x,y)&space;|&space;xRy" title="\large (x,y) | xRy" /></a>}
\
 &nbsp;
 - If V = {set of nodes}, and E = {set of edges}, then `G = (V,E)`.
 - A **subgraph** of a graph A --> has a set V2 that is a subset of the set V1 of the set A, and a set E2 that has sets/pairs of edges same as sets/pairs of edges in the original E1 that include these particular nodes.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/PTxq2_30Nomghddz0--kKhhbBmbRB4HGLI2FAsC--nsjHrlUzHnXWlWccsIO7sI_-C5bSe09DFtG)

| Type | Definition | Visual Representation |
|--|--|--|
|`Path` | A `sequence` of `nodes` `connected` by `edges` |![enter image description here](https://lh3.googleusercontent.com/OBSFhYuwJGG8oMTOQ6OjwHsUxxmzKECV_0ciuER4_qjfi0-kUWvtxvWsUNA8x_18DLD52e-xVMln) |
| `Simple Path` | A path that `doesn't repeat` any nodes. | |
| `Cycle` | A path that `starts and ends` at the `same node`. | ![enter image description here](https://lh3.googleusercontent.com/5UZrmeS0y4QBsLckXWmq_Y7fLGgboc-EbcKUVdPWqLQC3A5xns0q-nYj_vpJuK9cxgP6naiNpVoq)| 
| `Simple Cycle`| A path that is a `cycle`, `doesn't repeat any other nodes`, and has `at least three nodes`.| |
|`Tree`  | A graph that is `connected`, and `doesn't have a simple cycle`. (May contain a `root` (distinguished node), nodes with degree 1 are called `leaves`). |![enter image description here](https://lh3.googleusercontent.com/g-MGIY4pWBO61RrpMFyK9OclFPR2DKMDyPkJ0C9yUUVZHp0ncdvHYb5sJhHsiJIImPz21iPavRez) |

### DEFINITIONS, THEOREMS AND PROOFS
 - **Definitions:**
     - Describes the objects and notions that we use.
     - *Simple* --> as in the definition of a set.
     - *Complex* --> as in the definition of security in cryptography.
     - Precision is essential to any mathematical definition.
     - We must be clear what constitutes the object and what doesn't.
     - Then we make `mathematical statements` that show that a certain object has a certain property even though this statement `may or may not be true`.

- **Proofs:**
   - `A convincing logical argument` that a statement is `true`.
   - A mathematician demands proof beyond any *doubt*.

- **Theorems:**
  - A mathematical statement `proven` true.
  - *Lemmas* --> theorems that are interesting because they assist in the proof of another, more significant mathematical statement.
  - *corollaries of a theorem*--> statements that can be easily proven because of a particular theorem or its proof.

- **Multipart statements:**
1. *P if and only if Q*, *P iff Q*
 - *P only if Q* --> if P is true, then it follows that Q was true. This is more like the logical Implies.
 - This is the ***forward direction*** of the original statement.
![enter image description here](https://lh3.googleusercontent.com/reVkPK8sOyNiDwj6esF5h7xeBtbvFNMikVX6Nu7bFW0mTmfiY6eopcx1k8okYrjrPf6i5i95Dy9x)\
&nbsp;
 - *P if Q* --> If Q is true, then P is true. This is more like the logical Implies.
 - This is the ***backwards direction*** of the original statement.
![enter image description here](https://lh3.googleusercontent.com/5cvFqRF2MaBhRIFOyP4YxGNCY7sfWdfImXOw4Vx_WnLMAy6Z6AcvQKEZea8BpKvJbo5bmVNxYSiJ)

### EXAMPLES OF PROOFS
1. Demorgan's law --> <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\overline{A&space;\cup&space;B}&space;=&space;\overline{A}&space;\cap&space;\overline{B}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\overline{A&space;\cup&space;B}&space;=&space;\overline{A}&space;\cap&space;\overline{B}" title="\large \overline{A \cup B} = \overline{A} \cap \overline{B}" /></a>
 - Equal sets definition is that <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\overline{A&space;\cup&space;B}&space;\subset&space;\overline{A}&space;\cap&space;\overline{B}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\overline{A&space;\cup&space;B}&space;\subset&space;\overline{A}&space;\cap&space;\overline{B}" title="\large \overline{A \cup B} \subset \overline{A} \cap \overline{B}" /></a> AND <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\overline{A}&space;\cap&space;\overline{B}&space;\subset&space;\overline{A&space;\cup&space;B}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\overline{A}&space;\cap&space;\overline{B}&space;\subset&space;\overline{A&space;\cup&space;B}" title="\large \overline{A} \cap \overline{B} \subset \overline{A \cup B}" /></a>.
 - **First proof of the multipart statement** --> <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\overline{A&space;\cup&space;B}&space;\subset&space;\overline{A}&space;\cap&space;\overline{B}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\overline{A&space;\cup&space;B}&space;\subset&space;\overline{A}&space;\cap&space;\overline{B}" title="\large \overline{A \cup B} \subset \overline{A} \cap \overline{B}" /></a>.
 - The definition of subset is that if <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;x&space;\in&space;A" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;x&space;\in&space;A" title="\large x \in A" /></a>, then <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;x&space;\in&space;B" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;x&space;\in&space;B" title="\large x \in B" /></a>. Thus we need to prove that if <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;x&space;\in&space;\overline{A&space;\cup&space;B}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;x&space;\in&space;\overline{A&space;\cup&space;B}" title="\large x \in \overline{A \cup B}" /></a>, then <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;x&space;\in&space;\overline{A}&space;\cap&space;\overline{B}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;x&space;\in&space;\overline{A}&space;\cap&space;\overline{B}" title="\large x \in \overline{A} \cap \overline{B}" /></a>.
 - If <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;x&space;\notin&space;A&space;\cup&space;B" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;x&space;\notin&space;A&space;\cup&space;B" title="\large x \notin A \cup B" /></a>, then <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;x&space;\notin&space;A" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;x&space;\notin&space;A" title="\large x \notin A" /></a> AND <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;x&space;\notin&space;B" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;x&space;\notin&space;B" title="\large x \notin B" /></a>.
 - **Second proof of the second statement:** --> <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\overline{A}&space;\cap&space;\overline{B}&space;\subset&space;\overline{A&space;\cup&space;B}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\overline{A}&space;\cap&space;\overline{B}&space;\subset&space;\overline{A&space;\cup&space;B}" title="\large \overline{A} \cap \overline{B} \subset \overline{A \cup B}" /></a>.

2. For every graph G, the sum of the degrees of all the nodes in G is an even number.
 - Each edge connects two nodes.
 - Each edge increments the degree of each node by 1 (+1).
 - Thus, each edge increments the total number of degree by 2.
  - Thus, if the graph has e edges, the total number of degrees is 2e which is an even number.

### TYPES OF PROOFS
#### PROOF BY CONSTRUCTION
> We define a graph to be **k-regular** if every node in the graph has degree **k**.

- PROOF: For each even number n greater than 2, there exists a 3-regular graph with n nodes.\
&nbsp;
 - We can imagine the nodes arrangement as a rectangle with four nodes as corners and the rest distributed on the top and bottom  edge.
 - V = {0,1,2,...,n-1}.
 - We can imagine the edges as those connected to form the edges of the rectangle which are described as the set E = {{i,i+1} for 0<=i<=n-2}.
 - This doesn't include the last edge which is {n-1,0}.
 - We can also imagine the edges that form the diagonals of the rectangle which are describes the set E = {{i,i+n/2} for 0<=i<=n/2 -1}.

#### PROOF BY CONTRADICTION
 - We `assume` that a theorem is `false`, and then show that this assumption leads to an obviously `false consequence`, called a `contradiction`.

> Semantic example: If we want to prove that it is not raining, we assume that is raining. The logical consequence then would be that a person would be wet, but we find out that this logical consequence was false, which leads us to the fact that the original statement was true.

- PROOF: <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\sqrt{2}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;\large&space;\sqrt{2}" title="\large \sqrt{2}" /></a> is irrational.
    - We assume that this statement is false. Thus, it we are assuming that is rational. Rational numbers can expressed as two integers divided by each other, <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;m/n" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;\large&space;m/n" title="\large m/n" /></a>.
    - If <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;m" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;\large&space;m" title="\large m" /></a> and <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;n" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;\large&space;n" title="\large n" /></a> have common factors that are greater than 1, they can be cancelled with each other. Thus, at least one of them is an odd number.
    - We multiply both sides by <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\sqrt{2}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;\large&space;\sqrt{2}" title="\large \sqrt{2}" /></a> --> <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;n\sqrt{2}&space;=&space;m" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;\large&space;n\sqrt{2}&space;=&space;m" title="\large n\sqrt{2} = m" /></a>.
    - We square both sides --> <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;2n^{2}&space;=&space;m^{2}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;\large&space;2n^{2}&space;=&space;m^{2}" title="\large 2n^{2} = m^{2}" /></a>.
    - We know that <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;m^{2}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;\large&space;m^{2}" title="\large m^{2}" /></a> is even because it is the product of 2 and another integer.
    - We also know that <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;m" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;\large&space;m" title="\large m" /></a> is even because the square of an odd number is always odd.
    - Thus, we can write m as the product of 2 and other integer -->  <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;m&space;=&space;2k" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;\large&space;m&space;=&space;2k" title="\large m = 2k" /></a>. 
    - We replace the m with this expression and square it --> <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;2n^{2}&space;=&space;2(2k)^{2}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;\large&space;2n^{2}&space;=&space;2(2k)^{2}" title="\large 2n^{2} = 2(2k)^{2}" /></a>.
    - <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;2n^{2}&space;=&space;4k^{2}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;\large&space;2n^{2}&space;=&space;4k^{2}" title="\large 2n^{2} = 4k^{2}" /></a>.
    - <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;n^{2}&space;=&space;2k^{2}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;\large&space;n^{2}&space;=&space;2k^{2}" title="\large n^{2} = 2k^{2}" /></a>.
    - Thus, <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;n^{2}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;\large&space;n^{2}" title="\large n^{2}" /></a> is even because it is the product of 2 and another integer.
    - Thus, <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;n" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;\large&space;n" title="\large n" /></a> is even because the square of an odd number is always odd.
    - We have proved that both n an m are even numbers.
    - This is a false consequence to the fact that we deduced about m an n having at least one odd number.
    - Thus, we proved the statement by contradiction.

#### PROOF BY INDUCTION
 - It is an `advanced method` used to show that `all elements` of a `infinite set` have a `specified property`.
1. ***Basis:*** proves that for a value b, P(b) is true.
2. ***Induction Step:*** assumes that for some k where k is a value that is at least b, P(k) is true and tries to prove that P(k+1) is true.

- PROOF: 
<a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;P_{t}&space;=&space;PM^{t}&space;-&space;Y(\frac{M^{t}-1}{M-1})" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;P_{t}&space;=&space;PM^{t}&space;-&space;Y(\frac{M^{t}-1}{M-1})" title="\large P_{t} = PM^{t} - Y(\frac{M^{t}-1}{M-1})" /></a>
  - P is the `principal`, the amount of the `original loan`.
  - I is the `yearly interest` of the loan, where `I>0` and `I = 0.06` indicates `6% rate of interest`.
  - Y is the `monthly payment`.
  - M is the `monthly multiplexer` which is the rate at which the loan changes each month because of the interest on it. [ M = 1 + I/12 ].
  - <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;P_{t&plus;1}&space;=&space;MP_{t}&space;-&space;Y" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;P_{t&plus;1}&space;=&space;MP_{t}&space;-&space;Y" title="\large P_{t+1} = MP_{t} - Y" /></a>.
  - We are going to prove that for the infinite set of months, all months prove the aforementioned formula to be true.
  - **Basis** --> <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;P(0)&space;=&space;PM^{0}&space;-&space;Y(\frac{M^{0}-1}{M-1})" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;P(0)&space;=&space;PM^{0}&space;-&space;Y(\frac{M^{0}-1}{M-1})" title="\large P(0) = PM^{0} - Y(\frac{M^{0}-1}{M-1})" /></a>.
  - **Basis** --> <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;P(0)&space;=&space;P" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;P(0)&space;=&space;P" title="\large P(0) = P" /></a>.
  - **Basis** --> proved true.
  - **Induction Step** --> For some k where k is at least b, assume that P(k) is true.
  - **Induction Hypothesis** --> <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;P_k&space;=&space;PM^{k}&space;-&space;Y(\frac{M^{k}-1}{M-1})" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;P_k&space;=&space;PM^{k}&space;-&space;Y(\frac{M^{k}-1}{M-1})" title="\large P_k = PM^{k} - Y(\frac{M^{k}-1}{M-1})" /></a>.
  - **Induction Step** --> We must prove that <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;P_{k&plus;1}&space;=&space;PM^{k&plus;1}&space;-&space;Y(\frac{M^{k&plus;1}-1}{M-1})" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;P_{k&plus;1}&space;=&space;PM^{k&plus;1}&space;-&space;Y(\frac{M^{k&plus;1}-1}{M-1})" title="\large P_{k+1} = PM^{k+1} - Y(\frac{M^{k+1}-1}{M-1})" /></a> is true.
  - <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;P_{k&plus;1}&space;=&space;MP_{k}&space;-&space;Y" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;P_{k&plus;1}&space;=&space;MP_{k}&space;-&space;Y" title="\large P_{k+1} = MP_{k} - Y" /></a>.
  - <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;P_{k&plus;1}&space;=&space;M(PM^{k}-Y(\frac{M^{k}-1}{M-1}))&space;-&space;Y" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;P_{k&plus;1}&space;=&space;M(PM^{k}-Y(\frac{M^{k}-1}{M-1}))&space;-&space;Y" title="\large P_{k+1} = M(PM^{k}-Y(\frac{M^{k}-1}{M-1})) - Y" /></a>.
  - We distribute the M --> <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;P_{k&plus;1}&space;=&space;PM^{k&plus;1}-Y(\frac{M^{k&plus;1}-M}{M-1})&space;-&space;Y" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;P_{k&plus;1}&space;=&space;PM^{k&plus;1}-Y(\frac{M^{k&plus;1}-M}{M-1})&space;-&space;Y" title="\large P_{k+1} = PM^{k+1}-Y(\frac{M^{k+1}-M}{M-1}) - Y" /></a>.
  - We change the Y --> <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;P_{k&plus;1}&space;=&space;PM^{k&plus;1}-Y(\frac{M^{k&plus;1}-M}{M-1})&space;-&space;Y(\frac{M-1}{M-1})" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;P_{k&plus;1}&space;=&space;PM^{k&plus;1}-Y(\frac{M^{k&plus;1}-M}{M-1})&space;-&space;Y(\frac{M-1}{M-1})" title="\large P_{k+1} = PM^{k+1}-Y(\frac{M^{k+1}-M}{M-1}) - Y(\frac{M-1}{M-1})" /></a>.
   - We take the Y as common factor --> <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;P_{k&plus;1}&space;=&space;PM^{k&plus;1}-Y(\frac{M^{k&plus;1}-1}{M-1})" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;P_{k&plus;1}&space;=&space;PM^{k&plus;1}-Y(\frac{M^{k&plus;1}-1}{M-1})" title="\large P_{k+1} = PM^{k+1}-Y(\frac{M^{k+1}-1}{M-1})" /></a>.
   - Thus, it is true.

### FUNCTIONS AND RELATIONS
 -  A function is a an object that sets up an `input-output` relationship.
 - In a function, the same input always produces the same output.
 - <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;f(a)&space;=&space;b" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;\large&space;f(a)&space;=&space;b" title="\large f(a) = b" /></a>.
 - A function is also called `mapping` because it maps an input to an output.\
 &nbsp;
  - The set of possible input to a function is called its `domain`.
  - The set of outputs of a function is called its `range`.
  - A function may not necessarily use all the elements of the specified range.
  - A function that does use all the elements of the range is said to be ***onto*** the range.
  - <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;f:&space;D&space;->&space;R" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;\large&space;f:&space;D&space;->&space;R" title="\large f: D -> R" /></a>.\
&nbsp;
 - *abs: Z -> Z.*
 - *add: Z x Z -> Z.*\
&nbsp;
 - When the domain of a function *f* is A1 x A2 x.....Ak for some sets A1,A2,...Ak, the input to f is a k-tuple (a1,a2,a3,a4,...,ak) and we call the `ai` the **arguments** to *f*.
 - The **`number of arguments`** to a function is called the **`arity`** of the function.
 - A function with **`k arguments`** is called a **`k-ary function`**.
 - A function with **`1 argument`** is called a **`unary function`**.
 - A function with **`2 arguments`** is called **`binary function`**.
 - Certain familiar binary functions are written in a special **infix notation**, with the symbol of the function placed between its two arguments, rather than in **prefix notation**, with the symbol preceding.\
&nbsp;
 - **Predicate/Property** is a function whose range is [TRUE,FALSE].
 - A property whose domain is set of k-tuples is called a **relation**.
 - When writing an expression involving a **binary relation** , we customarily use the infix notation.
     - For example, the binary relation `'less than --> <`or the binary relation `equality --> =`.
    - If R is a binary relation, the statement *aRb* means aRb = TRUE.
 - When writing an expression that involves a **k-ary relation**, we customarily use the prefix notation.
     - If R is a k-ary relation, the statement R(a1,...,ak) means R(a1,...,ak) = TRUE.

![enter image description here](https://lh3.googleusercontent.com/mj25HqMKOILQ-H7JaTARyatM0SEubTOytWK91Qjpekz-81WLb5mYssmboHOoKVdwQQUmRLP1CMEB)\
&nbsp;
### Properties of Binary Relations
 - Let <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;R&space;\subset&space;SxS" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;R&space;\subset&space;SxS" title="\large R \subset SxS" /></a>,

| Property | Condition |
|--|--|
| ***Reflexive*** | if and only if, for every <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;x&space;\in&space;S" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;x&space;\in&space;S" title="\large x \in S" /></a>, <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;xRx" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;xRx" title="\large xRx" /></a>. |
| ***Symmetric*** | if and only if for every <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;x,y&space;\in&space;S" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;x,y&space;\in&space;S" title="\large x,y \in S" /></a>, <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;xRy&space;->&space;yRx" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;xRy&space;->&space;yRx" title="\large xRy -> yRx" /></a>. |
| ***Anti-symmetric*** | if and only if for every <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;x,y&space;\in&space;S" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;x,y&space;\in&space;S" title="\large x,y \in S" /></a>, <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;xRy$&space;and&space;$&space;yRx&space;->&space;x=y" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;xRy$&space;and&space;$&space;yRx&space;->&space;x=y" title="\large xRy$ and $ yRx -> x=y" /></a>  |
| ***Asymmetric*** | if and only if for every <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;x,y&space;\in&space;S" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;x,y&space;\in&space;S" title="\large x,y \in S" /></a>, <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;xRy&space;->&space;$&space;it&space;is&space;not&space;the&space;case&space;that&space;$&space;yRx." target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;xRy&space;->&space;$&space;it&space;is&space;not&space;the&space;case&space;that&space;$&space;yRx." title="\large xRy -> $ it is not the case that $ yRx." /></a>. |
|***Transistive***  | if and only if for every <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;x,y,z&space;\in&space;S,xRy$&space;and&space;$yRz&space;->&space;xRz" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;x,y,z&space;\in&space;S,xRy$&space;and&space;$yRz&space;->&space;xRz" title="\large x,y,z \in S,xRy$ and $yRz -> xRz" /></a>. |
 - An **equivalence relation** is a relation that is **reflexive**, **symmetric** and **transistive**.


### STRINGS AND LANGUAGES
 - **Alphabet** --> `nonempty`, `finite` `set`.
     - We usually use the Capital Greek letters, <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\Sigma" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;\large&space;\Sigma" title="\large \Sigma" /></a> and <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\Gamma" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;\large&space;\Gamma" title="\large \Gamma" /></a>, to designate alphabet.
 - **Symbols of the Alphabet** --> members of the alphabet.
     - We usually use the typewriter font for the alphabet symbols.
    
![enter image description here](https://lh3.googleusercontent.com/-b68UeZWeitLU0KntHA17JFOJ9vB2YE-VfcBMvJrxUKuLvcsJZ7JY4cb5Gw2nqjX4M3JawB4V0aA)\
&nbsp;
 - **String** over an **alphabet** is a **finite sequence** of **symbols** from that **alphabet**.
 - The string `01001` is a string over the alphabet <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\Sigma\subscript{1}&space;=" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;\large&space;\Sigma\subscript{1}&space;=" title="\large \Sigma\subscript{1} =" /></a> {<a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;0,1" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;\large&space;0,1" title="\large 0,1" /></a>}.
 - The string `abracadabra` is a string over the alphabet <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\Sigma\subscript{2}&space;=" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;\large&space;\Sigma\subscript{2}&space;=" title="\large \Sigma\subscript{2} =" /></a> {<a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;a,b,c,...,z" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;\large&space;a,b,c,...,z" title="\large a,b,c,...,z" /></a>}.\
&nbsp;
 - The length `|w|` of a string `w`, over an alphabet is the number of symbols that it contains.
 - **Empty string/epsilon:** where the length `|w|` of a string `w` is equal to 0.\
 &nbsp;
  - <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\Sigma^{2}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;\large&space;\Sigma^{2}" title="\large \Sigma^{2}" /></a> is the set of pairs of symbols from <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\Sigma" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;\large&space;\Sigma" title="\large \Sigma" /></a>. Thus, it is the set of strings of length 2.
  - <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\Sigma^{3}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;\large&space;\Sigma^{3}" title="\large \Sigma^{3}" /></a> is the set of triples of symbols from <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\Sigma" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;\large&space;\Sigma" title="\large \Sigma" /></a>. Thus, it is the set of strings of length 3.
  - <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\Sigma^{k}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;\large&space;\Sigma^{k}" title="\large \Sigma^{k}" /></a> is the set of k-tuples of symbols from <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\Sigma" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;\large&space;\Sigma" title="\large \Sigma" /></a>. Thus, it is the set of strings of length k.
  - <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\Sigma^{m}&space;X&space;\Sigma^{n}&space;=&space;\Sigma^{m}\Sigma^{n}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;\large&space;\Sigma^{m}&space;X&space;\Sigma^{n}&space;=&space;\Sigma^{m}\Sigma^{n}" title="\large \Sigma^{m} X \Sigma^{n} = \Sigma^{m}\Sigma^{n}" /></a>.\
 &nbsp;
  - <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\Sigma^{&plus;}&space;=&space;\bigcup\limits_{n=1}^{\infty}&space;E^{n}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;\large&space;\Sigma^{&plus;}&space;=&space;\bigcup\limits_{n=1}^{\infty}&space;E^{n}" title="\large \Sigma^{+} = \bigcup\limits_{n=1}^{\infty} E^{n}" /></a>.
  - <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\Sigma^{*}&space;=&space;\bigcup\limits_{n=0}^{\infty}&space;E^{n}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;\large&space;\Sigma^{*}&space;=&space;\bigcup\limits_{n=0}^{\infty}&space;E^{n}" title="\large \Sigma^{*} = \bigcup\limits_{n=0}^{\infty} E^{n}" /></a>

### Reverse of a String
 - The reverse of the string <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;w" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;\large&space;w" title="\large w" /></a> is <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;w^{R}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;\large&space;w^{R}" title="\large w^{R}" /></a>.
 - <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\epsilon^{R}&space;=&space;\epsilon" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;\large&space;\epsilon^{R}&space;=&space;\epsilon" title="\large \epsilon^{R} = \epsilon" /></a>.
 - If <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;w&space;=&space;au" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;w&space;=&space;au" title="\large w = au" /></a>, <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;w^{R}&space;=&space;(au)^{R}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;w^{R}&space;=&space;(au)^{R}" title="\large w^{R} = (au)^{R}" /></a>. 
 - <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;(au)^{R}&space;=&space;u^{R}a" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;\large&space;(au)^{R}&space;=&space;u^{R}a" title="\large (au)^{R} = u^{R}a" /></a> where <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;a&space;\in&space;\Sigma" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;\large&space;a&space;\in&space;\Sigma" title="\large a \in \Sigma" /></a> and <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;u&space;\in&space;\Sigma^{*}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;\large&space;u&space;\in&space;\Sigma^{*}" title="\large u \in \Sigma^{*}" /></a>.

### Concatenation 
 - The concatenation of string w and string v is wv where wv is a string in <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\Sigma^{*}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;\large&space;\Sigma^{*}" title="\large \Sigma^{*}" /></a> resulting from appending the ending of w to the beginning of v.
 - **Not Commutative** --> wv <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\neq" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;\large&space;\neq" title="\large \neq" /></a> vw.
 - **Associative** --> w(vu) = (wv)u.
 - <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\epsilon.w&space;=&space;w.\epsion&space;=&space;w" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\epsilon.w&space;=&space;w.\epsion&space;=&space;w" title="\large \epsilon.w = w.\epsion = w" /></a>.
 - <a href="ht.
 tps://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;|w.v|&space;=&space;|w|&space;&plus;&space;|v|" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;|w.v|&space;=&space;|w|&space;&plus;&space;|v|" title="\large |w.v| = |w| + |v|" /></a> .
  - <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;w.w.w..(k&space;times)&space;=&space;w^{k}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;w.w.w..(k&space;times)&space;=&space;w^{k}" title="\large w.w.w..(k times) = w^{k}" /></a>.

### Prefix
 - If <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;u,v&space;\in&space;\Sigma^{*}$&space;and&space;$&space;w&space;=&space;u.v" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;u,v&space;\in&space;\Sigma^{*}$&space;and&space;$&space;w&space;=&space;u.v" title="\large u,v \in \Sigma^{*}$ and $ w = u.v" /></a>, then `u` is called the `prefix` of the string.
 - If <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;v&space;\neq&space;\epsilon" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;v&space;\neq&space;\epsilon" title="\large v \neq \epsilon" /></a>, then u is called a **proper prefix**.
 - A string has `(|w| + 1)` prefixes.
 - A string has `(|w|)` proper prefixes.

### Suffix
 - If <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;u,v&space;\in&space;\Sigma^{*}$&space;and&space;$&space;w&space;=&space;u.v" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;u,v&space;\in&space;\Sigma^{*}$&space;and&space;$&space;w&space;=&space;u.v" title="\large u,v \in \Sigma^{*}$ and $ w = u.v" /></a>, then `v` is called the `suffix` of the string.
 - If <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;u&space;\neq&space;\epsilon" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;u&space;\neq&space;\epsilon" title="\large u \neq \epsilon" /></a>, then v is called a **proper suffix**.
 - A string has `(|w| +1)` suffixes.
 - A string has `(|w|)` proper suffixes.

### Substring
 - If <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;u,v,x&space;\in&space;\Sigma^{*}$&space;and&space;$w=u.v.x" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;u,v,x&space;\in&space;\Sigma^{*}$&space;and&space;$w=u.v.x" title="\large u,v,x \in \Sigma^{*}$ and $w=u.v.x" /></a>, then `v` is called a `substring`.
 - If at least one of u or x is different from <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\epsilon" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\epsilon" title="\large \epsilon" /></a>, then v is called a **proper substring**.
 - A string has `([|w|][|w|+1]/2)` total substrings.
    -   However, the total number may have repetitions which have to be eliminated.
   - If the length is |w| then start counting from 0...|w|.
   - For substrings of length 0 --> 1 (epsilon).
   - For substring of length 1 --> |w| - number of non-unique symbols in the string.
   - For substring of length 2 --> |w| -1  - total number of equal triplets ( 3 consecutive symbols that are the same) in the string.
   - etc.
 - A string has `([|w|][|w|+1]/2 -1)` total proper substrings.
