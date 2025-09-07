cmake_minimum_required(VERSION 3.10)
project(learnopengl)

set(CMAKE_CXX_STANDARD 17)

# Add glad and GLFW include directories
include_directories(include)

# Find GLFW and OpenGL
find_package(OpenGL REQUIRED)
find_package(PkgConfig REQUIRED)
pkg_search_module(GLFW REQUIRED glfw3)

include_directories(${GLFW_INCLUDE_DIRS})
link_directories(${GLFW_LIBRARY_DIRS})

# Source files
set(SOURCES
    src/main.cpp
    src/glad.c
)

# Create the executable
add_executable(learnopengl ${SOURCES})

# Link libraries
target_link_libraries(learnopengl
    ${GLFW_LIBRARIES}
    OpenGL::GL
)
