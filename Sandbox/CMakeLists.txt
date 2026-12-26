add_executable(Sandbox
    src/SandboxApp.cpp
)

target_link_libraries(Sandbox PRIVATE StoneKeeper)
target_precompile_headers(Sandbox PRIVATE
        $<$<COMPILE_LANGUAGE:CXX>:${CMAKE_SOURCE_DIR}/MyLibs/pch/skpch.h>
)