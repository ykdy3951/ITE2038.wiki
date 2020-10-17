# Project2 - Disk-based B+tree
## 1. file type
기본적인 타입들 같은 경우는 과제 명세에 나와있는 그대로를 따라가려고 하였다.
- record type (leaf page)
```c
//file.h
typedef struct record
{
    int64_t key;
    char value[120];
} record_t;
```
- branch factor type (internal page)
```c
//file.h
typedef struct branchFactor
{
    int64_t key;
    pagenum_t page_number;
} branch_factor_t;
```
- header page type
```c
//file.h
typedef struct headerPage
{
    pagenum_t free_page_number;
    pagenum_t root_page_number;
    uint64_t number_of_pages;
    char reserved[4072];
} header_page_t;
```
- header of page type (leaf, internal의 header)
```c
//file.h
typedef struct pageHeader
{
    pagenum_t parent_page_number; // next free page number
    int isLeaf;
    int number_of_keys;
    char reserved[104];
} page_header_t;
```
- leaf or internal page type (+ free page)
```c
//file.h
typedef struct pageNotHeader
{
    page_header_t header;
    union
    {
        pagenum_t right_sibling_number;
        pagenum_t one_more_page_number;
    };
    union
    {
        record_t records[31];
        branch_factor_t entries[248];
    };
} page_t;
```
- 처음에는 다 따로 만들어서 union을 시켜서 page type을 만들었으나 관리하기 힘들다는 점등과 leaf, internal에서 free를 이용하자라는 생각을 하게 되어 하나의 type으로 만들었다. 
- header page는 한 개만 쓰이므로 전역으로 설정하였다.
- free page는 isLeaf를 -1로 설정하여 구분할 수 있도록 하였다.
## 2. File Manager API
- ```pagenum_t file_alloc_page();```
- 새로운 페이지가 필요할 때 page number를 할당받기 위해 사용하는 함수이다. (insert 등에서 사용됨) 이 함수에서는 조건이 2가지로 나뉘는데 header page에 free_page_number가 있는 경우와 없는 경우로 나뉜다.
  - 기존에 free_page_number가 있는 경우 : free_page_number에 해당하는 page를 읽어오고 free_page가 linked list처럼 연결이 되어 있으므로 다음 free_page_number를 헤더에 저장한 뒤 기존의 free_page_number를 리턴한다. 
  - 기존에 free_page_number가 없는 경우 : 기존에 없는 page를 만들어야 하므로 현재의 page개수를 리턴하고 헤더에 총 page 갯수를 증가 시켜 주었다.
```c
//file.c
// Allocate an on-disk page from the free page list
pagenum_t file_alloc_page()
{
    page_t *new_free;

    header_read();

    pagenum_t free_num = header_page->free_page_number;
    new_free = (page_t *)malloc(sizeof(page_t));

    if (free_num)
    {
        file_read_page(free_num, new_free);
        header_page->free_page_number = new_free->header.parent_page_number;
    }

    else
    {
        free_num = header_page->number_of_pages;
        header_page->number_of_pages++;
    }
    header_write();
    header_read();
    free(new_free);

    return free_num;
}
```
- ```void file_free_page();```
- delete한 후 키 값이 0개 인 page를 free page로 만들어주는 함수이다. 우선 새로운 page를 할당을 받은 뒤 header에 있는 free page number를 새 페이지의 parent_page_number (next_free_page_number)를 저장하고 현 페이지를 header에 free page number에 저장 하는 그런 방식으로 동작한다.
```c
//file.c
// Free an on-disk page to the free page list
void file_free_page(pagenum_t pagenum)
{
    page_t *page = (page_t *)malloc(page_size);
    memset(page, 0, page_size);
    header_read();
    page->header.isLeaf = -1;
    page->header.parent_page_number = header_page->free_page_number;
    header_page->free_page_number = pagenum;

    file_write_page(pagenum, page);
    header_write();
    free(page);
}
```
- ```void file_read_page(pagenum_t pagenum, page_t *dest);```
- file에서 pagenum에 해당하는 page를 읽어오는 함수이다. pread라는 함수를 통해서 구현하였으며 pread의 return 값이 -1이면 에러를 표시하게 하였다.
```c
//file.c
// Read an on-disk page into the in-memory page structure(dest)
void file_read_page(pagenum_t pagenum, page_t *dest)
{
    int ret;
    ret = pread(fd, dest, page_size, pagenum * page_size);
    if (ret == error)
    {
        perror("pread");
    }
}
```
- ```void file_write_page(pagenum_t pagenum, const page_t *src);```
- file에 pagenum에 해당하는 부분에 page를 쓰는 함수이다. pwrite라는 함수를 통해서 구현하였으며 pwrite의 return 값이 -1이면 에러를 표시하게 하였다.
```c
//file.c
// Write an in-memory page(src) to the on-disk page
void file_write_page(pagenum_t pagenum, const page_t *src)
{
    int ret;
    ret = pwrite(fd, src, page_size, pagenum * page_size);
    if (ret == error)
    {
        perror("pwrite");
    }
}
```
- ```void header_read();```
- header page 부분을 읽어 오는 함수이다. header page를 전역으로 설정해 놔서 또 자주 헤더를 다시 읽기 때문에 새롭게 만들었다.
```c
//file.c
void header_read()
{
    int ret;
    ret = pread(fd, header_page, page_size, 0);
    if (ret == error)
    {
        perror("pread");
    }
}
```
- ```void header_write();```
- header page를 file에 쓰는 함수이다. header page를 전역으로 설정해 놔서 또 자주 헤더를 update 때문에 새롭게 만들었다.
```c
//file.c
void header_write()
{
    int ret;
    ret = pwrite(fd, header_page, page_size, 0);
    if (ret == error)
    {
        perror("pwrite");
    }
}
```
- ```int open_table(char *path_name);```
- 테이블을 오픈하고 테이블이 만들어지지 않으면 -1를 테이블이 있거나 만들어지면 unique table id를 리턴하는 함수이다. O_RDWR, O_SYNC, O_CREAT를 parameter에 넣어놔서 파일을 생성하고, 읽고 쓰며, sync(파일을 쓰고 읽을 때마다 동기화하는 기능)을 설정하였다. 또한 777를 설정해서 모든 권한을 갖도록 하였다.
```c
//file.c
int open_table(char *path_name)
{
    fd = open(path_name, O_RDWR | O_SYNC | O_CREAT, 0777);
    if (fd < 0)
    {
        fd = -1;
        return error;
    }
    memset(header_page, 0, sizeof(header_page_t));
    int flag = pread(fd, header_page, page_size, 0);
    if (flag != page_size || !header_page->number_of_pages)
    {
        header_page->root_page_number = 0;
        header_page->free_page_number = 0;
        header_page->number_of_pages = 1;
        header_write();
    }
    return fd;
}
```
### 부가설명
- header_read, header_write는 과제 명세에는 없는 함수들이지만, 아니면 header page와 leaf/internal page type을 통합해야 했으므로 header 전용 read, write를 따로 만들었다. (또한 자주 사용하므로)
- open_table도 디스크와 직접 연결되는 함수이므로 file.c에 작성을 하였다.

## 3. find, insert, delete
### 3.1 find
- 변화된 부분
### 3.2 insert
### 3.3 delete
## 4. delayed merge

## 5. 부가적인 함수

## 6. 고민했던 부분