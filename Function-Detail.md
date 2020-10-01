# Function Detail
## 1. insert
이 함수는 B+Tree에 새로운 value값을 추가하는 함수입니다.  
이 함수의 실행 과정은 다음과 같습니다.  
duplicate를 막기위해, [find](#13-find)함수를 쓰고 해당 키가 존재하면 root를 리턴합니다.  
```c
if (find(root, key, false) != NULL)
    return root;
```  
그 후 트리가 없다면 [start_new_tree](#2-start_new_tree)함수를 실행시킵니다.
```c
if (root == NULL) 
    return start_new_tree(key, pointer);
```  
트리가 있다면 다음과 같은 2가지 경우로 나뉩니다.  
리프노드에 value로 만든 record가 들어갈 공간이 있다면 [insert_into_leaf](#3-insert_into_leaf)함수를 
```c
if (leaf->num_keys < order - 1) {
    leaf = insert_into_leaf(leaf, key, pointer);
    return root;
}
```  
그렇지 않다면 [insert_into_leaf_after_splitting](#4-insert_into_leaf_after_splitting) 함수를 실행시킵니다.
```c
return insert_into_leaf_after_splitting(root, leaf, key, pointer);
```  

## 2. start_new_tree
새 Tree를 만드는 함수입니다.  
  
[make_leaf](#8-make_leaf)함수를 통해 새로운 노드를 생성하고 초기화 해주고 노드를 리턴합니다.  
```c
node * root = make_leaf();
root->keys[0] = key;
root->pointers[0] = pointer;
root->pointers[order - 1] = NULL;
root->parent = NULL;
root->num_keys++;
return root;
```  

## 3. insert_into_leaf
leaf의 적절한 곳에 키값을 넣는 함수입니다.  
  
while문을 통해 키가 들어갈 곳을 찾습니다.  
```c
insertion_point = 0;
while (insertion_point < leaf->num_keys && leaf->keys[insertion_point] < key)
    insertion_point++;
```  
키값이 들어가는 위치를 비워주기 위해서 오른쪽으로 한칸씩 미뤄줍니다.  
```c
for (i = leaf->num_keys; i > insertion_point; i--) {
    leaf->keys[i] = leaf->keys[i - 1];
    leaf->pointers[i] = leaf->pointers[i - 1];
}
```  
leaf노드에 넣으려는 값을 넣고 변경된 leaf노드를 리턴합니다.  
```c
leaf->keys[insertion_point] = key;
leaf->pointers[insertion_point] = pointer;
leaf->num_keys++;
return leaf;
```  

## 4. insert_into_leaf_after_splitting
넣으려는 리프에 공간이 없는경우 split을 해서 키값을 넣는 경우입니다.  
  
새로운 리프를 [make_leaf](#8-make_leaf)함수를 이용해서 만들어준다.  
```c
new_leaf = make_leaf();
```  
split을 위해 임시로 키와 pointer들을 담을 변수들을 생성하고 할당해준다.
```c
int * temp_keys;
void ** temp_pointers;
//...
temp_keys = malloc( order * sizeof(int) );
if (temp_keys == NULL) {
    perror("Temporary keys array.");
    exit(EXIT_FAILURE);
}

temp_pointers = malloc( order * sizeof(void *) );
//...(생략)
```
넣으려는 키값의 적절한 위치를 찾는다.
```c
insertion_index = 0;
while (insertion_index < order - 1 && leaf->keys[insertion_index] < key)
    insertion_index++;
```  
넣으려는 키를 포함한 모든 키와 pointer들을 temp들에게 넣어주고, 기존의 리프를 초기화한다.  
```c
for (i = 0, j = 0; i < leaf->num_keys; i++, j++) {
    if (j == insertion_index) j++;
    temp_keys[j] = leaf->keys[i];
    temp_pointers[j] = leaf->pointers[i];
}

temp_keys[insertion_index] = key;
temp_pointers[insertion_index] = pointer;

leaf->num_keys = 0;
```  
[cut](#12-cut)함수를 이용해 split할 위치를 찾는다.  
```c
split = cut(order - 1);
```  
split 값를 기준으로 왼쪽은 leaf에 오른쪽은 new_leaf에 키와 pointer를 넣어준다.
```c
for (i = 0; i < split; i++) {
    leaf->pointers[i] = temp_pointers[i];
    leaf->keys[i] = temp_keys[i];
    leaf->num_keys++;
}

for (i = split, j = 0; i < order; i++, j++) {
    new_leaf->pointers[j] = temp_pointers[i];
    new_leaf->keys[j] = temp_keys[i];
    new_leaf->num_keys++;
}
```  
그 후 pointer[order-1]오른쪽 leaf로 설정해준다.
```c
new_leaf->pointers[order - 1] = leaf->pointers[order - 1];
leaf->pointers[order - 1] = new_leaf;
```  
new_leaf와 leaf의 부모 노드를 [insert_into_parent](#5-insert_into_parent)함수로 설정해준다.  
```c
return insert_into_parent(root, leaf, new_key, new_leaf);
```  

## 5. insert_into_parent  
splitting한 이후 자식노드들의 새 부모노드를 집어 넣어준다.  
  
부모가 없으면 [insert_into_new_root](#7-insert_into_new_root)함수를 이용해 새로운 부모를 생성하고 자식들을 집어넣어준다.  
```c
if (parent == NULL)
    return insert_into_new_root(left, key, right);
```  
만약 있으면 get_left_index함수를 이용해 left_index를 가져오는데 이는 parent_node에 right를 연결시키고 새로운 parent가 넣을 자리를 찾기 위함이다.  
```c
left_index = get_left_index(parent, left);
```  
만약 parent node에 자리가 있다면 [insert_into_node](#11-insert_into_node)함수를 이용해 parent key값과 right를 넣는다.  
```c
if (parent->num_keys < order - 1)
    return insert_into_node(root, parent, left_index, key, right);
```  
자리가 없다면 다시 parent에 대해서 [insert_into_node_after_splitting](#6-insert_into_node_after_splitting)함수를 이용하여 splitting을 한 후 집어 넣어준다.  
```c
return insert_into_node_after_splitting(root, parent, left_index, key, right);
```  

## 6. insert_into_node_after_splitting
leaf node가 아닌 node를 splitting하는 함수이다.  
  
leaf node가 아닌 node에 공간이 부족할 경우 splitting 을 해야하는데 temp node를 만들어서 모든 정보를 넣은 다음 split할 점을 찾고 old_node와 new_node에 나눠주고 parent 재설정하는 기능을 한다.  

```c
for (i = 0, j = 0; i < old_node->num_keys + 1; i++, j++) {
    if (j == left_index + 1) j++;
    temp_pointers[j] = old_node->pointers[i];
}
// ...(생략)

new_node->pointers[j] = temp_pointers[i];
free(temp_pointers);
free(temp_keys);
new_node->parent = old_node->parent;
for (i = 0; i <= new_node->num_keys; i++) {
    child = new_node->pointers[i];
    child->parent = new_node;
}
```  
그 후 parent를 재설정하기 위해 [insert_into_parent](#5-insert_into_parent) 함수를 실행한다.  

## 7. insert_into_new_root
새로운 루트노드를 만들어서 left, right node들을 pointer에 연결하는 함수이다.  
  
새로운 root를 만들 때에는 [make_node](#9-make_node)함수를 이용한다.  

## 8. make_leaf
새 leaf를 만드는 함수이다.  
  
[make_node](#9-make_node)함수를 이용해서 만든다.  

## 9. make_node  
새로운 노드를 만들고 할당하고 초기화하는 함수이다.  

## 10. get_left_index
[insert_into_parent](#5-insert_into_parent)를 위해 right node를 left node와 같은 parent node에 연결 시키고, 새로운 parent key값을 넣기 위해 left node의 index를 찾는 것이다.  

```c
int left_index = 0;
while (left_index <= parent->num_keys && parent->pointers[left_index] != left)
    left_index++;
return left_index;
```  

## 11. insert_into_node
새로운 key와 pointer를 node에 집어 넣어주는 함수이다.  
  
node에 key값이 들어갈 자리와 right가 들어갈 자리를 left_index를 이용해 확보한 후 넣어준다.  
```c
int i;

for (i = n->num_keys; i > left_index; i--) {
    n->pointers[i + 1] = n->pointers[i];
    n->keys[i] = n->keys[i - 1];
}
n->pointers[left_index + 1] = right;
n->keys[left_index] = key;
n->num_keys++;
return root;
```  

## 12. cut
길이를 절반으로 잘라주는 함수이다. (정확히는 나누기 2한 후 반올림을 해주는 함수이다.)  

## 13. find
키가 참조하는 레코드를 찾아서 반환하는 함수이다.  
  
우선, 키 값이 위치할 법한 리프 노드를 [find_leaf](#14-find_leaf)함수를 이용해서 찾는다.  
```c 
node * c = find_leaf( root, key, verbose ); 
```  
만약 그 리프노드가 없거나 그 리프노드에 해당 key값이 없으면 NULL을 리턴한다.
```c 
if (c == NULL) return NULL;
for (i = 0; i < c->num_keys; i++)
    if (c->keys[i] == key) break;
if (i == c->num_keys) 
    return NULL; 
```  
아니면 키가 참조하고 있는 레코드를 리턴한다.  
```c 
return (record *)c->pointers[i];
```  

## 14. find_leaf
지정된 키가 포함되어 있거나 포함할 수 있는 리프 노드를 리턴하는 함수이다.  
  
트리가 없다면 NULL를 리턴한다.  
```c
node * c = root;
if (c == NULL) {
    if (verbose) 
        printf("Empty tree.\n");
    return c;
}
```  
키가 위치할 만한 리프노드를 찾고 리턴한다.
```c
int i = 0;
//...(생략)
while (!c->is_leaf) {
//...(생략)
    i = 0;
    while (i < c->num_keys) {
        if (key >= c->keys[i]) i++;
        else break;
    }
    c = (node *)c->pointers[i];
}
```  

## 15. delete
키값을 제거하는 함수이다.  
  
해당 키값이 Tree에 있는 지 확인하기 위해 [find](#13-find)와 [find_leaf](#14-find_leaf)함수를 사용한다.
```c
key_record = find(root, key, false);
key_leaf = find_leaf(root, key, false);
```  
없으면 root를 리턴하고 키값이 존재하면 키값을 지우기 위해 [delete_entry](#16-delete_entry)함수를 실행한다.  
```c
if (key_record != NULL && key_leaf != NULL) {
    root = delete_entry(root, key_leaf, key, key_record);
    free(key_record);
}
```  

## 16. delete_entry
entry를 B+ tree에서 삭제하고 다시 정렬해주는 함수이다.  
  
삭제할 대상이 존재하는 node에서 [remove_entry_from_node](#17-remove_entry_from_node)함수를 이용해 key값과 pointer를 해당 node에서 제거한다.  
```c
n = remove_entry_from_node(n, key, pointer);
```
제거하려는 대상이 root이면 [adjust_root](#18-adjust_root) 함수를 이용해 root를 다시 설정한다.  
```c
if (n == root) 
    return adjust_root(root);
```  
노드의 최소 키값을 [cut](#12-cut)함수를 이용해서 찾는다. (order가 어떤 값인지 모르므로)
```c
min_keys = n->is_leaf ? cut(order - 1) : cut(order) - 1;
```  
최소 키값이 이상의 키들이 있다면 그대로 root를 리턴하면 되지만, 만약 그렇지 않다면 neighbor들과 합쳐야한다.  
[get_neighbor_index](#19-get_neighbor_index)함수를 이용해서 neighbor의 index를 가져오고 n과 neighbor을 양쪽 pointer으로 가지는 부모의 인덱스와 값을 가져온다.  
```c
neighbor_index = get_neighbor_index( n );
k_prime_index = neighbor_index == -1 ? 0 : neighbor_index;
k_prime = n->parent->keys[k_prime_index];
neighbor = neighbor_index == -1 ? n->parent->pointers[1] : 
    n->parent->pointers[neighbor_index];
```
만약에 neighbor의 키 갯수와 node의 키 갯수의 합이 허용량을 넘지 않을 경우 merge를 위해 [coalesce_nodes](#20-coalesce_nodes) 함수를 실행한다.  
```c
return coalesce_nodes(root, n, neighbor, neighbor_index, k_prime);
```  
허용량을 넘기면 재분배를 위해 [redistribute_nodes](#21-redistribute_nodes)함수를 실행한다.  
```c
return redistribute_nodes(root, n, neighbor, neighbor_index, k_prime_index, k_prime);
```  

## 17. remove_entry_from_node
node에서 key의 위치를 찾은 다음 제거하고 다시 shift해주는 함수이다.  
  
while문으로 위치를 찾고 그것의 오른쪽에 있는 키값들과 pointer들을 왼쪽으로 한 칸씩 옮겨준다.  
그 후 맨 오른쪽 pointer에 NULL을 넣어주어 빈공간으로 처리한다.  

## 18. adjust_root
root를 다시 조정해주는 함수이다.  
  
만약 root에 키 값이 존재한다면 다시 조정해 줄 필요가 없으므로 함수를 종료한다.
```c
if (root->num_keys > 0)
    return root;
```
존재하지 않으면 재조정해 줘야하는데  
root에 자식들이 존재한다면 root의 pointer[0]노드를 새로운 root노드로 설정한다.  
```c
if (!root->is_leaf) {
    new_root = root->pointers[0];
    new_root->parent = NULL;
}
```  
root가 leaf node라면 NULL을 리턴한다.  

## 19. get_neighbor_index
n의 neighbor 인덱스를 찾는 함수이다.  
  
만약 n이 n의 부모의 pointer[0]이라면 -1을 리턴한다.  
```c
for (i = 0; i <= n->parent->num_keys; i++)
    if (n->parent->pointers[i] == n)
        return i - 1;
```

## 20. coalesce_nodes
이 함수는 neighbor과 node를 merge시켜주는 함수이다.  
  
우선 기존 node가 leftmost이면 neighbor과 바꿔준다.  
```c
if (neighbor_index == -1) {
    tmp = n;
    n = neighbor;
    neighbor = tmp;
}
```  
만약 node가 leaf가 아니면 k_prime의 key(모든 pointer들을 집어 넣어주기 위해)와, node의 key와 pointer들을 neighbor에 모두 넣어주고 neighbor의 pointer들의 parent들을 재설정해준다.  
```c
neighbor->keys[neighbor_insertion_index] = k_prime;
neighbor->num_keys++;
n_end = n->num_keys;
for (i = neighbor_insertion_index + 1, j = 0; j < n_end; i++, j++) {
    neighbor->keys[i] = n->keys[j];
    neighbor->pointers[i] = n->pointers[j];
    neighbor->num_keys++;
    n->num_keys--;
}

neighbor->pointers[i] = n->pointers[j];

for (i = 0; i < neighbor->num_keys + 1; i++) {
    tmp = (node *)neighbor->pointers[i];
    tmp->parent = neighbor;
}
```  
만약 node가 leaf node일 경우도 역시 neighbor에 집어 넣어주는데 pointers[order-1]도 또한 재설정 한다. (오른쪽 노드를 가르키고 있는 포인터)  
```c
for (i = neighbor_insertion_index, j = 0; j < n->num_keys; i++, j++) {
    neighbor->keys[i] = n->keys[j];
    neighbor->pointers[i] = n->pointers[j];
    neighbor->num_keys++;
}
neighbor->pointers[order - 1] = n->pointers[order - 1];
```  
부모에 있는 제거될 키값도 제거하기 위해 [delete_entry](#16-delete_entry)를 호출한다.  
```c
root = delete_entry(root, n->parent, k_prime, n);
```  
그 후 동적할당을 해제하며 merge를 종료한다.  

## 21. redistribute_nodes
rotation하는 함수이다.  

만약 neighbor가 왼쪽에 있을 경우  
node가 리프이면 키와 pointer(pointers[order-1]제외)들을 한칸씩 오른쪽으로 옮긴 후에  
neighbor에서 맨 오른족 의 것을 가져오고 k_prime을 node의 [0]째 키값으로 바꿔준다.  
node가 리프가 아니면 모든 키와 pointer을 오른쪽으로 옮기고 neighbor의 rightmost pointer과 k_prime을 node에 넣고  
neighbor의 rightmost key value를 k_prime에 넣는다.  
```c
if (!n->is_leaf)
    n->pointers[n->num_keys + 1] = n->pointers[n->num_keys];
for (i = n->num_keys; i > 0; i--) {
    n->keys[i] = n->keys[i - 1];
    n->pointers[i] = n->pointers[i - 1];
}
if (!n->is_leaf) {
    n->pointers[0] = neighbor->pointers[neighbor->num_keys];
    tmp = (node *)n->pointers[0];
    tmp->parent = n;
    neighbor->pointers[neighbor->num_keys] = NULL;
    n->keys[0] = k_prime;
    n->parent->keys[k_prime_index] = neighbor->keys[neighbor->num_keys - 1];
}
else {
    n->pointers[0] = neighbor->pointers[neighbor->num_keys - 1];
    neighbor->pointers[neighbor->num_keys - 1] = NULL;
    n->keys[0] = neighbor->keys[neighbor->num_keys - 1];
    n->parent->keys[k_prime_index] = n->keys[0];
}
```  
만약 neighbor가 오른쪽에 있을 경우  
node가 리프이면 neighbor의 leftmost key와 pointer을 가져오고  
neighbor의 두번째 키 값을 k_prime으로 설정하고 neighbor의 key와 pointer을 왼쪽으로 shift해준다.  
(neighbor->pointers[order-1]은 shift에 포함되지 않는다.)  
node가 리프가 아니면 node에 k_prime과 neighbor의 pointers[0]를 node에 넣고  
neighbor->keys[0]를 k_prime으로 설정후 왼쪽으로 shift해준다.  
```c
if (n->is_leaf) {
    n->keys[n->num_keys] = neighbor->keys[0];
    n->pointers[n->num_keys] = neighbor->pointers[0];
    n->parent->keys[k_prime_index] = neighbor->keys[1];
}
else {
    n->keys[n->num_keys] = k_prime;
    n->pointers[n->num_keys + 1] = neighbor->pointers[0];
    tmp = (node *)n->pointers[n->num_keys + 1];
    tmp->parent = n;
    n->parent->keys[k_prime_index] = neighbor->keys[0];
}
for (i = 0; i < neighbor->num_keys - 1; i++) {
    neighbor->keys[i] = neighbor->keys[i + 1];
    neighbor->pointers[i] = neighbor->pointers[i + 1];
}
if (!n->is_leaf)
    neighbor->pointers[i] = neighbor->pointers[i + 1];
```  
그 후 node와 neighbor의 num_keys값을 조정하고 root를 리턴한다.  

