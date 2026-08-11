# embedded-c-components

嵌入式 C 语言通用组件库：**buffer / crc32 / heap / linked-list / map / queue**。

纯 C99 实现，无平台依赖（除 crc32 可选硬件加速），可直接用于 MCU 工程
（Keil / IAR / STM32CubeIDE）或桌面端测试。源自 [Ozan Tezcan](https://github.com/Codeman84/embedded-c-components)，
BSD-3-Clause 许可，本仓库在此基础上有 bug 修复与文档补充（见 [CHANGELOG.md](CHANGELOG.md)）。

## 组件一览

| 组件 | 目录 | 功能 | 核心结构 | 时间复杂度 |
| --- | --- | --- | --- | --- |
| Buffer | [buffer/](buffer/) | 二进制序列化缓冲（协议解析/组包） | 动态字节数组 + 读写游标 | put/get O(1)，扩容均摊 O(1) |
| CRC32c | [crc32/](crc32/) | CRC32 校验（软件查表 + x86/aarch64 硬件指令） | 查表 / SSE4.2 / ARMv8 | 按字节查表，硬件指令逐 8 字节 |
| Heap | [heap/](heap/) | 最小堆（可作最大堆/优先队列） | 数组实现的二叉堆 | push/pop O(log n) |
| Linked List | [linked-list/](linked-list/) | 侵入式双向链表（可作栈/队列/双端队列） | 环形侵入式节点 | 增删 O(1) |
| Map | [map/](map/) | 哈希表（开放寻址 + 线性探测） | 单一数组 | get/put/del 均摊 O(1) |
| Queue | [queue/](queue/) | 泛型动态队列（可作栈/双端队列） | 动态数组 | 头尾增删均摊 O(1) |

每个组件都是**单文件**（`sc_xxx.c` + `sc_xxx.h`），无依赖、无宏开关黑魔法，
拷两个文件进工程即可用。组件均带 `xxx_test.c`（基于 `assert` 的单元测试）
和 `xxx_example.c`（可运行示例）。

## 快速开始

### 1. 一键构建（桌面验证）

需要 CMake ≥ 3.10 和任意 C99 编译器（GCC / Clang / MSVC）。

```bash
cmake -B build -G Ninja
cmake --build build
```

### 2. 构建并运行全部单元测试

```bash
cmake -B build -G Ninja -DSC_BUILD_TEST=ON
cmake --build build
ctest --test-dir build --output-on-failure
```

测试全部通过时 `ctest` 输出类似：

```
100% tests passed, 0 tests failed out of 6
```

### 3. 直接编译单个组件（无需 CMake）

```bash
gcc -std=c99 -Wall -Wextra -o heap_test heap/heap_test.c heap/sc_heap.c
./heap_test
```

## 在嵌入式工程中使用

以 STM32 Keil / CubeIDE 为例：

1. 把需要的组件目录（如 `heap/`）加入工程源码组；
2. 把组件目录加入头文件搜索路径；
3. 直接调用 API，例如：

```c
#include "sc_heap.h"

struct sc_heap heap;
sc_heap_init(&heap, 0);                       // 0 = 按需扩容

sc_heap_add(&heap, 10, (void *)"low-prio");
sc_heap_add(&heap, 1,  (void *)"high-prio");

struct sc_heap_data *e = sc_heap_pop(&heap);  // 先取到 key=1
sc_heap_term(&heap);
```

crc32 组件在 MCU 上默认走软件查表路径；x86_64 / aarch64 桌面端可自动启用硬件
指令加速（详见 [crc32/README.md](crc32/README.md)）。

## 目录结构

```
embedded-c-components/
├── CMakeLists.txt          # 顶层构建：一键编译全部组件
├── buffer/                 # 二进制序列化缓冲
├── crc32/                  # CRC32c 校验
├── heap/                   # 最小堆 / 优先队列
├── linked-list/            # 侵入式双向链表
├── map/                    # 开放寻址哈希表
├── queue/                  # 泛型动态队列
├── CHANGELOG.md            # 变更记录（含 bug 修复说明）
└── LICENSE                 # BSD-3-Clause
```

## 各组件亮点（为什么值得在简历/面试里写）

- **Buffer**：字符串按「长度前缀 + 零结尾」存储，读字符串直接返回内部指针、
  零拷贝零分配；读写失败采用**惰性错误检查**（`sc_buf_valid()`），批量操作
  结束时统一判错，避免每个 put/get 都写错误处理分支。
- **Map**：开放寻址 + 线性探测，**单一数组**承载全部数据，天然贴合 cache line
  和硬件预取；删除用「回填后继元素」而非墓碑（tombstone），无删除空洞。
- **Linked List**：**侵入式**设计，链表节点嵌在业务结构体里，插入/删除零分配。
- **Heap**：最小堆，取反 key 即可当最大堆；`SC_HEAP_MAX` 防 size_t 溢出。
- **Queue**：泛型队列（头/尾均可增删），可作 stack / queue / dequeue 三种结构。

## License

BSD-3-Clause，Copyright 2021 Ozan Tezcan，详见 [LICENSE](LICENSE)。
