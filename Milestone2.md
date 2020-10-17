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
- file_alloc_page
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
- file_free_page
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
- file_read_page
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
- file_write_page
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
- header_read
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
- header_write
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
- open_table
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
- header_read, header_write는 과제 명세에는 없는 함수들이지만, 아니면 header page와 leaf/internal page type을 통합해야 했으므로 header 전용 read, write를 따로 만들었다. (또한 자주 사용하므로)
- open_table도 디스크와 직접 연결되는 함수이므로 file.c에 작성을 하였다.