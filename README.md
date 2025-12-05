# k-vertex-critical 
This repository contains code related to the paper 'Three-coloring triangle-free graphs without long forbidden paths'.
Three cases in this paper are computer-assisted. Each folder in this repository corresponds to one of the three cases. The code can be used as follows.


First, go to one of the three folders corresponding to a case, for example
```bash
cd P7FreeTriangleFreeStartFromL1
```

The program can be compiled by using
```bash
make
```

The program can be executed by using:
```bash
./generateKVertexCriticalGraphs -l7 -k3 20 < C3.g6 > 4VertexCriticalGraphs.g6
```
This will generate all 4-vertex-critical (P7,C3)-free graphs containing at most 20 vertices (and write them to a file called 4VertexCriticalGraphs.g6). The logs indicate that 20 can in fact be replaced by any larger constant (in other words, we found all 4-vertex-critical (P7,C3)-free graphs).
