add_library(library INTERFACE)
target_include_directories(library INTERFACE
    ${CMAKE_CURRENT_SOURCE_DIR}
)

add_subdirectory(libelf)
add_subdirectory(search)
add_subdirectory(modules)

if(BUILD_LOADER)
    add_subdirectory(di)
    add_subdirectory(apploader)

    add_executable(brainslug
        main.c
    )
    target_link_libraries(brainslug
        apploader
        bslug
        di
        fat
        library
        module
        search
    )
    ogc_create_dol(brainslug)
endif()
