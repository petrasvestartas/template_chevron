# template_chevron: Chevron folded plate structures on the Annen surfaces, a template of wood (https://github.com/petrasvestartas/wood).
#
# Built two ways:
#   - inside wood, as the submodule wood/templates/chevron: wood is configured already and builds this
#     template's examples and tests with its own (WOOD_TEMPLATE_TARGETS);
#   - on its own, `cmake -S . -B build`: wood from WOOD_LOCAL, else ../wood beside this repository, else a
#     clone of wood main (without its template submodules); only wood_core is built from it.
cmake_minimum_required(VERSION 3.27)
project(template_chevron CXX)

# ═══════════════════════════════════════════════════════════════════════════
# wood
# ═══════════════════════════════════════════════════════════════════════════
if(NOT TARGET wood_core)
    set(CMAKE_CXX_STANDARD 23)
    set(CMAKE_CXX_STANDARD_REQUIRED True)
    set(CMAKE_BUILD_TYPE Release)
    set(CMAKE_EXPORT_COMPILE_COMMANDS ON)
    if(MSVC)
        add_compile_options(/utf-8)
    endif()
    set(WOOD_LOCAL "$ENV{WOOD_LOCAL}" CACHE PATH "Local wood checkout; ../wood beside this repository, or a clone of wood main when empty")
    if(NOT WOOD_LOCAL AND EXISTS "${CMAKE_CURRENT_SOURCE_DIR}/../wood/CMakeLists.txt")
        set(WOOD_LOCAL "${CMAKE_CURRENT_SOURCE_DIR}/../wood")
    endif()
    include(FetchContent)
    if(WOOD_LOCAL)
        message(STATUS "template_chevron: using local wood at ${WOOD_LOCAL}")
        add_subdirectory(${WOOD_LOCAL} ${CMAKE_BINARY_DIR}/wood)
    else()
        FetchContent_Declare(wood
            GIT_REPOSITORY https://github.com/petrasvestartas/wood.git
            GIT_TAG        main
            GIT_SHALLOW    TRUE
            GIT_SUBMODULES ""
        )
        FetchContent_MakeAvailable(wood)
    endif()
    set(CMAKE_RUNTIME_OUTPUT_DIRECTORY ${CMAKE_BINARY_DIR})
endif()

# ═══════════════════════════════════════════════════════════════════════════
# The template
# ═══════════════════════════════════════════════════════════════════════════
# Headers are included from this repository's root, as `src/templates/chevron/...`, the same path as inside wood.
add_library(template_chevron STATIC
    src/templates/chevron/chevron.cpp
    src/templates/chevron/chevron_assembly.cpp
    src/templates/chevron/chevron_shifted.cpp
)
target_include_directories(template_chevron PUBLIC ${CMAKE_CURRENT_SOURCE_DIR})
target_link_libraries(template_chevron PUBLIC $<COMPILE_ONLY:wood_core>)
if(NOT MSVC)
    target_compile_options(template_chevron PRIVATE -Wall -Wextra -Wpedantic)
endif()
target_precompile_headers(template_chevron REUSE_FROM wood_core)

# examples, tests and tools: when this repository is the project, or wood builds its templates' targets
if(NOT PROJECT_IS_TOP_LEVEL AND NOT WOOD_TEMPLATE_TARGETS)
    return()
endif()
if(PROJECT_IS_TOP_LEVEL)
    enable_testing()
endif()

# ═══════════════════════════════════════════════════════════════════════════
# Examples
# ═══════════════════════════════════════════════════════════════════════════
set(TEMPLATE_CHEVRON_EXAMPLES
    templates_chevron_1_chevron
    templates_chevron_2_shifted
    templates_chevron_3_max2_arch
    templates_chevron_4_chevron_assembly
    templates_chevron_5_shifted_assembly
    templates_chevron_6_max2_assembly
)
foreach(example IN LISTS TEMPLATE_CHEVRON_EXAMPLES)
    ADD_EXE(${example} examples/${example}.cpp)
    target_link_libraries(${example} PRIVATE template_chevron)
endforeach()

# ═══════════════════════════════════════════════════════════════════════════
# Tools
# ═══════════════════════════════════════════════════════════════════════════
# the joint library page's sweep on this template's plates (wood's tools/joint_library_figures/make.sh runs it)
foreach(tool IN ITEMS chevron_joint_tiles)
    ADD_EXE(${tool} tools/${tool}.cpp)
    target_link_libraries(${tool} PRIVATE template_chevron)
    target_compile_definitions(${tool} PRIVATE WOOD_SOURCE_DIR="${WOOD_SOURCE_DIR}")
endforeach()
