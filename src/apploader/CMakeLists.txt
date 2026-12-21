add_library(apploader STATIC
    apploader.c
    apploader_get_ios.c
)

target_link_libraries(apploader
    bslug
    library
)
