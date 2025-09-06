cmake_minimum_required(VERSION 3.16)
project(parallel-programming-2)

set(CMAKE_CXX_STANDARD 17)

find_package(OpenMP REQUIRED)

add_executable(parallel-programming-2 src/main.cpp src/matrix.hpp)

target_link_libraries(parallel-programming-2 PUBLIC OpenMP::OpenMP_CXX)