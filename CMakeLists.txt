cmake_minimum_required(VERSION 3.10)

project(LogisticsSimulator VERSION 1.0)

# Set C++ standard
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED True)

# Add compiler flags
if(MSVC)
    add_compile_options(/W4)
else()
    add_compile_options(-Wall -Wextra -pedantic)
endif()

# Source files
set(SOURCES
    src/main.cpp
    src/graph.cpp
    src/dijkstra.cpp
    src/optimizer.cpp
)

# Create executable
add_executable(logistics_simulator ${SOURCES})

# Include directories
target_include_directories(logistics_simulator PUBLIC
    ${PROJECT_SOURCE_DIR}/src
)

# Enable testing
enable_testing()
add_subdirectory(tests)
