cmake_minimum_required(VERSION 3.16)
project(retro-snake VERSION 0.1.1 LANGUAGES C)

# Configure CMake
set(CMAKE_C_STANDARD 11)
set(CMAKE_C_STANDARD_REQUIRED ON)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

# SDL build options
set(SDL_SHARED OFF CACHE BOOL "Build SDL3 as shared library" FORCE)
set(SDL_STATIC ON CACHE BOOL "Build SDL3 as static library" FORCE)

# Disable SDL Extras
set(SDL_AUDIO     OFF CACHE BOOL "" FORCE)
set(SDL_JOYSTICK  OFF CACHE BOOL "" FORCE)
set(SDL_HAPTIC    OFF CACHE BOOL "" FORCE)
set(SDL_HIDAPI    OFF CACHE BOOL "" FORCE)
set(SDL_CAMERA    OFF CACHE BOOL "" FORCE)
set(SDL_SENSOR    OFF CACHE BOOL "" FORCE)
set(SDL_DIALOG    OFF CACHE BOOL "" FORCE)
set(SDL_TRAY      OFF CACHE BOOL "" FORCE)
set(SDL_POWER     OFF CACHE BOOL "" FORCE)
set(SDL_GPU       OFF CACHE BOOL "" FORCE)
set(SDL_VIDEO     ON  CACHE BOOL "" FORCE)
set(SDL_RENDER    ON  CACHE BOOL "" FORCE)

# Add SDL Library
add_subdirectory(external/SDL)

# Collect source files
file(GLOB SOURCES "src/*.c")

# Create executable
add_executable(${PROJECT_NAME} ${SOURCES})

# Link SDL3 static library
target_link_libraries(${PROJECT_NAME} PRIVATE SDL3::SDL3)
