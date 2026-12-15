cmake_minimum_required(VERSION 3.29)

if(NOT CMAKE_BUILD_TYPE)
    set(CMAKE_BUILD_TYPE "Debug")
endif()

project(opengl-clear-color-qt6-dynamic-clang-msvc-vscodium LANGUAGES C CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

set(QT_PATH "C:/Qt/6.12.1_dynamic_clang_msvc" CACHE PATH "Path to dynamic Qt 6 installation")
list(APPEND CMAKE_PREFIX_PATH "${QT_PATH}")

find_package(Qt6 REQUIRED COMPONENTS Widgets OpenGLWidgets)

set(APP_TARGET app)

set(PROJECT_SOURCES
    src/main.cpp
    src/mainwindow.h
    src/mainwindow.cpp
)

qt_add_executable(${APP_TARGET} ${PROJECT_SOURCES})

set_target_properties(${APP_TARGET} PROPERTIES
    AUTOMOC ON
    LINKER_TYPE LLD
)

if(NOT CMAKE_BUILD_TYPE STREQUAL "Debug")
    set_target_properties(${APP_TARGET} PROPERTIES
        WIN32_EXECUTABLE TRUE
    )
endif()

target_include_directories(${APP_TARGET} PRIVATE
    ${CMAKE_CURRENT_SOURCE_DIR}/src
)

target_link_libraries(${APP_TARGET} PRIVATE
    Qt6::Widgets
    Qt6::OpenGLWidgets
    opengl32
)
