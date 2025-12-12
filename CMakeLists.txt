cmake_minimum_required(VERSION 3.16)
project(retro-snake VERSION 0.1.0 LANGUAGES C)

# Configure CMake
set(CMAKE_C_STANDARD 11)
set(CMAKE_C_STANDARD_REQUIRED ON)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

# SDL build options
set(SDL_SHARED OFF CACHE BOOL "Build SDL3 as shared library" FORCE)
set(SDL_STATIC ON CACHE BOOL "Build SDL3 as static library" FORCE)
set(SDL_TEST_LIBRARY OFF CACHE BOOL "Build SDL3 test library" FORCE)
set(SDL_TESTS OFF CACHE BOOL "Build SDL3 tests" FORCE)

# Add SDL Library
add_subdirectory(external/SDL)

# Collect source files
file(GLOB SOURCES "src/*.c")

# Create executable
add_executable(${PROJECT_NAME} ${SOURCES})

# Link SDL3 static library
target_link_libraries(${PROJECT_NAME} PRIVATE SDL3::SDL3)

# Platform-specific settings
if(WIN32)
  # Windows-specific: hide console in release builds
  if(CMAKE_BUILD_TYPE STREQUAL "release")
    set_target_properties(${PROJECT_NAME} PROPERTIES WIN32_EXECUTABLE TRUE)
  endif()
endif()

if(APPLE)
  # macOS-specific settings
  if(CMAKE_BUILD_TYPE STREQUAL "release")
    set_target_properties(${PROJECT_NAME} PROPERTIES MACOSX_BUNDLE FALSE)
  endif()
endif()