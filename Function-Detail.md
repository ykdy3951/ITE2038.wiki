# Function Detail
## 1. insert
이 함수는 B+Tree에 새로운 value값을 추가하는 함수입니다.  
이 함수의 실행 과정은 다음과 같습니다.  
duplicate를 막기위해, find함수를 쓰고 해당 키가 존재하면 root를 리턴합니다.  
```c
if (find(root, key, false) != NULL)
    return root;
```  
그 후 트리가 없다면 start_new_tree함수를 실행시킵니다.
```c
if (root == NULL) 
    return start_new_tree(key, pointer);
```  
트리가 있다면 다음과 같은 2가지 경우로 나뉩니다.  
리프노드에 value로 만든 record가 들어갈 공간이 있다면 insert_into_leaf함수를 
```c
if (leaf->num_keys < order - 1) {
    leaf = insert_into_leaf(leaf, key, pointer);
    return root;
}
```  
그렇지 않다면 insert_into_leaf_after_splitting 함수를 실행시킵니다.
```c
return insert_into_leaf_after_splitting(root, leaf, key, pointer);
```  

## 2. start_new_tree
새 Tree를 만드는 함수입니다.  
  
make_leaf함수를 통해 새로운 노드를 생성하고 초기화 해주고 노드를 리턴합니다.  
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
  
새로운 리프를 make_leaf함수를 이용해서 만들어준다.  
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
cut함수를 이용해 split할 위치를 찾는다.  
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
new_leaf와 leaf의 부모 노드를 insert_into_parent함수로 설정해준다.  
```c
return insert_into_parent(root, leaf, new_key, new_leaf);
```  

## 6. insert_into_parent  
splitting한 이후 자식노드들의 새 부모노드를 집어 넣어준다.  
  
부모가 없으면 insert_into_new_root함수를 이용해 새로운 부모를 생성하고 자식들을 집어넣어준다.  
```c
if (parent == NULL)
    return insert_into_new_root(left, key, right);
```  
만약 있으면 get_left_index함수를 이용해 left_index를 가져오는데 이는 parent_node에 right를 연결시키고 새로운 parent가 넣을 자리를 찾기 위함이다.  
```c
left_index = get_left_index(parent, left);
```  
만약 parent node에 자리가 있다면 insert_into_node함수를 이용해 parent key값과 right를 넣는다.  
```c
if (parent->num_keys < order - 1)
    return insert_into_node(root, parent, left_index, key, right);
```  
자리가 없다면 다시 parent에 대해서 splitting을 한 후 집어 넣어준다.  
```c
return insert_into_node_after_splitting(root, parent, left_index, key, right);
```  

## 7. insert_into_new_root
새로운 루트노드를 만들어서 left, right node들을 pointer에 연결하는 함수이다.  
  
새로운 root를 만들 때에는 make_node함수를 이용한다.  

## 8. make_node  
새로운 노드를 만들고 할당하고 초기화하는 함수이다.  

## 9. get_left_index
insert_into_parent를 위해 right node를 left node와 같은 parent node에 연결 시키고, 새로운 parent key값을 넣기 위해 left node의 index를 찾는 것이다.  

```
int left_index = 0;
while (left_index <= parent->num_keys && parent->pointers[left_index] != left)
    left_index++;
return left_index;
```  

## 10. insert_into_node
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

## 11. cut
길이를 절반으로 잘라주는 함수이다.

## 12. find
키가 참조하는 레코드를 찾아서 반환하는 함수이다.  
우선, 키 값이 위치할 법한 리프 노드를 find_leaf함수를 이용해서 찾는다.  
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

## 13. find_leaf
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