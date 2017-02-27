##Dijkstra's shortest path algorithm
####4.3.6.1
Dijkstra's shortest path algorithm is an algorithm designed to find the shortest path between two points separated by a series of _nodes_.

It compares each possibility of reaching that node and works out which will take the least distance or time (_or whatever unit the problem contains_).


![](https://upload.wikimedia.org/wikipedia/commons/5/57/Dijkstra_Animation.gif)


Here we can see Dijkstra's algorithm comparing all the values and finding the shortest path of 1>3>6>5 with a distance of 20.

The "∞" symbol is a placeholder for a node which hasn't been visited yet, so that no matter what comparisons made to it, the distance is smaller than its placeholder value.


![](https://upload.wikimedia.org/wikipedia/commons/2/23/Dijkstras_progress_animation.gif)


This shows Dijkstra's algorithm in a more mainstream use, with distance represented as shade of colour and distance between nodes being constant. It can be used to find efficient paths for computers in a certain environment.