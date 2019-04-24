Chromatic Number - Is the number of a graph which is the minimum number of colors in a proper coloring.

Greedy Coloring Algorithm
Procedure:
Color one vertex with color/or assign number 1.
Move to next uncolored vertex and color/number it the next lowest number that has not been used on any adjacent vertices.
Repeat until all vertices have been colored/numbered.

The Chromatic number is the minimum. But if we randomly start coloring/numbering vertices we may obtain a "proper" coloring
where no two adjacent vertices are of the same color, but we'll exceed the Chromatic Number. There is, however, a maximum number of 
different colors/numbers we can expect. 
The maximum number is calculated by looking at the degree sequence.
We add 1 to the largest degree. So with degree sequence (5,3,3,3,2,2,1,1), we can conclude that the Chromatic
Number of the graph is at most 6. 




