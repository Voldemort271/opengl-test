cmake_minimum_required(VERSION 4.1)
project(opengl_test)

set(CMAKE_CXX_STANDARD 20)

find_package(OpenGL REQUIRED)
find_package(glfw3 REQUIRED)
find_package(GLEW REQUIRED)

add_executable(opengl_test src/main.cpp)

target_link_libraries(opengl_test
        OpenGL::GL
        glfw
        GLEW::GLEW
)
