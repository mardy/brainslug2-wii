add_library(module STATIC
    module.c
)

target_link_libraries(module
    bslug
    library
    elf
)
