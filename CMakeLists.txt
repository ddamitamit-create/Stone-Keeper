cmake_minimum_required(VERSION 3.16)
project(StoneKeeper LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

add_subdirectory(MyLibs)
add_subdirectory(StoneKeeper)
add_subdirectory(Sandbox)

set(SK_PCH "${CMAKE_CURRENT_SOURCE_DIR}/MyLibs/pch/skpch.h")

target_precompile_headers(StoneKeeper PRIVATE
        $<$<COMPILE_LANGUAGE:CXX>:${SK_PCH}>
)
