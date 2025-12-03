cmake_minimum_required(VERSION 3.10.0)
project(ray-tracer VERSION 0.1.0 LANGUAGES C CXX)

add_executable(ray-tracer main.cpp)
target_include_directories(ray-tracer PRIVATE ${CMAKE_CURRENT_SOURCE_DIR}/include)