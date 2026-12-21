add_library(search STATIC
    fsm.c
    search.c
    symbol.c
)

target_link_libraries(search PRIVATE
    bslug
    library
    elf
    PkgConfig::MXML
)
