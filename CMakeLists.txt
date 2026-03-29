cmake_minimum_required(VERSION 3.10)
project(myboostapp)

set(CMAKE_CXX_STANDARD 17)

find_package(Boost REQUIRED)

add_executable(myboostapp main.cpp)

target_include_directories(myboostapp PRIVATE ${Boost_INCLUDE_DIRS})
target_link_libraries(myboostapp PRIVATE uring)
