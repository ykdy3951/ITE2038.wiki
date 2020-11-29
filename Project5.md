# Project5 - concurrency control
## 1. project의 목적
- 이번 project의 목적은 concurrency control을 2가지 option에 대해서 설계 및 제작을 하는 것이다. 
- transaction에 포함된 함수는 다음과 같으며 아래에서 더 설명하겠다.
  - db_find : SHARED mode
  - db_update : EXCLUSIVE mode
- 또한 이번 project에서 중요한 것은 deadlock detection 및 transaction abort를 해야하는데 이 부분이 가장 중요할 것으로 보인다.
## 2. lock mode
- lock mode는 2가지가 있다.
- 1. SHARED mode
  - SHARED mode에 해당하는 함수는 db_find이다.
- ```int db_find(int table_id, int64_t key, char* ret_val, int trx_id)```
```c

```    
- 2. EXCLUSIVE mode
  - EXCLUSIVE mode에 해당하는 함수는 db_update이다.
- ```int db_update(int table_id, int64_t key, char* values, int trx_id)```
```c
```
## 3. deadlock detect
- 
## 4. abort and rollback
