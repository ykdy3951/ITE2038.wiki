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


## 2. 추가된 함수
 buffer manager layer는 File, index manager layer 사이에 들어 가므로 상호에 연결을 위해 그리고 layered Architecture에 맞게 index manager layer에서 file에 접근하려면 buffer manager layer의 api를 중간에 거쳐야만 하므로 추가적인 함수 (API)들이 필요하게 되었다.
- ```int buf_read_page(int table_id, pagenum_t pagenum);``` : buffer에서 page를 읽어오는 함수이다. is_pinned를 올려주고 buffer의 ㅑindex를 리턴한다. 없으면 새롭게 file에서 가져오게 되는데 버퍼가 다 찼는가에 따라 2가지 경우로 나뉜다.
  - 다 찼을 경우 : LRU policy에 따라서 오래된 것 부터 search를 시작하여 pinned가 안된 곳을 찾는다. 찾았을 때, dirty 상태이면 file에 써준고, 입력해준다.
  - 공간이 남은 경우 : buffer header에 free buffer linked list에서 index 1개를 가져오고 그 index에 file을 넣어준다.
- ```int buf_write_page(int buffer_index);``` : 버퍼의 사용이 끝났음을 알리는 함수이며, is_pinned를 내리고 LRU Policy에 맞게 doubly linked list를 LRU에 맞게 다시 수정해주는 함수이다.
- ```int buf_get_page(int buffer_index, int table_id, pagenum_t pagenum);``` : file에서 buffer로 page를 가져오는 함수이다.
- ```int buf_put_page(int index);``` : buffer에서 file로 page를 넣는 함수이다.
- ```void buf_free_page(int table_id, pagenum_t pagenum);``` : page를 free page로 만드는 함수이다.
- ```int buf_alloc_page(int table_id);``` : 새로은 page를 할당하는 함수이다.

## 3. 변경된 점
- 기본적으로 여러 table (현재 project에서는 최대 10개의 table)을 다루어야 하므로 거의 모든 함수의 parameter에 unique table id가 들어가게 되었다.
- buffer의 index를 기억하는게 중요해졌다. 어디에 넣을 것인지 다시 탐색을 한다면 굉장히 오랜시간이 걸릴 것으로 판단하였다. (하지만 buffer_header의 head부분 부터 읽거나, hash table을 사용하면 조금 더 발전 시킬 수 있을 것 같다.)

## 4. Buffer Manager LRU 방식의 구현
- LRU를 나는 doubly linked list 방식으로 구현을 했는데 head 부분이 가장 최근에 사용한 buffer의 index이고 tail 부분이 가장 나중에 사용한 buffer의 index로 하였으며 head와 tail은 buffer의 header인 buf_header에 저장하도록 하였다.

## 5. Table 관리
- Shutdown하기 전 Table을 open했다가 close된 후 다시 열었을 때 같은 unique table id를 가져야 하므로 이를 위해서 새로운 structure을 만들었고 거기에 path name을 저장하여 기억하도록 하였다.
- 또한 table structure에 open의 횟수를 저장하도록 하여 10개가 넘지 않도록 하였다.

## 6. 고민했던 부분
### is_pinned
- 만약 모든 buffer가 is_pinned인 경우 : 만약 모든 buffer가 is_pinned가 되어있으면 ```exit(1);```을 하여 종료를 하도록 하는게 좋다고 판단을 하여서 그렇게 작동하도록 하였다.
### buffer의 빈공간
- buffer의 빈공간을 linear search로 찾을 까 생각해 봤었는데 고민하던중 page의 free_page 관리 기법이 생각이 났고 buffer header에 이를 linked list를 이용해서 관리하도록 하였다. 처음에 초기화 할 때 추가적으로 시간이 들기는 하지만, 사실 앞으로의 buffer관련 함수들을 더 많이 사용할 것이라고, buffer를 많이 사용할 것이라고 판단을 하였고 그 결과 비어있는 buffer의 index를 linked list (free page number 관리하듯이)를 이용해서 관리를 한다면 더 많은 시간적 측면에서 이득이라고 판단을 하였다. 

## 7. Buffer manager
- buffer의 유무에 대해서 1만개 씩 테스트를 해보았는데 (노트북에서 그 이상으로 하면 힘들어서 어쩔 수 없었다.) 상당한 속도측면에서 차이가 나는 것을 느낄 수 있었고 수업에서 들었던 것과 같이 Buffer의 유무가 굉장히 중요함을 알 수 있었다. 아직 지식적 측면이나 code를 구현하는 측면에서 부족함이 많기에 좀 더 보강을 해보고 싶다.