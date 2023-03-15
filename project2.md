# Milestone1
## 1. feature
#### 1.1. functions <hr/>
insertion과 deletion에 사용되는 함수들은 [Function Detail](https://github.com/ykdy3951/ITE2038/wiki/Function-Detail)에서 확인 할 수 있다.
#### 1.2. Insertion <hr/>
Insertion is a feature that inserts a key from B+Tree.  
View more detail, click here [insert](https://github.com/ykdy3951/ITE2038/wiki/Function-Detail#1-insert)
- call path <hr/>
![insertionDiagram](uploads/4305db0cf643ed815a53b84051cb9f31/insertionDiagram.png)
- [insert](https://github.com/ykdy3951/ITE2038/wiki/Function Detail#1-insert)에서 insertion하려는 key값이 leaf노드에 있으면 종료한다.
- [insert](https://github.com/ykdy3951/ITE2038/wiki/Function Detail#1-insert)에서 root가 없는 경우 [start_new_tree](https://github.com/ykdy3951/ITE2038/wiki/Function-Detail#2-start_new_tree)로 실행하고 종료한다.  
- [insert](https://github.com/ykdy3951/ITE2038/wiki/Function-Detail#1-insert)에서 키값이 들어갈 공간이 leaf에 있는가? 
  - 공간이 있다. [insert_into_leaf](https://github.com/ykdy3951/ITE2038/wiki/Function-Detail#3-insert_into_leaf)를 실행한다.  
  - 공간이 없다. [insert_into_leaf_after_splitting](https://github.com/ykdy3951/ITE2038/wiki/Function-Detail#4-insert_into_leaf_after_splitting)을 실행한다.  
- [insert_into_parent](https://github.com/ykdy3951/ITE2038/wiki/Function-Detail#5-insert_into_parent)에서 기존의 parent가 있는가? 
  - 기존의 parent가 없다. [insert_into_new_root](https://github.com/ykdy3951/ITE2038/wiki/Function-Detail#7-insert_into_new_root)를 실행한다.  
  - 기존의 parent가 있다. 그렇다면 parent node에 공간이 존재하는가? 
    - parent node에 공간이 있다. [insert_into_node](https://github.com/ykdy3951/ITE2038/wiki/Function-Detail#11-insert_into_node)를 실행시킨다.  
    - parent node에 공간이 없다. [insert_into_node_after_splitting](https://github.com/ykdy3951/ITE2038/wiki/Function-Detail#6-insert_into_node_after_splitting)을 실행시킨다.  

#### 1.3. Deletion <hr/>
Deletion is a feature that deletes a key from B+Tree.  
View more detail, click here [delete](https://github.com/ykdy3951/ITE2038/wiki/Function-Detail#15-delete)
- call path <hr/>
![deletionDiagram](uploads/96f44013198e484adf6d27d9328bb6b2/deletionDiagram.png)
- [delete](https://github.com/ykdy3951/ITE2038/wiki/Function-Detail#15-delete)에서 제거하려는 키값이 Tree에 존재하는가? 
  - 존재한다. [delete_entry](https://github.com/ykdy3951/ITE2038/wiki/Function-Detail#16-delete_entry)를 실행한다.  
  - 존재하지 않는다. [delete](https://github.com/ykdy3951/ITE2038/wiki/Function-Detail#15-delete)를 종료한다.
- [delete_entry](https://github.com/ykdy3951/ITE2038/wiki/Function-Detail#16-delete_entry)에서 제거된 키값이 들어있던 node가 root면 [adjust_root](https://github.com/ykdy3951/ITE2038/wiki/Function-Detail#18-adjust_root)를 실행시킨다.  
- [delete_entry](https://github.com/ykdy3951/ITE2038/wiki/Function-Detail#16-delete_entry)에서 제거된 키값이 들어있는 node가 최소키 갯수를 만족하는가?
  - 만족한다. [delete_entry](https://github.com/ykdy3951/ITE2038/wiki/Function-Detail#16-delete_entry)를 종료한다.
  - 만족하지 않는다. -> neighbor의 키갯수와 node의 키갯수가 허용량을 넘는가?
    - 넘는다. [redistribute_nodes](https://github.com/ykdy3951/ITE2038/wiki/Function-Detail#21-redistribute_nodes)를 실행한다.
    - 넘지 않는다. [coalesce_nodes](https://github.com/ykdy3951/ITE2038/wiki/Function-Detail#20-coalesce_nodes)를 실행한다.
#### 1.4. Merge <hr/>
- Merge는 [coalesce_nodes](https://github.com/ykdy3951/ITE2038/wiki/Function-Detail#20-coalesce_nodes)함수에서 구현되었다.  
- 키 값을 제거한 후 한쪽의 키값이 너무 적어 balance를 유지 할 수 없는 상황에서 neighbor node에 자리가 있을 때 key값이 제거된 node와 합쳐주는 방식으로 작동한다.  

#### 1.5. Split <hr/>
- Split은 [insert_into_leaf_after_splitting](https://github.com/ykdy3951/ITE2038/wiki/Function-Detail#4-insert_into_leaf_after_splitting)과 [insert_into_node_after_splitting](https://github.com/ykdy3951/ITE2038/wiki/Function-Detail#6-insert_into_node_after_splitting)함수에서 구현되었다.
- Split은 넣으려는 키값과 기존의 모든 key와 pointer들을 한 곳에 모은 뒤 split할 부분을 찾은 후 새로운 노드와 기존노드에 재분배하는 방식으로 작동한다. 그 후 [insert_into_parent](https://github.com/ykdy3951/ITE2038/wiki/Function-Detail#5-insert_into_parent)함수를 이용해 parent를 재설정해준다.  

## 2. Naive designs & required changes for building on-disk b+ tree 
필요해야하고 바꿔야할 목록은 다음과 같다.
- page type을 추가 및 각각의 용도에 맞게 설계해야한다. (Header page, Free page, Leaf page, Internal page) 
  - page type은 각각의 용도에 맞게 그리고 size에 맞게 만들어야한다. (page size : 4096bytes, record(key + value) : 128(8+120)bytes
- data file 읽기 및 쓰기를 할 수 있도록 file에서 tree로 tree에서 file로 데이터를 처리 할 수 있도록 해야한다.
- 기존의 insert, delete 등 disk-based b+tree에 적합하게 design된 즉 file manager API가 필요하다.
  - 적절한 pointer의 사용과 return값의 사용이 요구된다. (parameter로 pointer를 전달한다.)
- 기존의 modification 방식은 많은 disk I/O를 발생시켜 performance 상으로 안좋기 때문에 merge는 delayed merge 방식을 사용하도록 한다.