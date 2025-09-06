cmake_minimum_required(VERSION 3.16)
project(parallel-programming-3)

set(CMAKE_CXX_STANDARD 17)

find_package(MPI REQUIRED)

add_executable(parallel-programming-3 src/main.cpp src/matrix.hpp)

target_link_libraries(parallel-programming-3 PUBLIC MPI::MPI_CXX)