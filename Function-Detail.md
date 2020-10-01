# Function Detail
## 1. insert
이 함수는 B+Tree에 새로운 value값을 추가하는 함수입니다.
이 함수의 실행 과정은 다음과 같습니다. 
duplicate를 막기위해, find함수를 씁니다.
그 후 트리가 없다면 start_new_tree함수를 실행시킵니다.
만약 트리가 있는 경우 넣으려는 곳이 차있는지 판별하는데 공간이 남는다면  insert_into_leaf함수를 그렇지 않다면 insert_into_leaf_after_splitting 함수를 실행시킵니다.

## 2. find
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