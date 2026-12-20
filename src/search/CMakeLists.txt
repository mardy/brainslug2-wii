add_library(search STATIC
    fsm.c
    search.c
    symbol.c
)

target_link_libraries(search
    bslug
    library
    elf
    PkgConfig::MXML
)
