Welcome to the SimTrans wiki!

## SimTrans_Graph
| Modules | Description | Arguments | Return |
| -- | -------- | -------- | -- |
| add_node(n) | add n as a new node | *n*: node | N/A
| add_edge(n1, n2) | add a new edge between n1 and n2 | *n1*: start node <br> *n2*: end node | N/A
| add_w_edge(n1, n2, w) | add a new edge between n1 and n2 with weight w | *n1*: start node <br> *n2*: end node <br> *w*: edge weight | N/A
| update_w_edge(n1, n2, w) | update weight to the edge (n1,n2) if exists | *n1*: start node <br> *n2*: end node <br> *w*: edge weight | N/A
| update_w_all_edges(m_f, m_t, m_c) | update all edges weight with matrices | *m_f*: flow matrix <br> *m_t*: cost matrix <br> *m_c*: cost matrix | N/A
| update_flow(n1, n2, f) | update flow f for edge (n1,n2) |
| convert_w_edge(m_f, m_t, m_c) | convert edge flow, time, cost into dictionary |
| convert_cost(m_f, m_t, m_c) | cost function for each edge |
| get_all_nodes() | return all nodes in the graph |
| get_all_edges() | return all edges |
| get_all_paths(n1, n2) | get all path from n1 to n2 |
| get_paths_cost(n1, n2) | get the cost for each path from n1 to n2 |
| get_flow(n1, n2)() | get flow from n1 to n2 |
| remove_node(n) | remove node n with corresponding edges |
| remove_edge(n1, n2) | remove edge (n1,n2) if exists |
| print_graph() | print the entire graph |
| create_graph(M) | create a graph with matrix M |
| create_complete_tree_graph(m_size) | generate a complete graph with size |
| create_random_graph(m_size) | create a random graph with size |







