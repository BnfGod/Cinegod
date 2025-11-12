#Archivos
cmake_minimum_required(VERSION 3.16)
project(CINE)

set(CMAKE_CXX_STANDARD 11)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

include_directories("Codigo/HPP")

file(GLOB_RECURSE CPP CONFIGURE_DEPENDS "Codigo/CPP/*.cpp")

add_executable(CINE "Codigo/main.cpp" ${CPP})

