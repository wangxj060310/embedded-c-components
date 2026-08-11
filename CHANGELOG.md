# Changelog

## [1.1.0] - 本地维护分支

基于上游 v1.x（Ozan Tezcan, BSD-3-Clause）的本地维护分支，补充：

### Bug 修复

- **heap: 修复扩容时多分配一倍内存的问题**（`heap/sc_heap.c` `sc_heap_add()`）
  - 原代码：`cap = h->cap * 2; m = cap * 2 * sizeof(...)`，`cap` 已是原容量
    的 2 倍，再乘 2 导致实际分配 4 倍原容量，只使用 2 倍，造成内存浪费，
    在内存受限的 MCU 上会提高 `realloc` 失败概率。
  - 修复：`m = cap * sizeof(...)`，扩容时精确分配 2 倍原容量。
  - 验证：`heap/heap_test.c` 全部通过；`gcc -Wall -Wextra -pedantic` 无警告。

### 工程完善

- 新增顶层 `CMakeLists.txt`：一键构建全部 6 个组件，`-DSC_BUILD_TEST=ON`
  可构建并运行全部单元测试（`ctest`）。
- 新增根 `README.md`：组件一览、快速开始、嵌入式接入示例、面试亮点。
- 新增 `.gitignore`：排除编译产物与 IDE 文件。

### 文档

- 各组件保留上游英文 `README.md`；根 README 提供中文总览与快速开始。
