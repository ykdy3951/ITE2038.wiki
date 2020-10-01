# Function Detail
## 1. node * insert( node * root, int key, int value )
이 함수는 B+Tree에 새로운 value값을 추가하는 함수입니다.
이 함수의 실행 과정은 다음과 같습니다. 
duplicate를 막기위해, find함수를 씁니다.
그 후 트리가 없다면 start_new_tree함수를 실행시킵니다.
만약 트리가 있는 경우 넣으려는 곳이 차있는지 판별하는데 공간이 남는다면  insert_into_leaf함수를 그렇지 않다면 insert_into_leaf_after_splitting 함수를 실행시킵니다.
## 2. 