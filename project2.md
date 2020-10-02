# Milestone1
## 1. feature
#### 1.0. functions
insertion과 deletion에 사용되는 함수들은 [Function Detail](project2/Function Detail)에서 확인 할 수 있다.
#### 1.1. Insertion
Insertion is a feature that inserts a key from B+Tree.  
View more detail, click here [insert](project2/Function Detail#1-insert)
- call path <hr/>
![insertionDiagram](uploads/4305db0cf643ed815a53b84051cb9f31/insertionDiagram.png)

#### 1.2. Deletion
Deletion is a feature that deletes a key from B+Tree.  
View more detail, click here [delete](project2/Function Detail#15-delete)
- call path <hr/>
![deletionDiagram](uploads/96f44013198e484adf6d27d9328bb6b2/deletionDiagram.png)

#### 1.3. Merge
- Merge는 [coalesce_nodes](project2/Function Detail#20-coalesce_nodes)함수에서 구현되었다.  
- 키 값을 제거한 후 한쪽의 키값이 너무 적어 balance를 유지 할 수 없을 때, neighbor node에 자리가 있을 때 key값이 제거된 node와 합쳐주는 방식으로 작동한다.
#### 1.4. Split
- Split은 [project2/insert_into_leaf_after_splitting](Function Detail#4-insert_into_leaf_after_splitting)과 [project2/insert_into_node_after_splitting](Function Detail#6-insert_into_node_after_splitting)함수에서 구현되었다.
- Split은 
## 2. design 

## 3. sources