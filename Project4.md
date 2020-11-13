# Project4 - Lock Table
## 1. lock table
- 이번 과제의 목적은 앞으로 multi thread 기반의 DBMS를 만들기 위한 프로젝트이며 mutex와 condtion에 대한 이해를 요구한다.
## 2. Type
```c
struct table_entry_t // table의 entry type이다.
{
	int table_id; // table id
	int64_t key; // key
	lock_t *tail; // lock list의 tail
	lock_t *head; // lock list의 head
};

struct lock_t // lock list를 구성하는 데 필요한 lock type
{             // double linked list 형태로 되어있다.
	lock_t *prev; // 앞쪽의 lock type
	lock_t *next; // 뒤의 lock type
	table_entry_t *sentinel; // table entry를 가리키는 변수
	lock_state state; // lock state를 저장하는 type
	pthread_cond_t cond; // pthread condition을 저장하는 변수
};

unordered_map<pair<int, int64_t>, table_entry_t, HashFunction> lock_table;
```
- table_entry_t : table을 이루고 있는 각각의 entry에 대한 type이며 lock list를 가리켜야하므로 lock_t인 head와 tail을 가리키게 하였다.  
- lock_t : lock list의 각각의 entry에 대한 type이며 이전, 이후의 lock_t과 lock list를 위해 필요한 멤버 변수들을 담았다.

## 3. hash table
- 본 프로젝트를 수행하기 위해서는 ```hash table```이 요구되었는데, hash table은 c++의 stl인 ```unordered_map```이라는 container를 활용함으로써 구현을 하였다.
- ```unordered_map```
  - hash table의 key로 table_id과 key가 이용되므로 이 두 가지 type에 대한 hash function을 새로 만들어야 했고 ```table_id + key * 100```정도로 잡았다.
```c
class HashFunction
{
public:
    size_t operator()(const pair<int, int64_t> &p) const
    {
        int table_id = p.first;
        int64_t key = p.second;
        long long res = table_id + key * 100;
        return res;
    }
};

unordered_map<pair<int, int64_t>, table_entry_t, HashFunction> lock_table;
```

## 4. Function
### 4.1 필요한 function
- 본 프로젝트를 수행하기 위해 반드시 필요한 function들을 적을 것이며 아래에서 더 자세히 서술할 것이다.
- 1. ```lock_acquire```
  - 이 function은 lock을 사용하겠다는 
### 4.2
### 4.3
### 4.4
### 4.5