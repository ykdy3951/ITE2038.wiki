# Project3 - Buffer management
## 1. 추가된 type
```c
// Buffer Structure
typedef struct bufferStructure
{
    union
    {
        header_page_t *header_page;
        page_t *page;
    };
    int table_id; // table id
    pagenum_t page_num; // page number를 담는 변수
    int is_dirty; // dirty인지 (변경사항은 있는지)
    int is_pinned; // pinned 되어있는 상태인지 (사용 중인)
    int prev; // 이전 (최근 사용된 index)
    int next; // 다음 (나중에 사용된 index)
} buf_t;
// 남은 buffer를 공간 위한 free buffer type
typedef struct free_buf_t
{
    int buf_index; // free butter type pointer
    struct free_buf_t *next; // next를 가리킴
} free_buf_t;
// buffer의 header
typedef struct bufferHeader
{
    int buf_size; // buffer의 사이즈를 담는 변수
    int used_size; // buffer의 사용중인 사이즈를 담는 변수
    int head; // buffer의 head index를 담는 변수 (가장 최근에 사용중인 index)
    int tail; // buffer의 tail index를 담는 변수 (가장 나중에 사용중인 index)
    free_buf_t *free; // free butter type pointer
} buf_header_t;
// table들을 다루기 위한 structure
typedef struct tableStruct
{
    int fd_table[11]; // open된 table들의 fd를 기록하는 배열  
                      // index는 unique table id이다.
    char *table_path[11]; // file의 path를 기록하는 type
    int num_of_open; // open된 갯수
    int num_of_table; // 현재 갯수
} table_t;
```
비어있는 buffer는 linked list 구조를 통해서 빠르게 비어있는 page를 가져올 수 있도록 하였다. table들의 path를 저장하도록 하여 닫았더라도 다시 열었을 때 같은 unique table id가 나오도록 설계하였다.


## 추가된 함수
 