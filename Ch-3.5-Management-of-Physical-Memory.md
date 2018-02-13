
## 3.5.1 Structure of the Buddy System

```c 
struct zone {
    ...
    struct free_list[MAX_ORDER];
    // buddy 를 위한 order 별 free page 들의 list
    ...
}
```
node 내의 각 zone 을 **struct zone** 통해 관리하며 **struct zone** 마다 order 별 할당가능한 free page 를 관리하는 **struct free_list** 를 가지고 있다. 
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
**struct free_area** 는 연속적인 page 들을 page block 별로 free_list 를 통해 관리하며 **nr_free** 를 통해 각 order 에 현재 몇개의 page block 이 사용가능한지 나타낸다. order 에 해당하는 free 한 연속적 물리 memory 공간이 연결되고 node 의 각 zone 마다 **free_list** 를 가지고 있으며 현재 zone 에서 page 할당이 불가능 할 시, **struct pglist_data** 의 node_zonelist 이름의 **struct zoneref** 에 설정된 **ZONELIST_FALLBACK** 또는 **ZONELIST_NOFALLBACK** 에 따라 각각 다른 node 에서 free page 를 할당받을 수 있다.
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
kernel 은 fragmentation 을 피하기 위해 defragmentation, anti-fragmentation 의 방법을 사용한다. defragmentation 은 kcompactd 같은 kernel thread 에 의해 migrate scanner, free scanner 가 각각 memory 영역의 bottom, top 영역에서 부터 scan 을 수행해 page 를 migration 해줌으로써 연속적인 영역을 확보하는 것이고, anti-fragmentation 은 page 가 user domain 의 page, kernel domain 의 page 가 있기 때문에 kernel domain 의 page 의 경우엔 위치가 고정되어 migration 을 수행할 수 없으므로 애초에 user domain 의 page, kernel domain 의 page 를 각각 따로 관리하는 것이다. 즉. defragmentation 은 fragmentation 이 일어났을 때의 치료라고 볼 수 있고, anti-fragmentation 은 fragmentation 을 미연에 방지하기 위한 예방이라고 볼 수 있다. 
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
    // per-CPU cache 가 가진 migrate type 까지를 나타내기 위한 기준점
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
page 는 종류에 따라 나뉠 수있는데, page table, slab cache 등의 고정된 위치의 migration 이 될 수 없는 kernel page 들은**MIGRATE_UNMOVABLE** 에 속하고, page table 을 통해 mapping 되어 단순 기존 page 의 내용을 복사하고, pte 의 mapping 정보를 바꾸어 줌으로써 migration 가능한 user page 는 **MIGRATE_MOVABLE** 에 속한다. 이외에도 CMA 할당자에서 사용하는 **MIGRATE_CMA**,  kcompactd 에 의해 migration 수행하는 작업 등 LRU 에서 page 를 분리해야 할 필요가 있을 시, 사용하기위한 **MIGRATE_ISOLATE**, 지금은 **MIGRATE_UNMOVABLE** 처럼 migration 될 수 없지만 page 회수 후 가능 한 **MIGRATE_RECLAIMABLE** 등이 있다. 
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
**stuct zone** 내에 각 migration type 별로 free list 를 가지며 할당하려는 page block type 에 order 를 만족하는 page 가 없을 때, 다른 migration type 에 속한 page block 으로부터 page 를 받아오게 되며(fallback) 위와 같은 **fallbacks** 에 명시된 순서로 각 migrate type 에 따라 다른 순서로 fallback 이 진행된다. 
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
migration type 에 속한 하나의 page block 크기는 **pageblock_order** 와 같은 크기로 즉 order 9 이므로 base page 512 개로 구성된다.(2MB)  
```c
#define ___GFP_MOVABLE      0x08u 
// movable type 의 free_list 에 할당 요청
#define ___GFP_RECLAIMABLE  0x10u 
// reclaimable type 의 free list 에 할당 요청 

#define __GFP_MOVABLE   ((__force gfp_t)___GFP_MOVABLE) 
#define __GFP_RECLAIMABLE ((__force gfp_t)___GFP_RECLAIMABLE)
```
kernel 은 memory allocation 시에 gfp lag 에 설정된 allocation mask 를 통해 free page 를 할당받아야 할 때 어느 migration type 의 free list 에 할당 요청을 할지 구분하게 되며. **__GFP_MOVABLE**, **__GFP_RECLAIMABLE** 을 통해 migrate type 을 알 수 있다.(gfp 란 get free page 의 약자이다.)
 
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
**gfpflags_to_migratetype** 함수에서 통해 현재의 gfp flag 에 어느 migrate type 에서 free page 를 구하라고 설정해 놓았는지 구할 수 있다.. **__GFP_MOVABLE** 일 경우 MIGRATE_MOVABLE, **__GFP_RECLAIMABLE** 일 경우 **MIGRATE_RECLAIMABLE** 로 인지하며 둘다 설정되어 있지 않다면 **MIGRATE_UNMOVABLE** 로 인식한다.

```c
struct zone {
     ...
     unsigned long       *pageblock_flags;
     ...
}
```
**struct zone**  은 **pageblock_nr_page** 크기의 page block 들의 migrate type 을 관리하기 위해 **pageblock_flags** 필드를 가지고 있으며 zone 을 구성하는 migration type 별 page block 들의 상태가 **pageblock_flags** 에 kernel initialization 시에 구성된다.
**FIXME**
여기서 **pageblock_flags** 라는 필드가 각 page block 이 어떤 zone 에속하는 지에 대한 정보를 unsinged int 하나로 표현한다고? 말이되나?
또한 **ZONE_DMA**, **ZONE_NORMAL**, **ZONE_HIGHMEM** 등 외에도 fragmentation 을 방지하기 위한 anti-fragmentation 기법으로 user 가 설정할 수 있는 **ZONE_MOVABLE** 이 있는데 설정해 놓을 시, virtual zone 인 **ZONE_MOVABLE** 을 지정하여 하나의 zone 내에 **MIGRATE_MOVABLE** page 만 모아 관리 할 수 있도록 virtual zone 을 구성할 수 있으며,  highest physical zone 에서 page 를 받아 **ZONE_MOVABLE** 을 구성한다. 즉 **ZONE_MOVABLE** 은 현재 물리 zone 들중 가장 상위 zone 부터 구성된다.

## 3.5.3 Initializing the Zone and Node Data Structure

```c 
// arch/x86/mm/init_64.c
void __init paging_init(void)
{
    sparse_memory_present_with_active_regions(MAX_NUMNODES);
    sparse_init();

    /*
     * clear the default setting with node 0
     * note: don't use nodes_clear here, that is really clearing when
     *   numa support is not compiled in, and later node_set_state
     *   will not set it back.
     */
    node_clear_state(0, N_MEMORY);
    if (N_MEMORY != N_NORMAL_MEMORY)
        node_clear_state(0, N_NORMAL_MEMORY);

    zone_sizes_init(); 
    // 각 zone 의 page frame 경계설정 및 free page list 구성 등 수행
}

// arch/x86/mm/init.c
void __init zone_sizes_init(void)
{
    unsigned long max_zone_pfns[MAX_NR_ZONES];

    memset(max_zone_pfns, 0, sizeof(max_zone_pfns));

#ifdef CONFIG_ZONE_DMA
    max_zone_pfns[ZONE_DMA]     = min(MAX_DMA_PFN, max_low_pfn);
    // ZONE_DMA 경계 page frame 설정 
    //  - max_low_pfn 은 setup_arch 에서 초기화된 end-of-memory
#endif
#ifdef CONFIG_ZONE_DMA32
    max_zone_pfns[ZONE_DMA32]   = min(MAX_DMA32_PFN, max_low_pfn);
    // ZONE_DMA32 경계 page frame 설정
#endif
    max_zone_pfns[ZONE_NORMAL]  = max_low_pfn;
    // ZONE_NORMAL 경계 page frame 설정
#ifdef CONFIG_HIGHMEM
    max_zone_pfns[ZONE_HIGHMEM] = max_pfn;  
#endif
    
    free_area_init_nodes(max_zone_pfns);
    // zone 과 pglist_dat 초기화 (node, zone 초기화)
}   
```
kernel 이 booting 될 때, 각 page frame 들의 어디부터 어디까지가 각 zone 에 해당하는지, node 는 어느 page frame 까지 해당하는지 초기화 수행된다. kernel 이 초기화 되는 **start_kernel** 함수에서 호출되는 **paging_init** 함수에서 각 zone 의 경계설정하는 함수인 **zone_size_init** 함수가 호출되며 이를 통해 **ZONE_DMA**, **ZONE_DMA32**, **ZONE_NORMAL**, **ZONE_HIGHMEM** 들 중 현재 설정된 ZONE 들에 대한 경계 page frame 을 설정한다.
책에서 나온 node 별 page frame 분배 관련 필드인 **early_node_map** 는 bootmem 이 아닌 memblock 이 사용되며 [patch](https://patchwork.kernel.org/patch/1043952/) 되어 없어진 것으로 보인다. 각 zone 의 boundary 정보를 초기화 한 후, **struct zone**과 **struct pglist_data** 구조체를 초기화하기 위해(node, zone 정보를 초기화 수행) **free_area_init_nodes** 함수가 수행된다. 

```c
static unsigned long __meminitdata arch_zone_lowest_possible_pfn[MAX_NR_ZONES];
// zone 마다의 시작 page frame number
static unsigned long __meminitdata arch_zone_highest_possible_pfn[MAX_NR_ZONES];
// zone 마다의 끝 page frame number
static unsigned long __meminitdata zone_movable_pfn[MAX_NUMNODES];
// node 마다의 ZONE_MOVABLE 시작 page frame

```
먼저 kernel 에는 각 zone 들의 시작 page frame number 를 의미하는 **arch_zone_lowest_possible_pfn**, 각 zone 들의 끝 page frame number 를 의미하는 **arch_zone_highest_possible_pfn**, movable zone 이 있을 시 movable zone 의 시작 page frame number 를 의미하는 **zone_movable_pfn** 정보를 전역 변수로 가지고 있으며, **free_area_init_nodes** 함수를 통해 node, zone 관련 정보를 초기화 해준다. 

```c
// node, zone 관련 구조체 초기화 함수 
//  - max_zone_pfn : 각 zone 의 배열로 구성된 zoen 별 page  frame 끝 number
void __init free_area_init_nodes(unsigned long *max_zone_pfn)
{
    unsigned long start_pfn, end_pfn;
    int i, nid;
    
    /* Record where the zone boundaries are */
    memset(arch_zone_lowest_possible_pfn, 0,
                sizeof(arch_zone_lowest_possible_pfn));
    memset(arch_zone_highest_possible_pfn, 0,
                sizeof(arch_zone_highest_possible_pfn));
    // zone 별로 arch_zone_lowest_possible_pfn, arch_zone_highest_possible_pfn 
    // 전역 변수를 두어 각 zone 의 start ~ end page frame 을 나타냄
    start_pfn = find_min_pfn_with_active_regions();
    // node 에서의 첫 page frame 
    for (i = 0; i < MAX_NR_ZONES; i++) {
        if (i == ZONE_MOVABLE)
            continue;
            
        end_pfn = max(max_zone_pfn[i], start_pfn);
        arch_zone_lowest_possible_pfn[i] = start_pfn;
        arch_zone_highest_possible_pfn[i] = end_pfn;
        
        start_pfn = end_pfn;
    }   
    // zone 별 start page frame, end page frame 초기화 
    /* Find the PFNs that ZONE_MOVABLE begins at in each node */
    memset(zone_movable_pfn, 0, sizeof(zone_movable_pfn));
    find_zone_movable_pfns_for_nodes();
    // ZONE_MOVABLE 의 start page frame 를 NODE 만큼 구성된 ZONE_MOVABLE 의
    // 배열에 초기화 즉 node 별 ZONE_MOVABLE 의 시작 page frame 구하고 각 node 별 
    // page frame 영역 정해줌
    /* Print out the zone ranges */
    pr_info("Zone ranges:\n");
    for (i = 0; i < MAX_NR_ZONES; i++) {
        if (i == ZONE_MOVABLE)
            continue;
        pr_info("  %-8s ", zone_names[i]);
        if (arch_zone_lowest_possible_pfn[i] ==
                arch_zone_highest_possible_pfn[i])
            pr_cont("empty\n");
        else
            pr_cont("[mem %#018Lx-%#018Lx]\n",
                (u64)arch_zone_lowest_possible_pfn[i]
                    << PAGE_SHIFT,
                ((u64)arch_zone_highest_possible_pfn[i]
                    << PAGE_SHIFT) - 1);
    }

    /* Print out the PFNs ZONE_MOVABLE begins at in each node */
    pr_info("Movable zone start for each node\n");
    for (i = 0; i < MAX_NUMNODES; i++) {
        if (zone_movable_pfn[i])
            pr_info("  Node %d: %#018Lx\n", i,
                   (u64)zone_movable_pfn[i] << PAGE_SHIFT);
    }

    /* Print out the early node map */
    pr_info("Early memory node ranges\n");
    for_each_mem_pfn_range(i, MAX_NUMNODES, &start_pfn, &end_pfn, &nid)
        pr_info("  node %3d: [mem %#018Lx-%#018Lx]\n", nid,
            (u64)start_pfn << PAGE_SHIFT,
            ((u64)end_pfn << PAGE_SHIFT) - 1);

    /* Initialise every node */
    mminit_verify_pageflags_layout();
    setup_nr_node_ids();
    // 전역변수 nr_node_ids 에 node 개수정보 기록
    for_each_online_node(nid) {
        pg_data_t *pgdat = NODE_DATA(nid);
        free_area_init_node(nid, NULL,
                find_min_pfn_for_node(nid), NULL);
        // node 별 struct 초기화함수
        // find_min_pfn_for_node 그 node 의 사용가능 최소 page frame
        //
        /* Any memory on that node */
        if (pgdat->node_present_pages)
            node_set_state(nid, N_MEMORY);
        // node 의 상태를 나타내는 배욜인 nodemask_t node_states[NR_NODE_STATES] 의
        // 현재 NODE 에 N_MEMORY 즉 N_HIGH_MEMORY (같은 번호) 를 마킹하여 현재 node 에
        // page 가 있음 즉 normal or high memory 가 있음을 나타냄 
        check_for_memory(pgdat, nid);
    }
}
```
책에서 나온 sort_node_map() 함수는 위와 같은 [patch](https://patchwork.kernel.org/patch/1043952/) 로 없어진 것으로 생각되어 pass 하고 kernel 내부의 sort 가있다는 것만 알고 해당 부분은 넘어간다.(책에나온 kernel 이 lib/sort.c 위치에 heap sort implementation 을 제공하며 sort 라는 함수를 통해 사용하면 됨, 이외에도 alignment 검사 함수, swap 함수등 제공하고 sort 함수는 xfs, btrfs, perf tool 등등에서 사용되는 것으로 확인)  
free_area_init_nodes 함수에서는 각 node 의 시작과 끝 page frame number 를 의미하는 arch_zone_lowest_possible_pfn 과 **arch_zone_highest_possible_pfn** 을 각각 처음에 0으로 초기화 후, **find_min_pfn_with_active_regions** 함수를 통해 가장 작은 page frame number 를 가져와 각 zone 의 최소, 최대 page frame number 정보를 초기화 해주며 **ZONE_MOVABLE** 영역의 page frame 을 설정해 주기 위해 **find_zone_movable_pfn_for_nodes** 함수에서 현재 설정되어 있는 kernel parameter 등을 확인하여 movable zone page frame 을 현재 node 의 **zone_movable_pfn** 에 설정한다. 그 후, 초기화한 정보를 출력하고 node 의 **struct pglsit_data**, **struct zone** 정보를 **free_area_init_node** 함수를 통해 마저 초기화 해준다. 

```c
unsigned long __init find_min_pfn_with_active_regions(void)
{   
    return find_min_pfn_for_node(MAX_NUMNODES);
}   

/* Find the lowest pfn for a node */
static unsigned long __init find_min_pfn_for_node(int nid)
{
    unsigned long min_pfn = ULONG_MAX;
    unsigned long start_pfn;
    int i;

    for_each_mem_pfn_range(i, nid, &start_pfn, NULL, NULL)
        min_pfn = min(min_pfn, start_pfn);
    // nid 까지의 node 들 에서의 각 page frame 중 최소값을 구함
    // MAX_NUMNODES 로 nid 가 설정 된 경우에는, 모든 node 들의 
    // start page frame 중 최소값을 가져옴 
    if (min_pfn == ULONG_MAX) {
        pr_warn("Could not find start_pfn for node %d\n", nid);
        return 0;
    }

    return min_pfn;
}
```
**find_min_pfn_for_node** 함수를 통해 초소 page frame 번호를 구함. 

```c
static void __init find_zone_movable_pfns_for_nodes(void)
{
    int i, nid; 
    unsigned long usable_startpfn;
    unsigned long kernelcore_node, kernelcore_remaining;
    /* save the state before borrow the nodemask */
    nodemask_t saved_node_state = node_states[N_MEMORY];
    // node_states 즉 현재 node 에 movable zone 이 있는지, highmem zone 
    // 까지 있는지, memory 자체가 없는지 등의 상태를 나타냄 
    unsigned long totalpages = early_calculate_totalpages();
    // 모든 node 의 전체 page frame 수를 가져옴
    int usable_nodes = nodes_weight(node_states[N_MEMORY]);
    // N_MEMORY 까지 있는지 즉, ZONE_NORMAL or ZONE_HIGHMEM 까지 있는지 검사 
    // node 의 상태별 전체 node 의 정보를 나타내는 bitmap 인 nodemask_t 배열에 대해
    // N_MEMORY state 에 대한 index  에 해당하는 bitmap  에 bit 설정된 node 가 몇개인지 
    // 가져옴
    struct memblock_region *r;

    /* Need to find movable_zone earlier when movable_node is specified. */
    find_usable_zone_for_movable(); 
    // memory 를 가진 마지막 ZONE 의 index 를  movable_zone 아리는 전역 변수에 설정
    /*
     * If movable_node is specified, ignore kernelcore and movablecore
     * options.
     */
    if (movable_node_is_enabled()) {
        // kernel 옵션 CONFIG_MOVABLE_NODE 설정을 통해 movable_node_enabled 
        // 가 설정되어 있는지 검사 
        for_each_memblock(memory, r) {
            // memblock 전체를 scan
            if (!memblock_is_hotpluggable(r))
                continue;
            // memblock 영역의 hotplug 설정이 없다면 넘어감

            nid = r->nid;
    
            usable_startpfn = PFN_DOWN(r->base);
            zone_movable_pfn[nid] = zone_movable_pfn[nid] ?
                min(usable_startpfn, zone_movable_pfn[nid]) :
                usable_startpfn;
            // hotplugging 기능 설정된 경우, 시작 page frame 을 
            // zone_movable_pfn 에 저장
        }

        goto out2;
    }
    /*
     * If kernelcore=mirror is specified, ignore movablecore option
     */
    if (mirrored_kernelcore) {
        // v4.6 에 추가 address range memory mirroring 기법이 사용되는 지 검사
        // 즉 kernel parameter 로 "kernelcore=mirror" 가 설정되어 있을경우에 
        // 해당하며, ZONE_MOVABLE 영역은 mirroring 이 수행되지 않고, ZONE_NORMAL 등의 일반 
        // 영역은 mirroring 이 수행되도록 함.
        bool mem_below_4gb_not_mirrored = false;

        for_each_memblock(memory, r) {
            if (memblock_is_mirror(r))
                continue;
            // memblock 에서 mirror 가 설정되어 있는 부분 즉 ZONE_MOVABLE 에
            // 해당되는 부분이면 넘어감     
            nid = r->nid;

            usable_startpfn = memblock_region_memory_base_pfn(r);
            // mirror 가 설정되어 있지 않은 부분 즉 ZONE_MOVABLE 에 해당되어야 할
            // 부분이라면 해당 memblock 의 base address 를 pf 단위 올림하여
            if (usable_startpfn < 0x100000) {
                // 1G 보다 아래에 있는 memblock 에 대해 ZONE_MOVABLE 속성이 
                // 설정될 거라면... pass
                mem_below_4gb_not_mirrored = true;
                continue;
            }

            zone_movable_pfn[nid] = zone_movable_pfn[nid] ?
                min(usable_startpfn, zone_movable_pfn[nid]) :
                usable_startpfn;
                // ZONE_MOVABLE 시작 page frame 설정
        }

        if (mem_below_4gb_not_mirrored)
            pr_warn("This configuration results in unmirrored kernel memory.");

        goto out2;
    }

    /*
     * If movablecore=nn[KMG] was specified, calculate what size of
     * kernelcore that corresponds so that memory usable for
     * any allocation type is evenly spread. If both kernelcore
     * and movablecore are specified, then the value of kernelcore
     * will be used for required_kernelcore if it's greater than
     * what movablecore would have allowed.
     */
    if (required_movablecore) {
        // kernel parameter 로 movablecore 옵션이 사용된 경우
        unsigned long corepages;

        /*
         * Round-up so that ZONE_MOVABLE is at least as large as what
         * was requested by the user
         */
        // e.g. totalpages : 10 , MAX_ORDER_NR_PAGES : 2  
        //        - 여기서 toal page 는 가용 모든 node 의 total paage
        //      required_kernelcore  : 7
        //      required_movablecore : 1
        required_movablecore =
            roundup(required_movablecore, MAX_ORDER_NR_PAGES);
        // kernmel paramter 로 ZONE_MOVABLE 에 할당할 page 갯수를 1024 단위 올림  
        //
        // e.g. totalpages : 10 , MAX_ORDER_NR_PAGES : 2
        //      required_movablecore : 4 
        //      required_kernelcore  : 1
        //
        required_movablecore = min(totalpages, required_movablecore);
        // e.g. totalpages : 10 , MAX_ORDER_NR_PAGES : 2
        //      required_movablecore : 4
       //      required_kernelcore  : 1
        corepages = totalpages - required_movablecore;
        // 전체 page frame 개수에서 요청된 movable page 빼고 얼마나?
        // e.g. totalpages : 10 , MAX_ORDER_NR_PAGES : 2
        //      required_movablecore : 4
        //      corepages : 6 
        //      required_kernelcore  : 6
        required_kernelcore = max(required_kernelcore, corepages);
        // 요청된 
    }

    /*
     * If kernelcore was not specified or kernelcore size is larger
     * than totalpages, there is no ZONE_MOVABLE.
     */
    if (!required_kernelcore || required_kernelcore >= totalpages)
        goto out;

    /* usable_startpfn is the lowest possible pfn ZONE_MOVABLE can be at */
    usable_startpfn = arch_zone_lowest_possible_pfn[movable_zone];
    // 일단 ZONE_MOVABLE 이 속해야 될 마지막 ZONE 에 대한 index 인 movable_zone 을 통해
    // ZONE_MOVABLE 이 될 수 있는 첫 page frame 을 가져옴
restart:
    /* Spread kernelcore memory as evenly as possible throughout nodes */
    kernelcore_node = required_kernelcore / usable_nodes;
    // 모든 node 의 kernel memory page 가 될 page 들의 합인 required_kernelcore 에서 
    // 현재 memory 가 있는 가용 node 인 usable_nodes 값을 나누어 kernel memory page 를 
    // node 별로 몇개씩 분배하면 좋을지 결정 

    // ...
}
```
**find_zone_movable_pfns_for_nodes** 함수를 통해 모든 node 들의 전체 paage frame 의 수를 가져와 totalpages 에 저장하고, 가용 memory 가 있는 node 의 수를 usable_nodes 에 넣는다. 그 후 **ZONE_MOVABLE** 의 영역을 설정하기 위해 즉 **ZONE_MOVABLE** 의 시작 page frame 을 결정하기 위한 작업 시작하며 먼저 2가지 경우의 수에 대하여 거른다. 
**find_usable_zone_for_movable** 함수를 통해 usable memory 를 가진 마지막 ZONE 의 index 를 **movable_zone** 이라는 전역 변수에 저장한 후, 첫번 째 거르는 조건으로 **CONFIG_MOVABLE_NODE** 라는 옵션을 통해 하나의 노드에 그냥 ZONE_MOVABLE 다 때력박는 옵션이 있는 검사한다. 옵션설정이 되어 있고 memory hot plugging 의 설정이 없다면 kernel memory 로 주어야 하므로(kernel memory 마음대로 껏다 켰다 하면안되서 그러듯), 넘어가고 아니면 **ZONE_MOVABLE** 의 시작 page frame 을 설정한다. 그 다음 거르는 조건으로 address range memory mirroring 기능이 설정되있는지 검사한다. [Address Range Memory Mirroring](https://www.fujitsu.com/jp/documents/products/software/os/linux/catalog/LinuxConJapan2016-Izumi.pdf) 은 user memory error 의 경우 단순히 process 를 종료해 버리면 되지만  kernel code execution 도중 발생 할 수 있는 error 는 전체 system 의 crash 를 유발할 수 있기 때문에 이에 대한 recovery path 를 제공하기 위해 kernel data write 시 mirroring 하는 기법으로 kernel v4.6 부터 address range mirroring 으로 도입된 kernel fault recovery path system 이다. 전체 memory 영역에 대해(user memory page, kernel memory page) 모두 mirroring 을 수행하는 것은 memory 소모량이 큰 단점이 있을 수 있으므로, kernel memory page 에 대하여만 mirroring 을 수행하며, 이를 위한 기법으로 기존의 **ZONE_MOVABLE** 을 사용한다. **ZONE_MOVABLE** 은 kernel boot parameter option 으로 "kernelcore=크기" 또는 "movablecore=크기" 옵션을 주어 생성한 ZONE_MOVABLE 에 user memory page 만 할당하며, **ZONE_MOVABLE** 이 아닌 기존의 ZONE 들에 kernel memory page 를 할당하게 된다. 이를 활용하여 "kernelcore=mirror" 를 kernel parameter 로 주어, non-mirrored memory range 를 **ZONE_MOVABLE** 영역에 놓아 kernel memory 에 대한 mirroring 만 독립적으로 수행이 될 수있도록 하는 기법이다. 따라서 mirror 가 설정되어 있다면 kernel memory page 로 사용해야 하므로 넘어가고 아니라면, ZONE_MOVABLE 의 start page frame 을 기록한다. 
두가지 거르는 조건 검사를 통과하게 되면 kernel parameter 로 **ZONE_NORMAL** 의 크기 or  **ZONE_MOVABLE** 이 아닌 부분의 크기가 미리 설정되어 있다면, 둘의 합이 전체 space 보다 작을 경우, kernel 이 사용 할 수 있도록 해주고, 전체 kernel memory page 를 가용 memory 가 있는 node 의 개수로 나누어 **ZONE_MOVABLE** 에 해당하지 않는 page 가 잘 분배되도록 한다. 
이하 생략.

```c
// 각 noge, zone 의 data structure 를 초기화 
void __paginginit free_area_init_node(int nid, unsigned long *zones_size,
        unsigned long node_start_pfn, unsigned long *zholes_size)
{
    pg_data_t *pgdat = NODE_DATA(nid);
    unsigned long start_pfn = 0;
    unsigned long end_pfn = 0;

    /* pg_data_t should be reset to zero when it's allocated */
    WARN_ON(pgdat->nr_zones || pgdat->kswapd_classzone_idx);
    // node id, 시작 page frame , cpu set 등 초기화 수행
    reset_deferred_meminit(pgdat);
    pgdat->node_id = nid;
    pgdat->node_start_pfn = node_start_pfn;
    pgdat->per_cpu_nodestats = NULL;
#ifdef CONFIG_HAVE_MEMBLOCK_NODE_MAP
    // node 의 start page frame number, end page frame number 가져옴
    get_pfn_range_for_nid(nid, &start_pfn, &end_pfn);
    pr_info("Initmem setup node %d [mem %#018Lx-%#018Lx]\n", nid,
        (u64)start_pfn << PAGE_SHIFT,
        end_pfn ? ((u64)end_pfn << PAGE_SHIFT) - 1 : 0);
#else
    start_pfn = node_start_pfn;
#endif
    // spanned 영역을 고려하여 각 zone 의 page 개수 계산
    calculate_node_totalpages(pgdat, start_pfn, end_pfn,
                  zones_size, zholes_size);
    // 각 node 의 zone 으로부터 정보를 읽어들여 node 의 spanned pages, 
    // real total pages 를 계산하여 node 에 채움
    alloc_node_mem_map(pgdat);
#ifdef CONFIG_FLAT_NODE_MEM_MAP
    printk(KERN_DEBUG "free_area_init_node: node %d, pgdat %08lx, node_mem_map %08lx\n",
        nid, (unsigned long)pgdat,
        (unsigned long)pgdat->node_mem_map);
#endif
    // struct zone, struct pglist_data 초기화
    free_area_init_core(pgdat);
}
```
**free_area_init_node** 함수를 통해 위의 **free_area_init_nodes** 에서 설정한 page frame 경계들을 기반으로 각 node 의 **struct zone**, **struct pglist_data** 를 초기화 수행. **struct pglist_data** 에 node id, node 의 시작 page frame, cpu set 등을 초기화 하고 **get_pfn_range_for_nid** 함수에서 현재 node 의 start page frame, end page frame 을 가져오며, **calculate_node_tatalpages** 함수를 통해 각 **struct zone** 에 존재할 수있는 hole page 들을 포함한 전체 page 의 수인 **spanned_page**, hole page 들을 제외한 page 들 의수인 **present_pages** 등의 정보를 초기화 해준다. **alloc_node_mem_map** 함수를 통해 node 내의 page frame 개수만큼 page descriptor 들인 **struct page** 들을 초기화 해주며, **free_area_init_core** 함수를 통해 **struct pglist_data** 의 hugepage split queue (**split_queue**), numa balancing 정보, wait queue 들(swapper thread 의 wait queue 인 **kswapd_wait**, page allocation 을 대기중인 task 의 wait queue 인 **pfmemalloc_wait** ...) 초기화, **init_currently_empty_zone** 함수를 통해 zone 의 migrate type 별 **free_area** 초기화, **set_pageblock_order** 함수에서 통해 zone 별 per-CPU cache 인 **per_cpu_pageset** 초기화, 각 zone 별 reserved page frame(**struct page** 배열을 위한 page frame, dma 를 위한 page frame)을 제외한 free page frame 정보 초기화 및 **memmap_init** 함수에서 zone 에 해당하는 **struct page** 초기화 등의 작업을 수행해 준다. 

## 3.5.4 Allocator API
buddy 에 의하여 2^n 단위의 page 가 할당되고 더 작은 단위의 할당은 slab 에 의해 할당되며 page 를 할당/해제하는 API 는 아래와 같은 것들이 있다.
* **alloc_page, get_zeroed_page, __get_free_page, __get_dma_pages, page_cache_alloc, page_cache_alloc_cold** ...
* **free_page, __free_page, free_pages** ...

page 할당 API 들은 모두 **__alloc_pages_nodemask** 함수를 호출하게 되고, page 해제 API들은 모두 free_pages 를 호출하게 된다. 또한 buddy system function 기반이지만 buddy system 에는 속하지 않는 할당 함수로 **vmalloc** 도 있으며 연속되지 않은 물리 메모리 공간을 연속적인 kernel virtual address 에 mapping 하여 관리하기 위해 사용된다. 또한 **kmalloc** 을 통해 기본 page size 보다 작은 크기에 대해 할당을 해줄 수도 있다. 
page 를 할당 받을 때, 물리 memory 에서 할당 받을 page frame 의 위치 및 종류에 대한 정보(ZONE, MIGRATE type)들 과 page 할당 요청이 어떻게 처리되어야 할지에 대한 정보(page 할당에 대한 정보 즉 할당 요청중 선점 가능한지... zeroed page 가 필요한건지... 현재 node ) 나타내기 위해 gfp(get free pages 의 약자.) 등을 나타내기 위해 gfp flag 가 사용된다.  
```c
#define ___GFP_DMA      0x01u 
// ZONE_DMA 영역에 할당 요청함
#define ___GFP_HIGHMEM      0x02u 
// ZONE_HIGHMEM 영역에 할당 요청함
#define ___GFP_DMA32        0x04u 
// ZONE_DMA32 영역에 할당 요청함
#define ___GFP_MOVABLE      0x08u 
// ZONE_MOVABLE 이 이용가능하다면 이 영역에 할당 요청한다
// page migration 가능하도록 할당 요청
#define ___GFP_RECLAIMABLE  0x10u 
// 회수 가능한 page 로 할당 요청 
// ...
```
할당 위치 및 종류를 나타내는 기본 gfp flag 들은 위와 같은 것들이 있다.
```c
#define ___GFP_DMA      0x01u 
// ZONE_DMA 영역에 할당 요청함
#define ___GFP_HIGHMEM      0x02u 
// ZONE_HIGHMEM 영역에 할당 요청함
#define ___GFP_DMA32        0x04u 
// ZONE_DMA32 영역에 할당 요청함
#define ___GFP_MOVABLE      0x08u 
// MOVABLE page block 의 free_list 에서 할당 요청
#define ___GFP_RECLAIMABLE  0x10u 
// RECLAIMABLE page block 의 free_list 에서 할당 요청
#define ___GFP_HIGH     0x20u
// 현재 page 요청이 되게 중요함(우선순위 높음)
// 이거 안되면 system crash 날지도 모름
#define ___GFP_IO       0x40u
// page 요청 중, I/O 가능 e.g. swap 가능
#define ___GFP_FS       0x80u
// VFS 연산 가능
#define ___GFP_COLD     0x100u 
// CPU cache 에 있지 않은 cold page 가 필요함
#define ___GFP_NOWARN       0x200u 
// page 할당 실패해도 warning 띄우지 않음
#define ___GFP_REPEAT       0x400u 
// 실패시 몇번 더 할당 시도해보다 말음
#define ___GFP_NOFAIL       0x800u
// 실패시 성공할 때 까지 계속 시도
#define ___GFP_NORETRY      0x1000u 
// 실패시 재시도 안함
#define ___GFP_MEMALLOC     0x2000u 
// 비상 예약 영역을 사용하여 할당해도 되도록 허용 
// 즉 모든 memory 영역 사용 허용
#define ___GFP_COMP     0x4000u
// 연속된 compound page 로 할당해야 한다. e.g. THP
#define ___GFP_ZERO     0x8000u
// 0 으로 초기화된 page 필요함
#define ___GFP_NOMEMALLOC   0x10000u
// 비상 예약 영역에서 할당을 못하도록함
#define ___GFP_HARDWALL     0x20000u 
// process 가 assign 된 CPU 에 해당하는 NODE 
// 에서만 page 할당 가능
#define ___GFP_THISNODE     0x40000u 
// 지정된 node 에서만 할당 허용 즉 fal back 안됨
#define ___GFP_ATOMIC       0x80000u 
// page 요청을 page 회수, sleep 등 허용안되고 
// 높은 우선순위로 처리한다.
#define ___GFP_ACCOUNT      0x100000u 
// kmemcg 의 통제 안받고 page 할당되도록 허용
// (memory control group)
#define ___GFP_NOTRACK      0x200000u 
// kmemcheck 를 통한 디버그 트래킹 허용 안함.
#define ___GFP_DIRECT_RECLAIM   0x400000u 
// page 요청시 실패할 경우, direct reclaim 하여 
// 할당 요청시 바로 free page 확보해주고 현재 요청 처리한다. 
#define ___GFP_WRITE        0x800000u
// dirty page 할당 요청 
#define ___GFP_KSWAPD_RECLAIM   0x1000000u 
// page 할당 시, WMARK_LOW 에 접근하는 경우 kswapd 를 깨워 WMARK_HIGH 에 
// 도달할 때 까지 page 회수하도록 함. 
// ...
```
또한 page 요청 시, 어떻게 동작할 것인지 제한 또는 설정하는 기본 gfp flag 등에는 위와 같은 것들이 있다. 
```c
#define GFP_ATOMIC  (__GFP_HIGH|__GFP_ATOMIC|__GFP_KSWAPD_RECLAIM) 
// 메모리가 있으면 할당, 없으면 NULL, 휴면불가능
#define GFP_KERNEL  (__GFP_RECLAIM | __GFP_IO | __GFP_FS) 
// kernel memory 를 위한 page 를 할당한다.
// page 요청이 실패하게 되면 kswapd 또는 kcompactd 에 의해 page 를 확보하며 
// page 할당 도중 IO 수행 및 VFS 관련 call 호출이 가능하다.
#define GFP_KERNEL_ACCOUNT (GFP_KERNEL | __GFP_ACCOUNT)
#define GFP_NOWAIT  (__GFP_KSWAPD_RECLAIM)
#define GFP_NOIO    (__GFP_RECLAIM)
#define GFP_NOFS    (__GFP_RECLAIM | __GFP_IO)
#define GFP_TEMPORARY   (__GFP_RECLAIM | __GFP_IO | __GFP_FS | \
             __GFP_RECLAIMABLE)
#define GFP_USER    (__GFP_RECLAIM | __GFP_IO | __GFP_FS | __GFP_HARDWALL)
// user memory 를 위한 page 를 할당한다. 
// process 가 assign 된 CPU 에 해당하는 cpuset 정책이 사용될 수 있도록 한다. 
#define GFP_DMA     __GFP_DMA 
// ZONE_DMA 영역에서 page 를 할당하낟. 
#define GFP_DMA32   __GFP_DMA32
// ZONE_DMA32 에서 page 를 할당한다. 
#define GFP_HIGHUSER    (GFP_USER | __GFP_HIGHMEM)
// ZONE_HIGHMEM 영역에서 user memory 를 위한 page 를 할당한다. 
#define GFP_HIGHUSER_MOVABLE    (GFP_HIGHUSER | __GFP_MOVABLE) 
// ZONE_HIGHMEM 영역의 MIGRATE_MOVABLE 에서 user memory 를 위한 page 를 할당한다. 
#define GFP_TRANSHUGE_LIGHT ((GFP_HIGHUSER_MOVABLE | __GFP_COMP | \
             __GFP_NOMEMALLOC | __GFP_NOWARN) & ~__GFP_RECLAIM)
// THP 관련되어 page fault 과정에 설정되는 flag
// 비상용도로 예약된 영역은 사옹하지 못하도록 하여 ZONE_HIGHMEM 의 
// ZONE_MOVABLE 에서 compound huge page 를 할당하며, huge page 할당 실패하면 
// 그냥 base page 할당하면 되기 때문에 할당이 실패해도 경고를 띄우지 않으고 
// kswapd 또는 kcompactd 에 의한 memory compaction 을 수행하지 않도록 page 할당을 수행한다. 
#define GFP_TRANSHUGE   (GFP_TRANSHUGE_LIGHT | __GFP_DIRECT_RECLAIM) 
// khugepaged 에 의해 base page 가 THP 로 promote 될 때 설정되는 flag
// THP 할당이 실패하게 되면 CPU stall 하고 kcompactd 에 의해 연속적 memory 공간 확보 후, 
// THP 를 할당을 수행한다.
// ...
```
특정상황에 사용할 수 있도록 위의 기본 gfp flag 들을 조합하여 위와같은 특정 gfp flag set 들을 만들어 놓아 사용하며 이외에도 다양한 GFP flag 들이 있다. 

## 3.5.5 Reserving Pages
buddy allocator 의 핵심 함수인 alloc_pages_nodemask 를 통해 page 를 할당 할 때 page 할당에 대한 경계값 정보인 watermark 는 WMARK_MIN, WMARK_LOW, WMARK_HIGH 가 있다. 
```c
/* The ALLOC_WMARK bits are used as an index to zone->watermark */
#define ALLOC_WMARK_MIN     WMARK_MIN 
// zone->watermark[0] 사용
#define ALLOC_WMARK_LOW     WMARK_LOW
// zone->watermark[1] 사용
#define ALLOC_WMARK_HIGH    WMARK_HIGH
// zone->watermark[2] 사용
#define ALLOC_NO_WATERMARKS 0x04 /* don't check watermarks at all */

/* Mask to get the watermark bits */
#define ALLOC_WMARK_MASK    (ALLOC_NO_WATERMARKS-1)

#define ALLOC_HARDER        0x10 /* try to alloc harder */ 
// 할당 watermark 의 기준값에 대한 rule 
// 이값 설정시, WMARK_MIN 값을 기존 min의 1/4 감소
#define ALLOC_HIGH      0x20 /* __GFP_HIGH set */
// 할당 watermark 의 기준값에 대한 rule 
// 이값 설정시, WMARK_MIN 값을 기존 min의 1/2 감소
#define ALLOC_CPUSET        0x40 /* check for correct cpuset */ 
// memory 를 cpuset 설정된 CPU 에 달린 영역에서 가져와야됨
// 즉 cgroup 의 cpu subsystem 에서 설정한 정책 사용
#define ALLOC_CMA       0x80 /* allow allocations from CMA areas */
// memory 를 CMA 영역에서 가져와야 한다. 
```
위와 같은 water mark flag 등을 통해 **struct zone->watermark** 라는 배열에서 현재 page 요청에 대한 가능여부 판단 또는 할당 후 처리 등을 수행 할 때, 어느 watermark 를 사용할 것인지 정할 수 있으며 default 값은 **WMARK_HIGH** 이다. 현재 free page 의 수가 **WMARK_LOW** 보다 낮아지게 되면 kswapd 가 깨어나 비동기적으로 clean unmapped cache 관련 page 를 회수하며 **WMARK_MIN** 보다 낮아지게 되면 page 를 할당하기 위해 동기적으로 page reclaim, swap 등을 수행한다. kswapd kernel thread 는 free page 의 상태가 **WMARK_HIGH** 에 도달하게 될 때 까지 계속 비동기적으로 수행되고 도달하게 되면 다시 sleep 된다. order 에 해당하는 page 요청이 이러한 경계 기준값을 벗어나는지 판단하기 위해 **zone_watermark_ok** 를 사용한다. 
```c
struct alloc_context {
    struct zonelist *zonelist;
    // page 할당 실패시 다음 free_area 를 찾을 fallback list 
    nodemask_t *nodemask;
    // gfp 값과 mempolicy 에 의해 설정된 nodemask 로 
    // page 할당 가능한 node
    struct zoneref *preferred_zoneref;
    // fast path 를 위해 사용?  
    int migratetype;
    // page 를 받아올 migrate type
    enum zone_type high_zoneidx;
    // 할당 요청이 들어온 ZONE
    bool spread_dirty_pages;
    // gfp flag 에 __GFP_WRITE 설정 되었는지 여부
    // write 용 file page cache 할당 요청인지
}; 
```
**struct alloc_context** 는 **__alloc_pages_nodemask** 에서 page 를 할당 받기 위해 내부적으로 사용하는 자료구조이다.
```c
// buddy allocator 핵심 함수로 page 를 할당하는 함수
struct page *
__alloc_pages_nodemask(gfp_t gfp_mask, unsigned int order,
            struct zonelist *zonelist, nodemask_t *nodemask)
{
    struct page *page;
    unsigned int alloc_flags = ALLOC_WMARK_LOW;
    gfp_t alloc_mask = gfp_mask; /* The gfp_t that was actually used for allocation */
    struct alloc_context ac = { };

    gfp_mask &= gfp_allowed_mask;
    // gfp flag 에서 허용되는 flag bit 만 가져온다. 
    // (__GFP_RECLAIM, __GFP_IO, __GFP_FS 제거)  
    if (!prepare_alloc_pages(gfp_mask, order, zonelist, nodemask, &ac, &alloc_mask, &alloc_flags))
        return NULL;
    // alloc_context 초기화, fauult injection 검사 
    finalise_ac(gfp_mask, order, &ac);
    // alloc_context 마저 초기화(dirty page 할당받을지, 현재 zone 을 preferred zone 으로 설정)
    /* First allocation attempt */
    page = get_page_from_freelist(alloc_mask, order, alloc_flags, &ac);
    // page 할당 시도
    if (likely(page))
        goto out;
    // fast path 로 할당 성공하면 out. 
    //  - fastpath : 
    //    1. watermark 를 검사하여 넘는지 안넘는지 검사
    //       필요시 node reclaim 하고 다시 watermark 검사 
    //    2. buddy 및 per-CPU cache 로부터 요청 migrate type에 할당 시도
    //    3. 자신의 migrate type 에서 할당 실패하게 되면 
    //       fallback 으로 다른 type 에 할당 시도    
    //
    // 위의 memory 할당 시도가 실패한다면 연속적 가용 memory 가 없으므로 여기부터 slowpath 로 동작
    /*
     * Runtime PM, block IO and its error handling path can deadlock
     * because I/O on the device might not complete.
     */
    alloc_mask = memalloc_noio_flags(gfp_mask);
    ac.spread_dirty_pages = false;

    /*
     * Restore the original nodemask if it was potentially replaced with
     * &cpuset_current_mems_allowed to optimize the fast-path attempt.
     */
    if (unlikely(ac.nodemask != nodemask))
        ac.nodemask = nodemask;

    page = __alloc_pages_slowpath(alloc_mask, order, &ac);
    // ...
}
```
**__alloc_pages_nodemask** 함수는 page 를 할당받는 핵심 함수로 gfp_mask, order 요청에 맞는 page 를 지정된 nodemask 내의 **free_list** 로부터, zonelist 의 fallback 의 순서에 따라 fallback 되어 할당한다. 
* **prepare_alloc_pages** 함수와 **finalise_ac** 함수를 통해 page 할당 함수 내부적으로 사용할 **struct alloc_context** 를 초기화 및 page 할당 전초과정을 수행하고
* **get_page_from_freelist** 함수를 통해 zone fallback list 들을 순회하며 할당하려는 page 의 order 에 맞는 개수의 page 를 할당하려 시도한다.
* FIXME
* **__alloc_pages_slowpath** 함수에서는 **get_page_from_freelist** 함수를 통해 page 를 할당받을 수 없을 경우(watermark 보다 남은 free page 의 수가 적거나, buddy 로부터 연속적인 order 개수의 page를 할당 받을 수 없는 등의 경우 등), kswapd 또는 kcompactd 등을 통해 synchronous 하게 free page 를 확보 한 후, page 할당이 다시 수행되게 된다. 
FIXME..
```c 
// struct alloc_context 의 초기화 수행
static inline bool prepare_alloc_pages(gfp_t gfp_mask, unsigned int order,
        struct zonelist *zonelist, nodemask_t *nodemask,
        struct alloc_context *ac, gfp_t *alloc_mask,
        unsigned int *alloc_flags)
{       
    ac->high_zoneidx = gfp_zone(gfp_mask);
    // 할당 요청 들어온 ZONE
    ac->zonelist = zonelist;
    // zone falback list
    ac->nodemask = nodemask;
    // mempolicy nodemask
    ac->migratetype = gfpflags_to_migratetype(gfp_mask);
    // 할당 받을 page type
    if (cpusets_enabled()) {
        // page allocation 과정 내부에서 사용될 alloc_context 구조체 초기화
        *alloc_mask |= __GFP_HARDWALL; 
        // assign 된 CPU 관련 memory 에서만 할당가능 하도록 gfp flag 추가
        if (!ac->nodemask)
            ac->nodemask = &cpuset_current_mems_allowed;
        // 따로 설정된 mempolicy nodemask 가 없다면.. 
        else
            *alloc_flags |= ALLOC_CPUSET;
        // allocation rule 설정
    }   
    
    lockdep_trace_alloc(gfp_mask);
    
    might_sleep_if(gfp_mask & __GFP_DIRECT_RECLAIM);
    // swap, kcompactd 등에 의해 free page 확보하고 수행 가능되기 위해
    // mightsleep 설정
    if (should_fail_alloc_page(gfp_mask, order))
        return false;
    // page 할당이 실패할 조건 검사 
    // order 가 1일 때.. __GFP_NOFAIL 설정되어 있을 때 등등..
    // fault injection 검사
    if (IS_ENABLED(CONFIG_CMA) && ac->migratetype == MIGRATE_MOVABLE)
        *alloc_flags |= ALLOC_CMA;
    // CMA 가 설정되어 있고, 현재MIGRATE_MOVABLE 이라면 추후 migrate fallback
    // 을 통한 page 요청 시, MOVABLE 이라면 CMA 에서 받아 올 수 있도록 설정
    return true;
}   
```
**prepare_alloc_pages** 에서는 page 할당 요청하기 전 내부에서 사용될 구조체 초기화 및 page 할당 전의 전초 과정 및 초기화 등을 수행한다.  
* 먼저 page 할당에 사용될 **struct alloc_context** 의 초기화를 수행해 준다.
* **gfpflags_to_migratetype** 함수를 통해 gfp_mask 에서 migrate type 관련 gfp flag 를 검사하여 어떤 migrate type 인지 정보를 설정한다. 
* 아래와 같은 gfp flag 들중 어떤 flag 가 선택되었는지에 따라 어떤 migrate type 인지 결정된다. MOVABLE 또는 RECLAIMABLE 에 속하지 않는다면 UNMOVABLE 이며 page groupe by mobility 기능이 설정되어 있지 않아 user page, kernel page 를 구분하지 않는 경우, 모든 page 가 UNMOVABLE 로 설정된다.
    ```c
    #define ___GFP_MOVABLE      0x08u 
    // MOVABLE page block 의 free_list 에서 할당 요청
    #define ___GFP_RECLAIMABLE  0x10u
    // RECLAIMABLE page block 의 free_list 에서 할당 요청
    ```
* cpuset 설정여부를 검사한다. 
  * cpuset 이 설정되어 있을 경우, 각 cpuset 들과 관련된 node 에서만 memory 를 할당 받을 수 있도록 allocation mask 를 추가한다. 
    ```c
    #define ___GFP_HARDWALL     0x20000u 
    // 현재 TASK 에 cpuset memory 할당정책이 설정되어 있다면
    // process 가 assign 된 CPU 에 해당하는 NODE 
    // 에서만 page 할당 가능 
    ```
* 또한 **might_sleep_if 함수를 통해 gfp flag 를 검사하여 stall 되고 page fault 가 수행되어야 할 경우, **might sleep** 를 설정하여 다른 task 가 scheduling 될 수 있도록 해주고
  ```c
  #define ___GFP_DIRECT_RECLAIM   0x400000u 
  // page 요청시 실패할 경우, direct reclaim 하여 
  // 할당 요청시 바로 free page 확보해주고 현재 요청 처리한다. 
  // kcompactd
  ```
* **should_fail_alloc_page** 함수를 통해 **CONFIG_FAIL_PAGE_ALLOC** 이 설정되어 있을 경우 buddy 로부터 page 를 받아오기 전에 미리 설정된 fault injection 의 조건(e.g. max stack depth, virtual address 범위)에 걸리는지 검사한다. 
* 또한 CMA 기능이 설정되어 있을 경우, user page 에 대한 page fault 라면 MIGRATE_MOVABLE 에서 할당 요청 실패가 되어 migrate type 에 대한 fallback 으로 page 할당 요청 시, CMA 영역을 찾아 볼 수 있도록, allocation flag 를 추가한다. 
```c
// zone fallback list 들을 순회하며 page 할당 가능한 zone 을 찾아 page 할당
//
//    1. watermark 를 검사하여 넘는지 안넘는지 검사
//       필요시 node reclaim 하고 다시 watermark 검사 
//    2. buddy 및 per-CPU cache 로부터 요청 migrate type에 할당 시도
//    3. 자신의 migrate type 에서 할당 실패하게 되면 
//       fallback 으로 다른 type 에 할당 시도    
static struct page *
get_page_from_freelist(gfp_t gfp_mask, unsigned int order, int alloc_flags,
                        const struct alloc_context *ac)
{                       
    struct zoneref *z = ac->preferred_zoneref;
    struct zone *zone;
    struct pglist_data *last_pgdat_dirty_limit = NULL;
    // fallback list 가장 최근순회한 node 중 dirty limit 에 도달한 node
    /*
     * Scan zonelist, looking for a zone with enough free.
     * See also __cpuset_node_allowed() comment in kernel/cpuset.c.
     */
    for_next_zone_zonelist_nodemask(zone, z, ac->zonelist, ac->high_zoneidx,
                                ac->nodemask) {
        // 현재 zone 및 모든 fallback list 들의 zone 을 순회
        struct page *page;
        unsigned long mark;
        
        if (cpusets_enabled() &&
            (alloc_flags & ALLOC_CPUSET) &&
            !__cpuset_zone_allowed(zone, gfp_mask))
                continue;
        // cpuset 이 설정되어 있다면 page 할당 요청할 zone 이 포함되어 있는지 검사
        /*
         * When allocating a page cache page for writing, we
         * want to get it from a node that is within its dirty
         * limit, such that no single node holds more than its
         * proportional share of globally allowed dirty pages.
         * The dirty limits take into account the node's
         * lowmem reserves and high watermark so that kswapd
         * should be able to balance it without having to
         * write pages from its LRU list.
         *
         * XXX: For now, allow allocations to potentially
         * exceed the per-node dirty limit in the slowpath
         * (spread_dirty_pages unset) before going into reclaim,
         * which is important when on a NUMA setup the allowed
         * nodes are together not big enough to reach the
         * global limit.  The proper fix for these situations
         * will require awareness of nodes in the
         * dirty-throttling and the flusher threads.
         */
        if (ac->spread_dirty_pages) {
            // write 용도로 page cache 에 page 를 할당하는 것이라면... 
            // dirty limit 에 도달하지 않은 node 에서 할당을 하여 한 node 에
            // dirty page 들이 몰리지 않도록 함.           
            if (last_pgdat_dirty_limit == zone->zone_pgdat)
                continue;
            // 현재 page 할당하려는 zone 의 node 가 이미 dirty limit 도달한 node 라면 
            // 다음 zone 으로 계속 순회
            // 즉.. ZONELIST_ORDER_ZONE 이라면..
            //  node A 의 ZONE_HIGHMEM ... node A 의 ZONE_NORMAL ... node B 의 ZONE_HIGHMEM .. node B 의 ZONE_NORMAL 
            //  의 순서로 순회하는데 이때 ZONE_HIGHMEM 에서 이미 현재 node 의 dirty 가 limit 도달했다고 설정되면 그 node 의 
            //  ZONE_NORMAL 을 확인하지 않음 다음 node 로 넘어감
            if (!node_dirty_ok(zone->zone_pgdat)) {
                // page 할당 받으려는 node 가 dirty limit 넘어간지 아닌지 모른다면 검사해봄 
                // vm_dirty_ratio, vm_dirty_bytes 등의 kernel parameter 를 통해 계산한 limit 값보다 크다면 
                // 현재 node 가 limit 넘는다고 마킹해 놓고 다음 zone 검사
                last_pgdat_dirty_limit = zone->zone_pgdat;
                continue;
            }   
        }   
        mark = zone->watermark[alloc_flags & ALLOC_WMARK_MASK];
        // WMARK_HIGH, WMARK_LOW, WMARK_MIN 중 현재 allocation mask 에 해당되는 값을 가져옴 
        //
        // watermark 값 검사 수행 
        // order 0 인 page 요청에 대해 fast 로 검사 및 다른 요청 그냥 검사 
        if (!zone_watermark_fast(zone, order, mark,
                       ac_classzone_idx(ac), alloc_flags)) {
            // order 요청하면 mark 값보다 free page 가 작아지게 되는 경우...
            int ret;

            /* Checked here to keep the fast path fast */
            BUILD_BUG_ON(ALLOC_NO_WATERMARKS < NR_WMARK);
            if (alloc_flags & ALLOC_NO_WATERMARKS)
                goto try_this_zone;
            // mark 보다 작을 때, 일단 조치 취하기 전에 검사한 값이 
            // WMARK_MIN, WMARK_LOW, WMARK_HIGH 의 세가지 기준값으로 비교한게 아니라면 
            // 그냥 현재 zone 에서 page 할당
            if (node_reclaim_mode == 0 ||
                !zone_allows_reclaim(ac->preferred_zoneref->zone, zone))
                continue;
            // node_reclaim_mode 가 0 이거나 watermark 값보다 작다고 
            // 판단된 zone 이 속한 node 의 distance 가 기준값인 RECLAIM_DISTANCE 보다 멀다면 
            // 그냥 다음 노드 검사
            // 즉 wmark 값보다 작아도 reclaim 하지 않도록 설정되어 있거나 reclaim 하기 너무 멀면  
            // 그냥 다음 node 에서  page 요청하도록 넘어감           
            // node_reclaim_mode 는 /proc/sys/vm/zone_reclaim_mode 에서 설정가능(이름만 zone)  
            //  0 : page alloc 시 wmark 보다 작을 때, reclaim 수행 안함. 
            //  1 : zone reclaim on
            //  2 : zone reclaim writes dirty pages out
            //  4 : zone reclaim swaps pages
            ret = node_reclaim(zone->zone_pgdat, gfp_mask, order);
            // 해당 zone 에 해당 page reclaim 을 수행 
            // XXX -> node_reclaim 은 분석안하고 넘어감 
            switch (ret) {
            case NODE_RECLAIM_NOSCAN:
                /* did not scan */
                continue;
            case NODE_RECLAIM_FULL:
                /* scanned but unreclaimable */
                continue;
            default:
                /* did we reclaim enough */
                // page reclaim 후, watermark 다시 검사
                if (zone_watermark_ok(zone, order, mark,
                        ac_classzone_idx(ac), alloc_flags))
                    goto try_this_zone;
                    // 현재 zone 가능하다면 할당해주고 불가능 하면 다음 zone 검사
                continue;
            }
        }

try_this_zone:
        // 현재 zone 에서 page 를 할당할 수 있으니 buddy allocator page 요청 
        // 아직 free page 의 수를 통해 할당이 가능할 것이라는 것만 알고 order 에 맞는
        // 연속적인 page 가 가능한지는 모름
        page = rmqueue(ac->preferred_zoneref->zone, zone, order,
                gfp_mask, alloc_flags, ac->migratetype);
        if (page) {
            // order 에 해당하는 연속적 page 가 있어서 할당 해 줄 수 있는 경우
            prep_new_page(page, order, gfp_mask, alloc_flags);
            // 할당해줄 연속된 page 를 반환하기 전 점검 및 page allocation 후, 
            // _refcount, page clearing, compound page 설정 등 
            /*
             * If this is a high-order atomic allocation then check
             * if the pageblock should be reserved for the future
             */
            if (unlikely(order && (alloc_flags & ALLOC_HARDER)))
                reserve_highatomic_pageblock(page, zone, order);

            return page;
        }
    }

    return NULL;
}
```
**get_page_from_freelist** 함수에서는 watermark 를 검사하고 buddy 할당자로부터 page 를 받는 등의 일을 수행한다. 
* order 승수의 page 할당 요청을 해줄 때, watermark 값을 넘지 않는지 검사하여 page 할당을 요청할 zone 을 찾아내기 위해 **for_next_zone_zonelist_nodemask** 매크로 함수를 통해 fallback list zone 들을 순회한다. 
  * **ALLOC_CPUSET** 등의 allocation mask 등이 설정되어 cpuset 설정된 CPU 가 달린 node 에서만 page 를 할당해 주어야 할 경우, 현재 검사하는 zone 이 포한된 node 가 해당이 되는지 검사하여 해당이되지 않을 경우 다음 node 를 검사한다. 
  * page cache page 를 할당해주는 page fault 일 경우 
    * **node_dirty_ok** 함수의 계산 과정에서 발생할 수 있는 overhead 를 줄이기 위해 최근 dirty page limit 을 넘은 node 에 대한 정보를 **last_page_dirty_limit** 에 가지고 있는다. 
    * 현재 node 가 node 별 최대 dirty page 비율을 넘어갔는지 검사하며 이를 검사하기 위해 **node_dirty_ok** 함수를 수행하며 제한값을 넘어 갔을 경우 다른 zone 으로 넘어가 검사를 수행한다. 
  * allocation flag 에 따라 **struct zone** 에서 기준값으로 현재 zone 의 free page 수와 비교할 WMARK_HIGH, WMARK_LOW, WMARK_MIN 중 하나의 watermark 값을 가져온다. 
    ```c
    #define ALLOC_WMARK_MIN     WMARK_MIN 
    // zone->watermark[0] 사용
    #define ALLOC_WMARK_LOW     WMARK_LOW
    // zone->watermark[1] 사용
    #define ALLOC_WMARK_HIGH    WMARK_HIGH
    // zone->watermark[2] 사용 
    #define ALLOC_NO_WATERMARKS 0x04 /* don't check watermarks at all */                                                                                                                
    ```
  * **zone_watermark_fast 함수를 통해 설정된 zone 의 free page 양이 order 승수의 page 만큼의 요청를 충족 시킬 수 있는지 즉 mark 값보다 작은지 검사한다. 
    * zone 의 free page 수가 mark 값보다 작을 경우, 먼저 WMARK_HIGH, WMARK_LOW,WMARK_MIN 의 세가지 기준값으로 검사한 것이 아니라면 현재 zone 에서 할당을 수행한다. 
    * NUMA 일 경우(NUMA 가 아니라면 **node_reclaim_mode** 는 0 임), kernel parameter 인 **node_reclaim_mode**
 (**zone_reclaim_mode** 에서 **node_reclaim_mode** 로 변경됨)이 설정되어 있지 않거나 **zone_allows_reclaim** 함수를 통해 memory 를 할당받으려는 zone이 속한 node 와의 distance 가 기준값인 **RECLAIM_DISTANCE**(default : 30) 보다 작다면 할당 받을 다른 node 및 zone을 찾는다. 
      * **node_reclaim_mode** 은 page fault 시에 memory pressure 가 높을 경우 즉 free page 가 watermark 값보다 작을 경우, page reclaim 의 동작 여부를 정해 줄 수 있는 kernel parameter 이며 아래와 같은 값들의 조합으로 사용할 수 있다. 
        * 0 : node reclaim 수행 하지 않음
        * 1 : node reclaim 수행
        * 2 : dirty page 을 write back 해주어 node reclaim 수행
        * 4 : page 를 swap 해주어 node reclaim 수행
    * 현재 node 에서 reclaim 하도록 설정되어 있거나 node distance 가 너무 먼 경우, 현재 node 에서 **node_reclaim** 함수를 통해 page reclaim 을 수행해 준다. 
    * page reclaim 이 정상적으로 수행 된 경우, **zone_watermark_ok** 함수를 통해 mark 값을 다시 검사하여 현재 zone 에 page 할당 가능 여부를 검사한다. 
  * watermark 검사를 통해 order 에 맞는 page 를 할당해 줄 수 있는 free page 가 충분히 존재 할 경우, **rmqueue** 함수를 통해 per-CPU cache 또는 buddy allocator 로부터 page 를 할당받는다. (free page 가 충분히 있어도 order 에 맞는 연속적인 page 가 있다는 것은 아직 알 수 없으므로 **rmqueue** 로부터의 page 할당이 실패할 수 있다.)
  * page 할당이 성공한 경우 page 를 반환하기 전에 필요한 page 정보 필드들을 초기화 해준다.  (buddy 로부터 할당받은 page 라는 것, compound page 일 경우 추가 설정 등.)
```c
// node 의 dirty page 가 최대 제한을 넘어가는지 확인하여 반환
bool node_dirty_ok(struct pglist_data *pgdat)
{
    unsigned long limit = node_dirty_limit(pgdat);
    // pgdat 노드의 dirty page 최대 제한값을 구함.
    // (kernel parameter 로 설정된 vm_dirty_ratio , vm_dirty_bytes 에 따라 달라짐 )
    unsigned long nr_pages = 0;

    nr_pages += node_page_state(pgdat, NR_FILE_DIRTY);
    nr_pages += node_page_state(pgdat, NR_UNSTABLE_NFS);
    nr_pages += node_page_state(pgdat, NR_WRITEBACK);
    // node 의 vm_stat 에서 dirty page 관련 정보를 가져온다. 
    return nr_pages <= limit;
}
```
**node_dirty_ok** 함수에서는 현재 node 의 dirty page 가 최대 제한 값을 넘는지 확인한다. 
* **node_dirty_limit 함수를 통해 node 의 최대 제한 dirty page 값을 계산한다. 
* **node_page_stat** 함수를 통해 node 별 통계 정보를 관리하는 vm_stat 에서 NR_FILE_DIRTY, NR_UNSTABLE_NFS, NR_WRITEBACK 에 해당되는 page 의 수를 가져와 더하고, 최대 제한값을 넘는지 검사한다. 
```c
// node 의 최대 dirty page 제한값을 계산하여 반환 
// (LRU 가 per-node 이기 때문에dirty page 도 node 별로 관리됨)
static unsigned long node_dirty_limit(struct pglist_data *pgdat)
{
    unsigned long node_memory = node_dirtyable_memory(pgdat);
    // (NR_FREE_PAGES - lowmem reserve) + NR_ACTIVE_FILE + NR_INACTIVE_FILE 값 
    // 즉 현재 dirty page + dirtyable free page
    struct task_struct *tsk = current;
    unsigned long dirty;

    if (vm_dirty_bytes)
        dirty = DIV_ROUND_UP(vm_dirty_bytes, PAGE_SIZE) *
            node_memory / global_dirtyable_memory();
    // vm_dirty_bytes 가 설정되어 있다면 비율이 아닌 절대값으로 처리  
    else
        dirty = vm_dirty_ratio * node_memory / 100;
    // 설정되어 있지 않다면 비율로 처리

    if (tsk->flags & PF_LESS_THROTTLE || rt_task(tsk))
        dirty += dirty / 4;
    // task 가 real time task 즉 100 이하의 priority 가지는 task 라면 
    // 25 % 정도 추가해줌
    return dirty;
}
```
**node_dirty_limit** 함수는 kernel parameter 에 따라 node 의 file-backed page 로 사용될 수 있는 page 들의 최대 dirty page 제한값을 계산한다. 
* **node_dirtyable_memory** 함수를 통해 node 내의 가용 dirtyable page(free page - reserve page + file-backed page) 의 수를 계산한다. 
* vm_dirty_bytes 가 설정되어 있는 경우, 최대 dirty 가능 page 를 전체 노드의 dirty 가능 page (전체 system 의 free page - reserve page + file-backed page) 에서 vm_dirty_bytes 만큼 dirtyable 하므로 현재 노드의 node_memory 대비 dirtyable 을 계산한다. 
  * vm_diray_bytes : global_dirtyable_memory = dirty(구해야 하는 최대 값) : node_memory
* vm_dirty_bytes 가 설정되어 있지 않은 경우, 비율로 최대 dirty 가능 page 의 수를 계산한다. 
  * vm_dirty_ratio : 100 = dirty(구해야 하는 최대값) : node_dirty
* real time task 또는 task 에 PF_LESS_THROTTLE 이 설정된 경우, 급하게 처리되어야 하는 값이므로 최대 경계값을 1/4 만큼 증가시켜준다. 
  * real time task 는 task->prio 가 **MAX_RT_PRIO** 보다 작은(100보다 작은) 의 값을 가진다. 
```c
// node 내의 dirty page cache 에 사용될 수 있는 page 들의 수 반환
static unsigned long node_dirtyable_memory(struct pglist_data *pgdat)                                                         
{   
    unsigned long nr_pages = 0;                                                                                               
    int z;                                                                                                                    

    for (z = 0; z < MAX_NR_ZONES; z++) {
        // node_zones 에서 z 를 더하며 순회 즉 node 내의                                                                      
        // 모든 zone 을 순회                                                                                                  
        struct zone *zone = pgdat->node_zones + z;

        if (!populated_zone(zone))                                                                                            
            continue;
        // 해당 zone 에 가용 page 가 없는 상태라면 즉 전체 page frame 개수 중                                                 
        // hole 을 제외한 page frame 이 없다면 다음 zone 검사                                                                 
    
        nr_pages += zone_page_state(zone, NR_FREE_PAGES);                                                                     
        // zone 별 각종 state 의 통계를 관리하는 vm_stat 배열에 저장된 
        // NR_FREE_PAGES 에 해당되는 값 가져옴 즉 현재 검사하는 ZONE 의 free page                                             
        // 수를 가져와 더함                                                                                                   
    }
    
    /*
     * Pages reserved for the kernel should not be considered                                                                 
     * dirtyable, to prevent a situation where reclaim has to                                                                 
     * clean pages in order to balance the zones.                                                                             
     */                                                                                                                       
    nr_pages -= min(nr_pages, pgdat->totalreserve_pages);
    // free page 수 에서 OOM 막기 위해 최소한 node 가                                                                         
    // 가지고 있어햐 하는 free page 수는 제외함                                                                               
    nr_pages += node_page_state(pgdat, NR_INACTIVE_FILE);
    // file backed page 용으로 사용중인 victim candidate page 를 더함
    nr_pages += node_page_state(pgdat, NR_ACTIVE_FILE);
    // file backed  page 용으로 사용중인 working set hot page 를 더함 
    return nr_pages;
}
```
**node_dirtyable_memory** 함수는 현재 node 의 dirty 가 될 수 있는 memory 즉 file-backed page 용도의 page 와 free page 의 합을 반환한다. 
* node 가 가진 zone 들을 순회한다. 
  * 순회중인 zone 이 가용 page 즉 hole 을 제외한 present_page 가 없는 zone 이라면 다음 zone 을 검사한다. 
  * **zone_page_state** 함수를 통해 각 zone 의 통계정보를 관리하는 vm_stat 로 부터 현재 zone 의 free page 수를 받아온다. 
* 계산한 node 내의 전체 free page 에서 OOM 을 막기 위해 미리 예약된 free page 의 수를 빼준다. 
* **node_page_state** 함수를 통해 node 의 통계정보를 관리하는 vm_stat 로부터 file-backed page 의 수를 free page 의 수에 더해준다.  
```c
// 현재 zone 인 z 의 free page 가 order 요청이 와도 mark 값보다 작아지게 되는지 검사 
// order-0 인 page 요청에 대해 fast path 수행
static inline bool zone_watermark_fast(struct zone *z, unsigned int order,
        unsigned long mark, int classzone_idx, unsigned int alloc_flags)
{
    long free_pages = zone_page_state(z, NR_FREE_PAGES);
    // 현재 zone 의 free page 수 
    long cma_pages = 0;

#ifdef CONFIG_CMA
    /* If allocation can't use CMA areas don't use free CMA pages */
    if (!(alloc_flags & ALLOC_CMA))
        cma_pages = zone_page_state(z, NR_FREE_CMA_PAGES);
    // CMA 영역에서 page 를 받아와야 하는 경우가 아니라면 
    // CMA 용도의 free page 는 빼주어야 하므로
    // 현재 zone 의 일반 free page 가 아닌 CMA 영역에 남은 free page 를 가져옴 
#endif

    /*
     * Fast check for order-0 only. If this fails then the reserves
     * need to be calculated. There is a corner case where the check
     * passes but only the high-order atomic reserve are free. If
     * the caller is !atomic then it'll uselessly search the free
     * list. That corner case is then slower but it is harmless.
     */
    if (!order && (free_pages - cma_pages) > mark + z->lowmem_reserve[classzone_idx])
        return true;
    // order 이 0 인 경우 즉 page 1 개에 대한 요청일때에 대하여 검사  
    // (전체 free page 수 - CMA 를 위한 free page) > (watermark 값) + (현재 zone 의 reserve free page) 
    return __zone_watermark_ok(z, order, mark, classzone_idx, alloc_flags,
                    free_pages);
} 
```
**zone_watermark_fast** 함수를 통해 order 이 0 인 경우와 아닌 경우를 구분하여 watermark 값인 mark 보다 free page 가 적은지 검사한다. 
* **zone_page_state** 함수를 통해 zone 의 통계정보를 관리하는 vm_stat 로부터 file-backed page 의 수를 free page 의 수에 더해준다.  
* **ALLOC_CMA** 가 설정되어 있어 CMA 영역을 통해 free page 를 받아와야 하는 것이 아니라면 CMA 영역의 free page 는 배제하여야 하므로 CMA 영역의 free page 의 수를 받아온다. 
* order 가 0 일 때, watermark 값보다 커서 할당이 가능한지 구한다. 
  * 전체 free page - CMA free page - zone 의 reserved page 
* __zone_watermark_ok 함수를 통해 order 이 1 이상인 경우 및 0 에서 wmark 보다 작은 경우에 대해 검사를 수행한다. 
```c
// 현재 zone 의 free page 가 mark 의 기준 경계값 벗어나는지 검사
bool __zone_watermark_ok(struct zone *z, unsigned int order, unsigned long mark,
             int classzone_idx, unsigned int alloc_flags,
             long free_pages)
{            
    long min = mark;
    int o;
    const bool alloc_harder = (alloc_flags & ALLOC_HARDER);
    
    /* free_pages may go negative - that's OK */
    free_pages -= (1 << order) - 1;
    // order 요청에 맞게 free_pages 감소
    if (alloc_flags & ALLOC_HIGH)
        min -= min / 2;
    // ALLOC_HIGH 설정시 WMARK_MIN  감소 
    /*
     * If the caller does not have rights to ALLOC_HARDER then subtract
     * the high-atomic reserves. This will over-estimate the size of the
     * atomic reserve but it avoids a search.
     */
    if (likely(!alloc_harder))
        free_pages -= z->nr_reserved_highatomic;
    else
        min -= min / 4;
    // 설정시 WMARK_MIN 감소 
#ifdef CONFIG_CMA
    /* If allocation can't use CMA areas don't use free CMA pages */
    if (!(alloc_flags & ALLOC_CMA))
        free_pages -= zone_page_state(z, NR_FREE_CMA_PAGES);
    // ALLOC_CMA 설정 시, CMA 영역의 free page 수 감소
#endif

    /*
     * Check watermarks for an order-0 allocation request. If these
     * are not met, then a high-order request also cannot go ahead
     * even if a suitable page happened to be free.
     */
    if (free_pages <= min + z->lowmem_reserve[classzone_idx])
        return false; 
    // free_page 의 양이 OOM 막기 위해 예약된 lowmem_reserve 를 제외한 min 보다 작다면 
    // 기준 watermark 보다 작게 되므로 false 반환
    //
    /* If this is an order-0 request then the watermark is fine */
    if (!order)
        return true;
        
    /* For a high-order request, check at least one suitable page is free */
    for (o = order; o < MAX_ORDER; o++) {
        // 현재 요청 order 보다 상위 order 의 free_area 순회 
        struct free_area *area = &z->free_area[o];
        int mt;
        
        if (!area->nr_free)
            continue;
        // 상위 order 에 free 없다면 계속 위로
        if (alloc_harder)
            return true;

        for (mt = 0; mt < MIGRATE_PCPTYPES; mt++) {
            if (!list_empty(&area->free_list[mt]))
                return true;
        }
        // pcp list 에도 없는지 검사 

#ifdef CONFIG_CMA
        if ((alloc_flags & ALLOC_CMA) &&
            !list_empty(&area->free_list[MIGRATE_CMA])) {
            return true;
        }
#endif
    }
    return false;
}
```
**__zone_watermark_ok** 함수는 order 의 page 를 할당하였을 때, 

```c
zone_allows_reclaim
```
```c
node_reclaim
```
```c
zone_watermark_ok

// 현재 zone 의 free page 가 mark 의 기준 경계값 벗어나는지 검사
bool zone_watermark_ok(struct zone *z, unsigned int order, unsigned long mark,
              int classzone_idx, unsigned int alloc_flags)
{
    return __zone_watermark_ok(z, order, mark, classzone_idx, alloc_flags,
                    zone_page_state(z, NR_FREE_PAGES));
    // zone_page_state 함수를 통해 z 의 statistics 정보중 NR_FREE_PAGES 에 해당하는
    // free page 의 수를 구함 
}
```
**zone_watermark_ok** 함수에서는 **zone_page_state** 함수를 통해 zone 별 통계정보를 관리하는 **zone->vm_stat** 의 첫번째 요소인 현재 zone 의 free page 의 정보를 알아오고 **__zone_watermark_ok** 함수를 통해 mark 라는 watermark 가 현재 free page 의 수에서 OOM 을 막기위해 비상용으로 예약된 **zone->lowmem_reserve** 을 제외한 값보다 큰지 검사한다. 즉 order 에 해당하는 memroy request 가 mark 를 넘는지 검사한다. 
```
```c
rmqueue
```
```c
prep_new_page
```
```c
__alloc_pages_slowpath
```
