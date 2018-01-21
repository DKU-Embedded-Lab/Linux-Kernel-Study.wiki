# Ch 3.5 Management of Physical Memory
Buddy allocator 분석
## 3.5.1 Structure of the Buddy System

```c 
struct zone {
    ...
    struct free_list[MAX_ORDER];
    // buddy 를 위한 order 별 free page 들의 list
    ...
}
```

node 내의 각 zone 별로 page 들을 관리하며 

```c 
struct free_area {
    struct list_head    free_list[MIGRATE_TYPES];
    // free page 를 page block type 별로 묶기 위해 
    // migrate type 별로 free page block 을 연결한 것
    // migrate type 단위 page block 관리를 통해 MOVABLE, NON_MOVABLE 을
    // 분리하여 user domain 의 page 와 kernel domain 의 page 를 따로 관리하기 위함
    // 하지만 각 domain 의 page block 부족시 다른 domain 으로 fall back 가능
    // fall back order : MIGRATE_UNMOVABLE -> MIGRATE_RECLAIMABLE -> MIGRATE_MOVABLE
    //                   MIGRATE_MOVABLE -> MIGRATE_RECLAIMABLE -> MIGRATE_UNMOVABLE
    unsigned long       nr_free;
    // 현재 order 의 모든 page type 들의 free page 의 수
};
```

연속적인 page 들을 나타내는 page block 별로 free_list 를 통해 관리되며 nr_free 를 통해 각 order 에 현재 몇개의 page block 이 사용가능한지 나타낸다. order 에 해당하는 free 한 연속적 물리 memory 공간이 연결되고 node 의 각 zone 마다 free_list 를 가지고 있으며 이 free memory 정보는 zone 의 allocation fallback list 를 통해 다른 node 의 zone 들과 연결된다. 현재 zone 의 free list 에 있는 page 들을 통해 memory 할당 불가능 할 시, fallback list 의 다른 zone 의 page 를 할당해주게 된다. 

```c
// performance 이유로 각 node 는 node 별 CPU 에 해당하는 local node 에 memory 를 
// 할당하려 하지만 local 에 할당이 실패할 경우를 대비하여 memory allocation 을 위한 
// alternative node 의 list 를 가진다.
// zonelist  배열에서 뒷 entry 일수록 할당 우선순위가 낮음 
// 
// UMA 의 경우.. fallback list 의 초기화 결과
//  NODE : A, B, C (A->B->C)
//  ZONE : ZONE_HIGHMEM-2, ZONE_NORMAL-1, ZONE_DMA-0
//   위와 같다고할 때...
// 
//  node A 의 fallback list 할당 상태는...  
// 
//      node_zonelist[ZONELIST_FALLBACK]->_zonerefs[0] = A2
//      node_zonelist[ZONELIST_FALLBACK]->_zonerefs[1] = A1
//      node_zonelist[ZONELIST_FALLBACK]->_zonerefs[2] = A0
//      node_zonelist[ZONELIST_FALLBACK]->_zonerefs[3] = B2
//      node_zonelist[ZONELIST_FALLBACK]->_zonerefs[4] = B1
//      node_zonelist[ZONELIST_FALLBACK]->_zonerefs[5] = B0
//      node_zonelist[ZONELIST_FALLBACK]->_zonerefs[6] = C2
//      node_zonelist[ZONELIST_FALLBACK]->_zonerefs[7] = C1
//      node_zonelist[ZONELIST_FALLBACK]->_zonerefs[8] = C0
//
// NUMA 의 경우 ... 
//  node A 의 할당 순서가 C,B,D 라고 할때...
//      1
//   A ---- C
// 2 |      | 2
//   |      |
//   B ---- D
//      1
//                        |         32bit        |         64bit        |
//                        -----------------------------------------------
// current_zonelist_order | ZONELIST_ORDER_ZONE  |  ZONELIST_ORDER_NODE |
// < 32 bit 는... default 로 ZONELIST_ORDER_ZONE 
// 
//      node_zonelist[ZONELIST_FALLBACK]->_zonerefs[0]  = A HIGHMEM
//      node_zonelist[ZONELIST_FALLBACK]->_zonerefs[1]  = C HIGHMEM
//      node_zonelist[ZONELIST_FALLBACK]->_zonerefs[2]  = B HIGHMEM
//      node_zonelist[ZONELIST_FALLBACK]->_zonerefs[3]  = D HIGHMEM 
//      node_zonelist[ZONELIST_FALLBACK]->_zonerefs[4]  = A NORMAL
//      node_zonelist[ZONELIST_FALLBACK]->_zonerefs[5]  = C NORMAL
//      node_zonelist[ZONELIST_FALLBACK]->_zonerefs[6]  = B NORMAL
//      node_zonelist[ZONELIST_FALLBACK]->_zonerefs[7]  = D NORMAL
//      node_zonelist[ZONELIST_FALLBACK]->_zonerefs[8]  = A DMA
//      node_zonelist[ZONELIST_FALLBACK]->_zonerefs[9]  = C DMA
//      node_zonelist[ZONELIST_FALLBACK]->_zonerefs[10] = B DMA
//      node_zonelist[ZONELIST_FALLBACK]->_zonerefs[11] = D DMA
//   
//      node_zonelist[ZONELIST_NOFALLBACK]->_zonerefs[0] = A HIGHMEM
//      node_zonelist[ZONELIST_NOFALLBACK]->_zonerefs[1] = A NORMAL
//      node_zonelist[ZONELIST_NOFALLBACK]->_zonerefs[2] = A DMA
//
// < 64 bit 는... default 로 ZONELIST_ORDER_NODE >
//
//      node_zonelist[ZONELIST_FALLBACK]->_zonerefs[0]  = A NORMAL
//      node_zonelist[ZONELIST_FALLBACK]->_zonerefs[1]  = A DMA
//      node_zonelist[ZONELIST_FALLBACK]->_zonerefs[2]  = C NORMAL
//      node_zonelist[ZONELIST_FALLBACK]->_zonerefs[3]  = C DMA
//      node_zonelist[ZONELIST_FALLBACK]->_zonerefs[4]  = B NORMAL
//      node_zonelist[ZONELIST_FALLBACK]->_zonerefs[5]  = B DMA
//      node_zonelist[ZONELIST_FALLBACK]->_zonerefs[6]  = D NORMAL
//      node_zonelist[ZONELIST_FALLBACK]->_zonerefs[7]  = D DMA 
//
//      node_zonelist[ZONELIST_NOFALLBACK]->_zonerefs[0] = A NORMAL
//      node_zonelist[ZONELIST_NOFALLBACK]->_zonerefs[1] = A DMA

typedef struct pglist_data {
    struct zone node_zones[MAX_NR_ZONES];
    // 현재 node 에서 각 zone 에 해당하는 zone struct 배열 
    // DMA,DMA32,NORMAL,HIGHMEM,(MOVABLE)
    struct zonelist node_zonelists[MAX_ZONELISTS];
    // 두가지 zonelist 를 가지고 있음
    // 1. fallback 상황을 위해 다른 node 에 할당하기 위한 zonelist 
    //    현재 zone 에 memory 가 할당 불가능 할 때, 다른 node 에 memory 를 할당하기 위한
    //    우선순위 node list 이며 그 각 node 에 해당하는 zone 정보도 가지고 있음(fallback order) 
    // 2. fallback 이 없는 zonelist  
    //    현재 node 내에서의 zone type 별 fallback list
    int nr_zones;
    // 현재 node 가 가진 zone 의 수
    ...
}

struct zonelist {
    struct zoneref _zonerefs[MAX_ZONES_PER_ZONELIST + 1]; 
    // +1 은 list 의 end 를 위한 null pointer
};  

struct zonelist {
    struct zoneref _zonerefs[MAX_ZONES_PER_ZONELIST + 1]; 
    // +1 은 list 의 end 를 위한 null pointer
};  
```

## 3.5.2 Avoiding Fragmentation
kernel 은 fragmentation 을 피하기 위해 defragmentation, anti-fragmentation 의 방법을 사용한다. defragmentation 은 kcompactd 같은 kernel thread 에 의해 migrate scanner, free scanner 가 각각 memory 영역의 bottom, top 영역에서 부터 scan 을 수행해 page 를 migration 해줌으로써 연속적인 영역을 확보하는 것이고, anti-fragmentation 은 page 가 user domain 의 page, kernel domain 의 page 가 있기 때문에 kernel domain 의 page 의 경우엔 위치가 고정되어 migration 을 수행할 수 없으므로 애초에 user domain 의 page, kernel domain 의 page 를 각각 따로 관리하는 것이다. 즉. defragmentation 은 fragmentation 이 일어났을 때의 치료라고 볼 수 있고, anti-fragmentation 은 fragmentation 을 미연에 방지하기 위한 예방이라고 볼 수 있다. 이렇게 page 의 종류는 page table 을 통해 접근되는 user memory 인가, direct mapping 을 통해 접근되는 kernel memory 인가 등의 할당된 page 속성에 따라 아래와 같은 MIGRATE TYPE으로 나뉘어 진다. 

```c
enum {
    MIGRATE_UNMOVABLE,
    // memory 내에서 위치가 변경될 수 없고, 회수도 불가능한 page block
    // kernel domain page 들 중 core 부분의 page 에 속함. 
    MIGRATE_MOVABLE,
    // memory 내에서 위치 변경 가능 및 회수 가능한 page
    // user application 에 의해 할당된 page table 을 통해 mapping 되는 page block
    // page table 내의 mapping 정보 변경을 통해 위치가 변경 될 수 있음
    MIGRATE_RECLAIMABLE,
    // memory 내에서 이동이 불가능하지만, kswapd 등에 의해 page 회수가 가능한 page block
    MIGRATE_PCPTYPES,   /* the number of types on the pcp lists */
    MIGRATE_HIGHATOMIC = MIGRATE_PCPTYPES,
    // MIGRATE_RESERVE 가 삭제되고 추가된 것으로 high-order atomic allocation 을 위한 
    // page 들을 예약해둠(최대 전체 zone 의 1%)
#ifdef CONFIG_CMA
    MIGRATE_CMA,
    // 연속적 물리 memory 를 할당하는 CMA allocator 에 의해 관리되는 page block
#endif
#ifdef CONFIG_MEMORY_ISOLATION
    MIGRATE_ISOLATE,    /* can't allocate from here */
    // memory 회수 등의 작업이 진행되는 동안  기존 page list 에서 일단 
    // 분리시켜 놓기 위한 virtual page type
#endif
    MIGRATE_TYPES
};  
```

각 migration type 별로 free list 를 가지며 할당하려는 page block type 에 order 를 만족하는 page 가 없을 때, 다른 migration type 에 속한 page block 으로부터 page 를 받아오게 되며(fallback) 아래와 같은 순서로 fallback 이 된다. 

```c
// 각 MIGRATETYPE 별 해당 free list 에서 page 를 얻을 수 없을 시, 
// 다른 MIGRATETYPE 에서 받아오게 되는 순서(fallback list)
static int fallbacks[MIGRATE_TYPES][4] = {
    [MIGRATE_UNMOVABLE]   = { MIGRATE_RECLAIMABLE, MIGRATE_MOVABLE,   MIGRATE_TYPES },
    [MIGRATE_RECLAIMABLE] = { MIGRATE_UNMOVABLE,   MIGRATE_MOVABLE,   MIGRATE_TYPES },
    [MIGRATE_MOVABLE]     = { MIGRATE_RECLAIMABLE, MIGRATE_UNMOVABLE, MIGRATE_TYPES },
#ifdef CONFIG_CMA
    [MIGRATE_CMA]         = { MIGRATE_TYPES }, /* Never used */
#endif
#ifdef CONFIG_MEMORY_ISOLATION
    [MIGRATE_ISOLATE]     = { MIGRATE_TYPES }, /* Never used */
#endif
};
```

migration type 에 속한 하나의 page block 크기는 아래와 같은 크기로 구성된다. 

```c
#ifdef CONFIG_HUGETLB_PAGE
         
#ifdef CONFIG_HUGETLB_PAGE_SIZE_VARIABLE

/* Huge page sizes are variable */
extern unsigned int pageblock_order;

#else /* CONFIG_HUGETLB_PAGE_SIZE_VARIABLE */

#define pageblock_order     HUGETLB_PAGE_ORDER
// page block order 
#endif /* CONFIG_HUGETLB_PAGE_SIZE_VARIABLE */
    
#else /* CONFIG_HUGETLB_PAGE */

/* If huge pages are not used, group by MAX_ORDER_NR_PAGES */
#define pageblock_order     (MAX_ORDER-1)
// page block order
#endif /* CONFIG_HUGETLB_PAGE */

#define pageblock_nr_pages  (1UL << pageblock_order)
```

kernel 은 memory allocation 시에 gfp lag 에 설정된 allocation mask 를 통해 어느 migration type 의 free list 에 할당 요청을 할지 구분한다. __GFP_MOVABLE, __GFP_RECLAIMABLE 을 통해 type 을 알 수 있다.

```c
#define ___GFP_MOVABLE      0x08u 
// movable type 의 free_list 에 할당 요청
#define ___GFP_RECLAIMABLE  0x10u 
// reclaimable type 의 free list 에 할당 요청 

#define __GFP_MOVABLE   ((__force gfp_t)___GFP_MOVABLE) 
#define __GFP_RECLAIMABLE ((__force gfp_t)___GFP_RECLAIMABLE)
```

__GFP_MOVABLE 일 경우 MIGRATE_MOVABLE, __GFP_RECLAIMABLE 일 경우 MIGRATE_RECLAIMABLE 로 인지하며 둘다 설정되어 있지 않다면 MIGRATE_UNMOVABLE 로 인식한다. 

```c
// memory 할당 요청이 어느 migration type 에 해당되어야 하는지 확인
static inline int gfpflags_to_migratetype(const gfp_t gfp_flags)
{
    VM_WARN_ON((gfp_flags & GFP_MOVABLE_MASK) == GFP_MOVABLE_MASK);
    BUILD_BUG_ON((1UL << GFP_MOVABLE_SHIFT) != ___GFP_MOVABLE);
    BUILD_BUG_ON((___GFP_MOVABLE >> GFP_MOVABLE_SHIFT) != MIGRATE_MOVABLE);

    if (unlikely(page_group_by_mobility_disabled))
        return MIGRATE_UNMOVABLE;
    // mobility grouping 을 지원안할 시, 모든 free page 들을 MIGRATE_UNMOVABLE 의 
    // free list 를 통해 하나로 관리되기 때문에 MIGRATE_UNMOVABLE 반환
    /* Group based on mobility */
    return (gfp_flags & GFP_MOVABLE_MASK) >> GFP_MOVABLE_SHIFT;
    // MOVABLE 또는 RECLAIMABLE 인지 검사
}
```
zone 의 이러한 pageblock_nr_page 크기의 page block 들의 migrate type 을 관리하기 위해 pageblock_flags 필드를 가지고 있으며 ... 
zone 을 구성하는 type 별 page block 들은 kernel initialization 시에 구성된다.

FIXME
여기서 pageblock_flags 라는 필드가 각 page block 이 어떤 zone 에속하는 지에 대한 정보를 unsinged int 하나로 표현한다고? 말이되나?

```c
struct zone {
     ...
     unsigned long       *pageblock_flags;
     ...
}
```
fragmentation 을 방지하기 위한 anti-fragmentation 기법으로 user 가 설정해 놓을 시, virtual zone 인 ZONE_MOVABLE 을 지정하여 하나의 zone 내에 MOVABLE 만 모아 관리 할 수 있도록 가상 ZONE 을 구성할 수 있으며, highest physical zone 에서 page 를 받아 ZONE_MOVABLE 을 구성한다. 
