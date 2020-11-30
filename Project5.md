# Project5 - concurrency control
## 1. project의 목적
- 이번 project의 목적은 concurrency control을 2가지 option에 대해서 설계 및 제작을 하는 것이다. 
- transaction에 포함된 함수는 다음과 같으며 아래에서 더 설명하겠다.
  - db_find : SHARED mode
  - db_update : EXCLUSIVE mode
- 또한 이번 project에서 중요한 것은 deadlock detection 및 transaction abort를 해야하는데 이 부분이 가장 중요할 것으로 보인다.
## 2. structure
- 다음은 새롭게 만들어진 구조체들이다.
```c
class trx_t
{
public:
    int trx_id;
    // vector<lock_t *> trx_list;
    lock_t *trx_head;
    lock_t *trx_tail;
    bool is_aborted;
    trx_t()
    {
        trx_id = 0;
        trx_head = NULL;
        trx_tail = NULL;
        is_aborted = false;
    }
    trx_t(int trx_id)
    {
        trx_id = trx_id;
        trx_head = NULL;
        trx_tail = NULL;
        is_aborted = false;
    }
};
extern int global_trx_id;
extern pthread_mutex_t trx_mgr_latch;
extern unordered_map<int, trx_t *> trx_table;

class undo_log_t
{
public:
    int64_t key;
    char *prev;
    undo_log_t(int64_t key)
    {
        this->key = key;
        prev = NULL;
    }
    undo_log_t(int64_t key, char *value)
    {
        this->key = key;
        prev = (char *)malloc(120);
        strcpy(prev, value);
    }
};

```
- trx를 위한 hash table이 필요하므로 trx_t을 만들어 trx_t*를 entry로 하는 hash table을 생성을 하였다.
- trx의 작동 순서는 다음과 같다.
  - ```trx_begin```
    - ```db_find``` or ```db_update```
      - ```lock_acquire```
        - ```deadlock_detect```
      - (```trx_abort```) 
  - ```trx_commit```
    - ```lock_release```
- ```undo_log_t``` : 이 class는 deadlock이 발생하여 rollback을 해야하는 경우가 발생을 하였을 때 값을 변경하기전에 이 공간에 백업을 시키는 용도로 사용이되는 공간이다.
  - 외부에 새로운 변수에 담는 것보다 lock_t의 멤버로 넣는게 접근이 더 낫다고 판단하였고 그렇기에 lock_t의 멤버로 undo_log_t *를 넣게 되었다.
## 3. lock mode
- lock mode는 2가지가 있다.
### 3.1. SHARED mode
  - SHARED mode에 해당하는 함수는 db_find이다.
- ```int db_find(int table_id, int64_t key, char* ret_val, int trx_id)```
```c
int db_find(int table_id, int64_t key, char *ret_val, int trx_id)
{
    if (trx_id == 0)
    {
        // 닫혀있거나 열리지 않은 테이블이면 종료
        if (table->fd_table[table_id] == -1)
        {
            printf("[ERROR] YOU HAVE TO OPEN THE EXISTING DATA FILE.\n");
            return fail;
        }

        // buffer가 없는 경우 종료
        if (buf == NULL)
        {
            printf("[ERROR] NO BUFFER.\n");
            return fail;
        }

        page_t *page;

        pagenum_t pagenum = find_leaf(table_id, key);
        if (pagenum == 0)
        {
            return fail;
        }

        int page_idx = buf_read_page(table_id, pagenum);
        page = buf[page_idx].page;
        int i;
        for (i = 0; i < page->header.number_of_keys; i++)
        {
            if (page->records[i].key == key)
            {
                strcpy(ret_val, page->records[i].value);
                buf_write_page(page_idx);
                return success;
            }
            else if (page->records[i].key > key)
            {
                break;
            }
        }
        buf_write_page(page_idx);
        return fail;
    }

    // 닫혀있거나 열리지 않은 테이블이면 종료
    if (table->fd_table[table_id] == -1)
    {
        printf("[ERROR] YOU HAVE TO OPEN THE EXISTING DATA FILE.\n");
        return fail;
    }

    // buffer가 없는 경우 종료
    if (buf == NULL)
    {
        printf("[ERROR] NO BUFFER.\n");
        return fail;
    }

    pthread_mutex_lock(&trx_mgr_latch);
    if (trx_table.find(trx_id) == trx_table.end())
    {
        pthread_mutex_unlock(&trx_mgr_latch);
        return ABORTED;
    }
    pthread_mutex_unlock(&trx_mgr_latch);

    pagenum_t pagenum = find_leaf(table_id, key);
    if (!pagenum)
    {
        return fail;
    }
    int buffer_idx = buf_read_page(table_id, pagenum);
    buf_write_page(buffer_idx);

    lock_t *lock = lock_acquire(table_id, key, trx_id, SHARED);
    undo_log_t *log = new undo_log_t(key);
    log->prev = ret_val;
    lock->log = log;

    if (lock == nullptr)
    {
        ret_val = NULL;
        delete log;
        return fail;
    }

    if (lock->state == ABORT)
    {
        // cout << "ABORT" << endl;
        trx_abort(trx_id);
        return ABORTED;
    }

    buffer_idx = buf_read_page(table_id, pagenum);
    page_t *page = buf[buffer_idx].page;
    for (int i = 0; i < page->header.number_of_keys; i++)
    {
        if (page->records[i].key == key)
        {
            strcpy(ret_val, page->records[i].value);
            pthread_mutex_unlock(&buf[buffer_idx].page_latch);
            return success;
        }
        else if (page->records[i].key > key)
        {
            break;
        }
    }
    buf_write_page(buffer_idx);
    return fail;
}
```
  - 기존에 db_find를 사용하고 있는 함수들을 위해서 ```trx_id```를 default parameter로 설정을 하였다.
     
### 3.2. EXCLUSIVE mode
  - EXCLUSIVE mode에 해당하는 함수는 db_update이다.
- ```int db_update(int table_id, int64_t key, char* values, int trx_id)```
```c
int db_update(int table_id, int64_t key, char *values, int trx_id)
{

    // 닫혀있거나 열리지 않은 테이블이면 종료
    if (table->fd_table[table_id] == -1)
    {
        printf("[ERROR] YOU HAVE TO OPEN THE EXISTING DATA FILE.\n");
        return fail;
    }

    // buffer가 없는 경우 종료
    if (buf == NULL)
    {
        printf("[ERROR] NO BUFFER.\n");
        return fail;
    }

    pthread_mutex_lock(&trx_mgr_latch);
    if (trx_table.find(trx_id) == trx_table.end())
    {
        pthread_mutex_unlock(&trx_mgr_latch);
        return ABORTED;
    }
    pthread_mutex_unlock(&trx_mgr_latch);

    // int ret = db_find(table_id, key, rollback);
    pagenum_t pagenum = find_leaf(table_id, key);
    undo_log_t *log = NULL;
    //

    if (!pagenum)
    {
        // pthread_mutex_unlock(&trx_mgr_latch);
        return fail;
    }
    // if (table_id == 0)
    // {
    //     printf("111111111111111111111111111\n");
    // }
    int buffer_idx = buf_read_page(table_id, pagenum);
    page_t *page = buf[buffer_idx].page;

    int i;
    for (i = 0; i < page->header.number_of_keys; i++)
    {
        if (page->records[i].key == key)
        {
            log = new undo_log_t(key, page->records[i].value);
            break;
        }
        else if (page->records[i].key > key)
        {
            buf_write_page(buffer_idx);
            return fail;
        }
    }
    buf_write_page(buffer_idx);

    lock_t *lock = lock_acquire(table_id, key, trx_id, EXCLUSIVE);

    if (lock == nullptr)
    {
        free(log->prev);
        delete log;
        return fail;
    }

    lock->log = log;

    if (lock->state == ABORT)
    {
        // cout << "ABORT" << endl;
        trx_abort(trx_id);
        return ABORTED;
    }
    // if (table_id == 0)
    // {
    //     printf("111111111111111111111111111\n");
    // }
    buffer_idx = buf_read_page(table_id, pagenum);
    // if (table_id == 0)
    // {
    //     printf("111111111111111111111111111\n");
    // }
    page = buf[buffer_idx].page;

    for (i = 0; i < page->header.number_of_keys; i++)
    {
        if (page->records[i].key == key)
        {
            break;
        }
    }
    strcpy(page->records[i].value, values);
    buf[buffer_idx].is_dirty = 1;
    buf_write_page(buffer_idx);

    return success;
}
```
## 4. deadlock detect
- deadlock을 찾는 것은 내 생각에는 방향성이 있는 graph에서 cycle을 찾는 것과 같다고 생각을 했고 dfs 알고리즘을 통해서 cycle을 찾는 방식으로 deadlock을 찾았다.
- 우선 deadlock_detect함수에서 필요한 graph 및 변수들을 생성을 한 후에 dfs 함수를 실행시켜 cycle을 찾는 방식으로 진행을 하게 되었다.
- deadlock_detect 함수는 lock_aquire시 check하는 형식으로 진행이 되며 만약 deadlock이 있으면 lock_state를 ABORT로 설정을 하고 trx_abort 함수를 실행하게 된다.
```c
bool dfs(int start, vector<int> *graph, int vst[])
{
    if (vst[start])
    {
        if (vst[start] == -1)
        {
            return true;
        }
        return false;
    }
    vst[start] = -1;
    for (int node : graph[start])
    {
        if (dfs(node, graph, vst))
        {
            return true;
        }
    }
    vst[start] = 1;
    return false;
}

bool deadlock_detect(int trx_id)
{
    pthread_mutex_lock(&trx_mgr_latch);
    if (trx_table.find(trx_id) == trx_table.end())
    {
        pthread_mutex_unlock(&trx_mgr_latch);
        return false;
    }

    auto temp_entry = trx_table[trx_id];
    lock_t *temp = temp_entry->trx_tail;
    // unordered_map<int, vector<int>> graph;
    vector<int> *graph = new vector<int>[global_trx_id + 1];

    int *vst = new int[global_trx_id + 1];
    bool result = false;

    // 앞에 자기자신이 있는 경우 예외 처리
    while (true)
    {
        lock_t *prev = temp->prev;
        if (prev == NULL)
            break;
        else
        {
            if (prev->owner_trx_id == temp->owner_trx_id)
            {
                temp = prev;
            }
            else
            {
                break;
            }
        }
    }
    temp = temp->prev;
    while (temp)
    {
        lock_t *prev = temp->prev;
        if (find(graph[trx_id].begin(), graph[trx_id].end(), temp->owner_trx_id) == graph[trx_id].end())
        {
            graph[trx_id].push_back(temp->owner_trx_id);
        }
        temp = prev;
    }
    temp = temp_entry->trx_head;
    while (temp != temp_entry->trx_tail)
    {
        lock_t *loop = temp->sentinel->tail;
        while (loop->owner_trx_id != trx_id)
        {
            lock_t *prev = loop->prev;
            if (find(graph[loop->owner_trx_id].begin(), graph[loop->owner_trx_id].end(), temp->owner_trx_id) == graph[loop->owner_trx_id].end())
            {
                graph[loop->owner_trx_id].push_back(trx_id);
            }
            loop = prev;
        }
        temp = temp->trx_next_lock;
    }
    // cout << 1 << endl
    //      << endl;
    result = dfs(trx_id, graph, vst);

    delete[] vst;
    delete[] graph;
    pthread_mutex_unlock(&trx_mgr_latch);
    return result;
}
```
## 5. abort and rollback
- deadlock이 발생하면 abort를 시켜야하는데 이를 위해서 trx_abort라는 함수를 만들었다. 
- rollback을 위해서 이전의 값을 저장하고 있는 공간이 필요하다고 생각을 했는데 lock_t 의 멤버 변수로 undo_log_t *log를 만들어서 넣게 되었다.
  - undo_log_t
```c
class undo_log_t
{
public:
    int64_t key;
    char *prev;
    undo_log_t(int64_t key)
    {
        this->key = key;
        prev = NULL;
    }
    undo_log_t(int64_t key, char *value)
    {
        this->key = key;
        prev = (char *)malloc(120);
        strcpy(prev, value);
    }
};
```
- log를 생성하여 이전의 값을 여기에 저장을 하고 abort가 될 경우 여기에 있는 값을 buffer에 저장하는 방식으로 작동이 되도록 하였다.
```c
void trx_abort(int trx_id)
{
    pthread_mutex_lock(&trx_mgr_latch);
    pthread_mutex_lock(&lock_table_latch);

    if (trx_table.find(trx_id) == trx_table.end())
    {
        pthread_mutex_unlock(&lock_table_latch);
        pthread_mutex_unlock(&trx_mgr_latch);
        return;
    }

    lock_t *lock = trx_table[trx_id]->trx_head;
    while (lock != NULL)
    {
        lock_t *temp = lock->trx_next_lock;

        if (lock->log != NULL)
        {
            if (lock->lock_mode == SHARED)
            {
                memset(lock->log->prev, 0, sizeof(char) * 120);
            }
            else
            {
                table_entry_t *entry = lock->sentinel;

                pagenum_t pagenum = find_leaf(entry->table_id, entry->key);
                int buff_idx = buf_read_page(entry->table_id, pagenum);
                page_t *page = buf[buff_idx].page;

                for (int i = 0; i < page->header.number_of_keys; i++)
                {
                    if (page->records[i].key == entry->key)
                    {
                        strcpy(page->records[i].value, lock->log->prev);
                        break;
                    }
                }
                buf_write_page(buff_idx);
            }
        }
        if (lock->state == ACQUIRED)
        {
            pthread_mutex_unlock(&lock_table_latch);
            lock_release(lock);
            pthread_mutex_lock(&lock_table_latch);
        }
        else
        {
            lock_t *prev = lock->prev;
            lock_t *next = lock->next;

            if (prev != NULL)
            {
                prev->next = next;
            }
            else
            {
                if (next != NULL)
                {
                    lock->sentinel->head = next;
                }
                else
                {
                    lock->sentinel->head = lock->sentinel->tail = NULL;
                }
            }
            if (next != NULL)
            {
                next->prev = prev;
            }
            else
            {
                lock->sentinel->tail = prev;
            }
            delete lock;
        }
        lock = temp;
    }
    pthread_mutex_unlock(&lock_table_latch);

    delete trx_table[trx_id];
    trx_table.erase(trx_id);

    pthread_mutex_unlock(&trx_mgr_latch);
}
```