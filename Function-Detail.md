# Function Detail
## 1. insert
이 함수는 B+Tree에 새로운 value값을 추가하는 함수입니다.  
이 함수의 실행 과정은 다음과 같습니다.  
duplicate를 막기위해, find함수를 쓰고 해당 키가 존재하면 root를 리턴합니다.  
```
if (find(root, key, false) != NULL)
    return root;
```  
그 후 트리가 없다면 start_new_tree함수를 실행시킵니다.
```
if (root == NULL) 
    return start_new_tree(key, pointer);
```  
트리가 있다면 다음과 같은 2가지 경우로 나뉩니다.  
리프노드에 value로 만든 record가 들어갈 공간이 있다면 insert_into_leaf함수를 
```
if (leaf->num_keys < order - 1) {
    leaf = insert_into_leaf(leaf, key, pointer);
    return root;
}
```  
그렇지 않다면 insert_into_leaf_after_splitting 함수를 실행시킵니다.
```
return insert_into_leaf_after_splitting(root, leaf, key, pointer);
```  

## 2. start_new_tree
새 Tree를 만드는 함수입니다.  
  
make_leaf함수를 통해 새로운 노드를 생성하고 초기화 해주고 노드를 리턴합니다.  
```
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
```
insertion_point = 0;
while (insertion_point < leaf->num_keys && leaf->keys[insertion_point] < key)
    insertion_point++;
```  
키값이 들어가는 위치를 비워주기 위해서 오른쪽으로 한칸씩 미뤄줍니다.  
```
for (i = leaf->num_keys; i > insertion_point; i--) {
    leaf->keys[i] = leaf->keys[i - 1];
    leaf->pointers[i] = leaf->pointers[i - 1];
}
```  
leaf노드에 넣으려는 값을 넣고 변경된 leaf노드를 리턴합니다.  
```
leaf->keys[insertion_point] = key;
leaf->pointers[insertion_point] = pointer;
leaf->num_keys++;
return leaf;
```  

## 4. insert_into_leaf_after_splitting
넣으려는 리프에 공간이 없는경우 split을 해서 키값을 넣는 경우입니다.  
  
새로운 리프를 make_leaf함수를 이용해서 만들어줍니다.  
```
new_leaf = make_leaf();
```  




## 4. find
키가 참조하는 레코드를 찾아서 반환하는 함수이다.  
우선, 키 값이 위치할 법한 리프 노드를 find_leaf함수를 이용해서 찾는다.  
``` node * c = find_leaf( root, key, verbose ); ```  
만약 그 리프노드가 없거나 그 리프노드에 해당 key값이 없으면 NULL을 리턴한다.
``` 
if (c == NULL) return NULL;
for (i = 0; i < c->num_keys; i++)
    if (c->keys[i] == key) break;
if (i == c->num_keys) 
    return NULL; 
```  
아니면 키가 참조하고 있는 레코드를 리턴한다.  
```return (record *)c->pointers[i];```  

## 3. find_leaf
지정된 키가 포함되어 있거나 포함할 수 있는 리프 노드를 리턴하는 함수이다.  
트리가 없다면 NULL를 리턴한다.  
```
node * c = root;
if (c == NULL) {
    if (verbose) 
        printf("Empty tree.\n");
    return c;
}
```  
키가 위치할 만한 리프노드를 찾고 리턴한다.
```
int i = 0;
...(생략)
while (!c->is_leaf) {
...(생략)
    i = 0;
    while (i < c->num_keys) {
        if (key >= c->keys[i]) i++;
        else break;
    }
    c = (node *)c->pointers[i];
}
```  