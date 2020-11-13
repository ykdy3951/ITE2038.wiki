# Project4 - Lock Table
## 1. Type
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
  - ```lock_t* prev``` :  