Welcome to the 3D-truck-loading wiki!


The 3d truck loading problem is an example of packing problem. Packing problems are concerned with packing objects as densely as possible within a single container or packing maximum number of objects in a container as to minimize the number of containers used. There are a lot of variants of packing problems depending on the topology of the objects and the containers.\\
Packing problems are either geometry-specific or otherwise. The latter case is usually dealt with platonically via abstract data structures. In the case of geometry taken into account, there are two parameters that distinguish between different problems (other than topology or supply collection); boundedness (compact space, Euclidean space..etc) and dimension of the space (3D, 2D..etc)\\

Complexity-wise, packing problems are NP-hard; meaning that there exists a polynomial-time reduction NP problems of the same nature to packing problems ie that solutions to packing problems can be used to solve NP problems (of the same nature) in polynomial time. However, the fly in the ointment is that polynomial-time algorithms for NP hard problems such as packing problems are not yet proved to exist. In fact, this is equivalent to stating the famous conjecture P = NP.\\

Packing problems have recovering problems as their dual optimization problems. This will prove useful later in the problem-solving phase. 