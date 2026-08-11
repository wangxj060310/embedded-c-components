cmake_minimum_required(VERSION 3.10)

# --------------------------------------------------------------------------- #
# embedded-c-components : 顶层构建入口
# 一键构建全部 6 个组件库，可选用 -DSC_BUILD_TEST=ON 编译并运行单元测试。
#
# 用法：
#   cmake -B build -G Ninja
#   cmake --build build
#   ctest --test-dir build --output-on-failure      # 需要 -DSC_BUILD_TEST=ON
# --------------------------------------------------------------------------- #

project(embedded-c-components C)

set(CMAKE_C_STANDARD 99)
set(CMAKE_C_STANDARD_REQUIRED ON)
set(CMAKE_C_EXTENSIONS OFF)

# 组件库类型：默认编译为静态库，可改为 SHARED
if (NOT DEFINED SC_LIBRARY_TYPE)
    set(SC_LIBRARY_TYPE STATIC CACHE STRING "Library type for all components")
endif ()

# 是否构建单元测试（各组件 *_test.c，基于 assert 断言）
option(SC_BUILD_TEST "Build component unit tests" OFF)

# 必须在顶层启用，否则 ctest 从构建根目录运行时找不到任何测试
if (SC_BUILD_TEST)
    enable_testing()
endif ()

if (NOT CMAKE_C_COMPILER_ID MATCHES "MSVC")
    set(CMAKE_C_FLAGS "${CMAKE_C_FLAGS} -Wall -Wextra -pedantic")
endif ()

add_subdirectory(buffer)
add_subdirectory(crc32)
add_subdirectory(heap)
add_subdirectory(linked-list)
add_subdirectory(map)
add_subdirectory(queue)

# 汇总提示
message(STATUS "embedded-c-components: SC_BUILD_TEST=${SC_BUILD_TEST}")
