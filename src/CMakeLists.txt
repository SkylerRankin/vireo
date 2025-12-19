project(vireo LANGUAGES CXX)

# Header files
set(CXX_HEADERS
)
set_source_files_properties(${CXX_HEADERS} PROPERTIES HEADER_FILE_ONLY true)

# Source files
set(CXX_SOURCES
    main.cpp
)

add_executable(vireo ${CXX_SOURCES} ${CXX_HEADERS})
target_link_libraries(vireo PRIVATE)
target_include_directories(vireo PRIVATE include)
