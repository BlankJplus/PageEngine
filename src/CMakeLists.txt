cmake_minimum_required(VERSION 3.28)

project(PageEngine LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 20)

set(IMGUI ../lib/extern)

set(SOURCE
    pageng.cpp
    ${IMGUI}/backend/imgui_impl_sdl3.cpp
    ${IMGUI}/backend/imgui_impl_wgpu.cpp
    ${IMGUI}/imgui/imgui_draw.cpp
    ${IMGUI}/imgui/imgui_tables.cpp
    ${IMGUI}/imgui/imgui_widgets.cpp
    ${IMGUI}/imgui/imgui.cpp
)

find_package(SDL3 REQUIRED CONFIG)

add_library(wgpu_native STATIC IMPORTED GLOBAL)

set_target_properties(wgpu_native PROPERTIES
    INTERFACE_INCLUDE_DIRECTORIES "${CMAKE_CURRENT_SOURCE_DIR}/../lib/extern/wgpu-native/include"
    IMPORTED_LOCATION "${CMAKE_CURRENT_SOURCE_DIR}/../lib/extern/wgpu-native/lib/libwgpu_native.a"
)

add_library(${PROJECT_NAME} SHARED ${SOURCE})

target_link_libraries(${PROJECT_NAME} PRIVATE SDL3::SDL3)

target_link_libraries(${PROJECT_NAME} PRIVATE wgpu_native m pthread dl)

target_include_directories(${PROJECT_NAME} PRIVATE "${CMAKE_CURRENT_SOURCE_DIR}/../lib/extern/backend")

target_include_directories(${PROJECT_NAME} PRIVATE "${CMAKE_CURRENT_SOURCE_DIR}/../lib/extern/imgui")

target_include_directories(${PROJECT_NAME} PUBLIC "${CMAKE_CURRENT_SOURCE_DIR}/../include")

target_include_directories(${PROJECT_NAME} PUBLIC "${CMAKE_CURRENT_SOURCE_DIR}/../include/PageEngine")

target_compile_definitions(${PROJECT_NAME} PUBLIC IMGUI_IMPL_WEBGPU_BACKEND_WGPU)