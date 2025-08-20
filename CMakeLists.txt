cmake_minimum_required(VERSION 3.30)
project(GLFWTest)

# Ajoute GLFW comme sous-projet
add_subdirectory("C:/Dev/glfw-master/glfw-master" glfw_build)

# Ajoute GLAD comme bibliothèque statique
add_library(glad STATIC "C:/Dev/glad-master/glad-master/src/glad.c")
target_include_directories(glad PUBLIC "C:/Dev/glad-master/glad-master/include")

# Crée l'exécutable
add_executable(GLFWTest main/main.cpp)

# Inclure les headers
target_include_directories(GLFWTest PRIVATE
    "C:/Dev/glfw-master/glfw-master/include"
    "C:/Dev/glad-master/glad-master/include"
)

# Lier les bibliothèques
target_link_libraries(GLFWTest PRIVATE glad glfw opengl32)