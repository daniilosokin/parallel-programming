cmake_minimum_required(VERSION 3.16)
project(parallel-programming-4 LANGUAGE CUDA)

set(CMAKE_CUDA_STANDARD 17)

add_executable(parallel-programming-4 src/main.cu src/matrix.cuh)

set_target_properties(parallel-programming-4 PROPERTIES CUDA_SEPARABLE_COMPILATION ON)