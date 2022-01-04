### Game Algorithm Idea

- Calculate the distance between each pokemon and agent and put them on priority queue
- Take the best couple and attach them together, by attaching the pokemon to the agent no other agent can take it
- Find the shortest path from the agent to his assigned pokemon using Dijkstra algorithm and let the agent follow the path
- Calculate the estimated time for each agent to reach his pokemon and take the minimum time, doing that by using motion time equation


<br/>
<br/>
<br/>
<br/>


### Graph Algorithms
- `Dijkstra Algorithm` for the shortest path between two nodes O(|V|*|V|)
- `Strongly connected components` to check weither the graph is connected there must be only **One** strongly connected
  component O(|V|+|E|)
- `center` algorithm using the shortest path O(|V| * |V| * |V|)
- `TSP` back-tracking algorithm N*(E+V*Log(V))
