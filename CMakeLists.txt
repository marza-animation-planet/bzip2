cmake_minimum_required(VERSION 3.26...3.31)
project(bzip2 VERSION 1.0.8 LANGUAGES C)

# Option to control executable installation
option(BZIP2_INSTALL_EXECUTABLES "Install bzip2 and bzip2recover executables" ON)
option(BZIP2_SKIP_INSTALL_LIBRARY "Skip installing bzip2 library" OFF)

# Library source files
set(BZIP2_SOURCES
    blocksort.c
    huffman.c
    crctable.c
    randtable.c
    compress.c
    decompress.c
    bzlib.c
)

# Create static library
add_library(bz2 STATIC ${BZIP2_SOURCES})
set_target_properties(bz2 PROPERTIES POSITION_INDEPENDENT_CODE ON)

# Set library properties
set_target_properties(bz2 PROPERTIES
    OUTPUT_NAME "bz2"
    VERSION ${PROJECT_VERSION}
    SOVERSION 1
    PUBLIC_HEADER "bzlib.h"
)

# Compiler flags
target_compile_definitions(bz2 PRIVATE
    _FILE_OFFSET_BITS=64
)

target_compile_options(bz2 PRIVATE
    $<$<PLATFORM_ID:Linux>:-Wall>
    $<$<PLATFORM_ID:Linux>:-Winline>
    $<$<PLATFORM_ID:Windows>:/W3>
)

# Include directories
target_include_directories(bz2 PUBLIC
    $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}>
    $<INSTALL_INTERFACE:include>
)

# Build bzip2 executable
add_executable(bzip2-exe bzip2.c)
set_target_properties(bzip2-exe PROPERTIES OUTPUT_NAME "bzip2")
target_link_libraries(bzip2-exe PRIVATE bz2)
target_compile_definitions(bzip2-exe PRIVATE _FILE_OFFSET_BITS=64)
target_compile_options(bzip2-exe PRIVATE -Wall)

# Build bzip2recover executable
add_executable(bzip2recover bzip2recover.c)
target_compile_definitions(bzip2recover PRIVATE _FILE_OFFSET_BITS=64)
target_compile_options(bzip2recover PRIVATE -Wall)

# Installation rules
# Conditionally install the library
if(NOT BZIP2_SKIP_INSTALL_LIBRARY)
    install(TARGETS bz2
        ARCHIVE DESTINATION lib
        LIBRARY DESTINATION lib
        PUBLIC_HEADER DESTINATION include
    )
endif()

# Conditionally install executables
if(BZIP2_INSTALL_EXECUTABLES)
    install(TARGETS bzip2-exe bzip2recover
        RUNTIME DESTINATION bin
    )
endif()
