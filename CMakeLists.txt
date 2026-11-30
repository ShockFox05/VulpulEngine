cmake_minimum_required(VERSION 3.25...3.31)
project(VulpulEngine VERSION 0.0.1 LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 23)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

add_library(VulpulEngine STATIC
        src/engine.cpp
)
add_library(Vulpul::Engine ALIAS VulpulEngine)

target_include_directories(VulpulEngine
        PUBLIC
        $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/include>
        $<INSTALL_INTERFACE:include>
        PRIVATE
        ${CMAKE_CURRENT_SOURCE_DIR}/src
)
