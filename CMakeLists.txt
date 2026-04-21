cmake_minimum_required(VERSION 3.10)
project(problem_069)
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
add_executable(code src/main.cpp)
target_include_directories(code PRIVATE ${CMAKE_CURRENT_SOURCE_DIR})

add_executable(selftest tests/selftest.cpp)
target_include_directories(selftest PRIVATE ${CMAKE_CURRENT_SOURCE_DIR})
