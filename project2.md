# Welcome to B+Tree
B+Tree

### 1. feature <hr>
##### 1.1. Insertion
Insertion is a feature that inserts a key.
- call path <hr/>
![insertion](uploads/cfca0d5f2d419ed32721ef47b5103048/insertion.png)

##### 1.2. Deletion
- call path <hr/>
![deletionDiagram](uploads/96f44013198e484adf6d27d9328bb6b2/deletionDiagram.png)

##### 1.3. Merge
- Merge는 coalesce_nodes함수에서 구현되었다.
##### 1.4. Split
- Split은 redistribute_nodes함수에서 구현되었다.
###### redistribute_nodes
    parameters : node * root, node * n, node * neighbor, int neighbor_index, int k_prime_index, int k_prime  
    1. Check whether the neighbor's position is left or right. if neighbor's position is left side, then you go 2.1. if not, you go 2.2.  
    2.1. If n is leaf


### 2. source <hr>
