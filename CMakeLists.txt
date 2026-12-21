cmake_minimum_required(VERSION 3.15)
list(APPEND CMAKE_MODULE_PATH "${CMAKE_SOURCE_DIR}/cmake")

project(
    brainslug2-wii
    LANGUAGES ASM C CXX
)

if(CMAKE_SYSTEM_NAME MATCHES "NintendoWii")
    set(BUILD_LOADER_DEFAULT ON)
else()
    set(BUILD_LOADER_DEFAULT OFF)
endif()

option(BUILD_LOADER "Build the application loader" ${BUILD_LOADER_DEFAULT})
option(BUILD_TESTS "Build and run tests" OFF)

set(CMAKE_C_STANDARD 11)
set(CMAKE_CXX_STANDARD 20)

include(GNUInstallDirs)

add_library(bslug INTERFACE)
target_include_directories(bslug INTERFACE
    ${CMAKE_CURRENT_SOURCE_DIR}
)

find_package(PkgConfig)
pkg_check_modules(MXML mxml IMPORTED_TARGET)

add_subdirectory(src)

if(BUILD_TESTS)
    enable_testing()
    add_subdirectory(test)
endif()

# Install targets

if(CMAKE_SYSTEM_NAME MATCHES "NintendoWii")
    set(BSLUGDIR "$ENV{DEVKITPRO}/bslug")

    install(DIRECTORY "bslug_include/" DESTINATION "${BSLUGDIR}/include")
    install(DIRECTORY symbols DESTINATION "${BSLUGDIR}")
    install(FILES
        bslug.ld
        bslug_elf.ld
        DESTINATION "${BSLUGDIR}"
    )
endif()
