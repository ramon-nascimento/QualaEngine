add_library(Engine SHARED
    src/test.cpp
)

target_include_directories(Engine PUBLIC
    ${CMAKE_CURRENT_SOURCE_DIR}/include
)

target_compile_options(Engine PRIVATE
    -Wall -Wextra -Wpedantic
)
