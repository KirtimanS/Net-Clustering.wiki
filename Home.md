Welcome to the Sparse-Net-Clustering wiki!

Let's get started.
# **The Problem:**
When we were trying to come up with a graph creation and exploration tool to turn newspaper articles into graphs, we stumbled upon a problem. We wanted to analyse different areas of graph independently so that some sense may be made out of the huge graphs that we were getting. This algorithm was created to mitigate this problem. As mentioned  initially, this algorithm decomposes graphs into clusters which can be easily analysed and identified. A loose analogue could be the k-means clustering but without using the coordinates of each vertex(since we didn't have these).

# **Theory:**
We use an algorithm that takes a graph and clusters the vertices according to their nearness(number of hops) from a cluster center(Landmark). The way in which this is done is as follows:

1. Find the diameter of the graph and make the extremities Landmarks.
2. Look at the Central Node(Peel-1 vertex decomposition) and make that a Landmark as well.
3. Look at the leaves of traversal tree form of the graph and majorize the leaves.
4. Choose the maximally distant leaf from the center after majorization and make it a Landmark and remove it from the list of eligible leaves.
5. Repeat from step 3 till an upper bound for cluster centers is reached.

**Majorization:** Comparing arrays to see if all elements of one array are greater than all corresponding elements of the other array. 
For more information on theory and the whys and hows of the algorithm please drop an email to: kirtiman.sinha14@gmail.com
# **Input**
The input is an adjacency list of a graph. The vertex_ids should be unique integers. The format would look something as below:
``` 
vertex_id_1 vertex_id_2 vertex_id_3 
```
Here, the above means vertex_id_1 is connected via edges to vertex_id_2 and vertex_id_3. The input has to be taken from stdin. Minor changes can be made to take input from local machine. 

**Important**: We use spaces as delimiters, so please make sure that other delimiters aren't thrown into fray. Multiple white-spaces may cause problems as well. 

# **Output:**
There is a two part output separted by a series of hyphens. 
The first part gives you the vertex_id and its associated landmark like so(separated by a 0):
```
vertex_id_1 0 Landmark_1
```

The second part gives the information needed to construct the Sparse Net. This is as follows:
1. The first line after vertex landmark assignment is the vertex_ids for the main Spine.
2. The second and subsequent lines are the branches(going out of the main Spine) from the main Spine starting from the edges(leaves) of those branches back towards the main Spine. The last vertex_id on that line is from the main Spine. An example is :
```
----------------
vertex_1 vertex_2 vertex_3 vertex_4 vertex_5 vertex_6 
vertex_7 vertex_8 vertex_4
```
The first sequence of vertex_ids above is the main Spine and the second sequence is a sub-branch out of the main branch connected by ```vertex_4``` to the main branch.

The output is thrown in stdout.

**Caveat:** Please remember the algorithm is only guaranteed to work with connected graphs. Using it on disconnected graphs will more often than not produce undesirable results. 

