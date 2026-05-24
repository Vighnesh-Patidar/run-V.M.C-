cmake_minimum_required(VERSION 3.16)

set(CMAKE_CXX_STANDARD 17)

set(CMAKE_CXX_STANDARD_REQUIRED ON)

project(RISC-V_VM CXX)

set(CMAKE_BUILD_TYPE Debug)

add_executable(riscv_vm src/main.cpp src/cpu.cpp src/memory.cpp src/decoder.cpp)

target_include_directories(riscv_vm PRIVATE include/)

target_compile_options(riscv_vm PRIVATE -Wall -Wextra -g)