# Project4 - Lock Table
## 1. lock table
- 이번 과제의 목적은 앞으로 multi thread 기반의 DBMS를 만들기 위한 프로젝트이며 mutex와 condtion에 대한 이해를 요구한다.
- 나의 design
  - 우선 고민했던 부분들을 적어보도록 하겠다.
  - 1. hash table을 어떻게 구현해야 하는가?
     - STL unordered_map container를 사용하자
  - 2. lock list가 비워질 경우 lock table에서 그 entry를 제거 할 것인가?
     - 물론 공간을 더 확보한다는 장점이 발생할 순 있겠지만, 이미 불러온 table entry들은 자주 사용될 것이라고 판단하였고 시간적인 부분을 더 극복하고자 하기 위해서 제거하지 않기로 판단을 내렸다.
  - 3. lock object의 condition 관리
    - mutex와는 달리 condition은 lock object의 각각에 필요했는데, lock object를 sleep시키고 wake up을 시켜야 하기 때문에 lock_t의 member variable로 관리하는게 더 효율적이라고 판단을 하였다.
## 2. Type
```cpp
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
  - ```pthread_cond_t cond;```이 lock object의 멤버 변수 중 가장 중요한데, 이는 lock object를 sleep시키고 wake up시키는데 가장 영향을 미치는 부분이기도 하므로 멤버로 관리하려고 하였다.

## 3. hash table
- 본 프로젝트를 수행하기 위해서는 ```hash table```이 요구되었는데, hash table은 c++의 stl인 ```unordered_map```이라는 container를 활용함으로써 구현을 하였다.
- ```unordered_map```
  - hash table의 key로 table_id과 key가 이용되므로 이 두 가지 type에 대한 hash function을 새로 만들어야 했고 ```table_id + key * 100```정도로 잡았다.
```cpp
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
- 1. ```init_lock_table```
  - 이 function은 이번 프로젝트에서 lock table과 관련된 변수를 초기화하는 함수이다.
- 2. ```lock_acquire```
  - 이 function은 lock object를 할당하고 lock list에 추가하는 함수이다. 이 function은 과제 명세에 따르면 크게 2가지 경우로 나뉘는데 이는 다음과 같다.
    - predecessor가 존재할 때 : 추가할 lock object가 맨 앞 (head)가 될 때까지 sleep시켜준다. 
    - predecessor가 존재하지 않을 때 : 새 lock object를 return 한다.
- 3. ```lock_release```
  - 이 function은 lock object의 사용이 끝났으면 제거하는 함수이다. lock list에서 parameter인 lock object를 제거하며 만약 뒤에 lock object가 있으면 깨워주고 return한다.
### 4.2 ```int init_lock_table(void)```
```cpp
pthread_mutex_t lock_table_latch;
int init_lock_table()
{
	/* DO IMPLEMENT YOUR ART !!!!! */
	lock_table_latch = PTHREAD_MUTEX_INITIALIZER;
	return 0;
}
```
- lock_table_latch를 전역변수로 설정을 하였으며 init함수 실행 시 이 변수만 PTHREAD_MUTEX_INITIALIZER로 초기화 시켜주었다.
### 4.3 ```lock_t *lock_acquire(int table_id, int64_t key)```
```cpp
lock_t *lock_acquire(int table_id, int64_t key)
{
	// cout << "ACQUIRE\n";
	/* ENJOY CODING !!!! */
	pthread_mutex_lock(&lock_table_latch);

	auto location = lock_table.find({table_id, key});

	if (location == lock_table.end())
	{
		table_entry_t new_entry;
		init_entry(&new_entry, table_id, key);
		lock_t *new_lock = (lock_t *)malloc(sizeof(lock_t));
		init_lock(new_lock);
		new_lock->state = ACQUIRED;
		new_entry.head = new_entry.tail = new_lock;
		lock_table.insert({{table_id, key}, new_entry});
		new_lock->sentinel = &(*lock_table.find({table_id, key})).second;
		pthread_mutex_unlock(&lock_table_latch);
		return new_lock;
	}
	else
	{
		if ((*location).second.head == NULL)
		{
			lock_t *new_lock = (lock_t *)malloc(sizeof(lock_t));
			init_lock(new_lock);
			new_lock->state = ACQUIRED;
			new_lock->sentinel = &(*location).second;
			(*location).second.head = (*location).second.tail = new_lock;
			pthread_mutex_unlock(&lock_table_latch);
			return new_lock;
		}
		else
		{
			table_entry_t *temp = &(*location).second;
			lock_t *new_lock = (lock_t *)malloc(sizeof(lock_t));
			init_lock(new_lock);
			new_lock->state = WAITING;
			new_lock->sentinel = temp;

			lock_t *tmp_tail = temp->tail;
			tmp_tail->next = new_lock;
			new_lock->prev = temp->tail;

			temp->tail = new_lock;
			while (temp->head != new_lock)
			{
				pthread_cond_wait(&new_lock->cond, &lock_table_latch);
			}
			// new_lock->state = ACQUIRED;
			pthread_mutex_unlock(&lock_table_latch);
			return new_lock;
		}
	}
	pthread_mutex_unlock(&lock_table_latch);
	return nullptr;
}
```
- lock table은 전역 변수로 관리하였다.
- 이 함수의 작동방식은 다음과 같다.
  - 우선 table_id와 key값이 table에 존재하는지 파악한다.
  - 만약 존재한다면 predecessor가 있는지 확인한다.
  - predecessor가 있다면 predecessor가 없을 때까지 sleep시킨다.
### 4.4 ```int lock_release(lock_t *lock_obj)```
```cpp
int lock_release(lock_t *lock_obj)
{
	/* GOOD LUCK !!! */
	pthread_mutex_lock(&lock_table_latch);
	if (lock_obj->prev != NULL)
	{
		while (lock_obj->state != ACQUIRED)
		{
			pthread_cond_wait(&lock_obj->cond, &lock_table_latch);
		}
		table_entry_t *temp = lock_obj->sentinel;
		temp->head = lock_obj->next;

		free(lock_obj);
		if (temp->head != NULL)
		{
			temp->head->state = ACQUIRED;
			temp->head->prev = NULL;
			pthread_cond_signal(&temp->head->cond);
		}
		else
		{
			temp->tail = NULL;
			//lock_table.erase({temp->table_id, temp->key});
		}
	}
	else
	{
		table_entry_t *temp = lock_obj->sentinel;
		temp->head = lock_obj->next;

		free(lock_obj);
		if (temp->head != NULL)
		{
			temp->head->state = ACQUIRED;
			temp->head->prev = NULL;
			pthread_cond_signal(&temp->head->cond);
		}
		else
		{
			temp->tail = NULL;
			//lock_table.erase({temp->table_id, temp->key});
		}
	}
	pthread_mutex_unlock(&lock_table_latch);
	return 0;
}
```
- 이 함수의 작동 방식은 다음과 같다. 
  - 우선 parameter의 lock object가 head인지 검사를 한다. (unittest에서는 입력으로 head인 object만 주어지지만 혹시나 하는 경우를 대비하였다.)
    - head가 아니라면 head가 될 때까지 sleep을 시켜준다.
  - 제거 후 lock list의 head가 존재하면 ```pthread_cond_signal```함수를 이용하여 깨워주고 아니면 doubly linked list에 맞게 수정해준다.
