cmake_minimum_required(VERSION 3.24)

list(APPEND CMAKE_MODULE_PATH "${CMAKE_CURRENT_SOURCE_DIR}/cmake")

set_property(DIRECTORY APPEND PROPERTY CMAKE_CONFIGURE_DEPENDS "${CMAKE_CURRENT_SOURCE_DIR}/package.json")
file(READ "${CMAKE_CURRENT_SOURCE_DIR}/package.json" IMPLAY_PACKAGE_JSON)
string(JSON IMPLAY_VERSION ERROR_VARIABLE IMPLAY_VERSION_ERROR GET "${IMPLAY_PACKAGE_JSON}" version)
if(IMPLAY_VERSION_ERROR OR NOT IMPLAY_VERSION MATCHES "^[0-9]+\\.[0-9]+\\.[0-9]+$")
  message(FATAL_ERROR "package.json must contain a version like 1.6.2")
endif()

project(ImPlay VERSION "${IMPLAY_VERSION}")
set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

set(IMPLAY_UI "slint" CACHE STRING "UI frontend to build: slint or imgui")
set_property(CACHE IMPLAY_UI PROPERTY STRINGS slint imgui)
if(IMPLAY_UI STREQUAL "imgui")
  include(imgui/ImPlayImGui.cmake)
  return()
elseif(NOT IMPLAY_UI STREQUAL "slint")
  message(FATAL_ERROR "IMPLAY_UI must be 'slint' or 'imgui', got '${IMPLAY_UI}'")
endif()

include(CMakeDependentOption)

option(USE_OPENGL_ES3 "Compile with OpenGL ES 3.0 loader" ON)
option(CREATE_PACKAGE "Create binary packages with CPack" OFF)
cmake_dependent_option(USE_MPV_WIN_BUILD "Use Prebuilt static mpv dll on Windows" ON "WIN32" OFF)
cmake_dependent_option(USE_XDG_PORTAL "Use xdg-desktop-portal for file dialogs on Linux" OFF "UNIX;NOT APPLE" OFF)

set(CMAKE_POLICY_VERSION_MINIMUM 3.5)
include(FetchContent)

FetchContent_Declare(
  fmt
  URL https://github.com/fmtlib/fmt/archive/refs/tags/12.2.1.zip
)
FetchContent_Declare(
  json
  URL https://github.com/nlohmann/json/archive/refs/tags/v3.12.0.zip
)
FetchContent_Declare(
  Slint
  GIT_REPOSITORY https://github.com/slint-ui/slint.git
  GIT_TAG v1.17.1
  SOURCE_SUBDIR api/cpp
)
set(FMT_MODULE OFF CACHE BOOL "" FORCE)
set(SLINT_FEATURE_RENDERER_FEMTOVG ON CACHE BOOL "" FORCE)
# The C++ bindings exclude unstable WGPU image variants. Keep the Rust runtime
# on the same OpenGL-only layout instead of inheriting an older WGPU cache value.
set(SLINT_FEATURE_RENDERER_FEMTOVG_WGPU OFF CACHE BOOL "" FORCE)
set(SLINT_FEATURE_RENDERER_SOFTWARE OFF CACHE BOOL "" FORCE)
FetchContent_MakeAvailable(fmt json Slint)

find_package(Threads REQUIRED)

if(USE_MPV_WIN_BUILD)
  include(GetMpvWinDev)
  get_mpv_win_dev(mpv_dev)
endif()

# The Zig mpv core (source/zig, built by build.zig) makes every libmpv call.
find_program(ZIG_EXECUTABLE zig REQUIRED)
set(IMPLAY_ZIG_PREFIX ${CMAKE_BINARY_DIR}/zig-out)
set(IMPLAY_ZIG_ARGS --prefix ${IMPLAY_ZIG_PREFIX} --cache-dir ${CMAKE_BINARY_DIR}/.zig-cache)
if(CMAKE_BUILD_TYPE STREQUAL "Debug")
  list(APPEND IMPLAY_ZIG_ARGS -Doptimize=Debug)
else()
  list(APPEND IMPLAY_ZIG_ARGS -Doptimize=ReleaseSafe)
endif()
if(MPV_INCLUDE_DIRS)
  list(APPEND IMPLAY_ZIG_ARGS -Dmpv-include=${MPV_INCLUDE_DIRS})
endif()
if(WIN32)
  list(APPEND IMPLAY_ZIG_ARGS -Dtarget=x86_64-windows-msvc)
  set(IMPLAY_MPV_CORE_LIB ${IMPLAY_ZIG_PREFIX}/lib/implay_mpv.lib)
else()
  set(IMPLAY_MPV_CORE_LIB ${IMPLAY_ZIG_PREFIX}/lib/libimplay_mpv.a)
endif()
file(GLOB IMPLAY_ZIG_SOURCES CONFIGURE_DEPENDS ${CMAKE_SOURCE_DIR}/source/zig/*)
add_custom_command(
  OUTPUT ${IMPLAY_MPV_CORE_LIB}
  COMMAND ${ZIG_EXECUTABLE} build ${IMPLAY_ZIG_ARGS}
  WORKING_DIRECTORY ${CMAKE_SOURCE_DIR}
  DEPENDS ${CMAKE_SOURCE_DIR}/build.zig ${IMPLAY_ZIG_SOURCES} ${MPV_DEV_ARCHIVE}
  COMMENT "Building Zig mpv core"
  VERBATIM)
add_custom_target(implay_mpv_core DEPENDS ${IMPLAY_MPV_CORE_LIB})
if(USE_MPV_WIN_BUILD)
  add_dependencies(implay_mpv_core mpv_dev)
endif()

set(LIBROMFS_PROJECT_NAME ${PROJECT_NAME})
set(LIBROMFS_RESOURCE_LOCATION "${CMAKE_SOURCE_DIR}/resources/romfs")
set(OPENGL_LIBRARIES "glad")

if(CMAKE_CXX_COMPILER_ID MATCHES "Clang")
  add_compile_options(-Wno-deprecated-literal-operator)
endif()

# Clang support on Windows
if(WIN32 AND CMAKE_CXX_COMPILER_ID MATCHES "Clang")
  add_compile_options(/W4 -Qunused-arguments)
  add_definitions(-D_CRT_SECURE_NO_WARNINGS -DFMT_COMPILE_TIME_CHECKS=0 -DNOMINMAX)
endif()

add_subdirectory(third_party/glad)
add_subdirectory(third_party/natsort)
add_subdirectory(third_party/inipp)
set(IMPLAY_BUILD_SHARED_LIBS ${BUILD_SHARED_LIBS})
set(BUILD_SHARED_LIBS OFF)
add_subdirectory(third_party/nativefiledialog)
set(BUILD_SHARED_LIBS ${IMPLAY_BUILD_SHARED_LIBS})
add_subdirectory(third_party/libromfs)

set(SOURCE_FILES
  source/helpers/lang.cpp
  source/helpers/nfd.cpp
  source/helpers/utils.cpp
  source/config.cpp
  source/mpv.cpp
  source/video_renderer.cpp
  source/window.cpp
  source/main.cpp
)
set(INCLUDE_DIRS include ${MPV_INCLUDE_DIRS} ${OPENGL_INCLUDE_DIR})
set(LINK_LIBS Slint::Slint glad fmt::fmt natsort nlohmann_json::nlohmann_json inipp nfd ${CMAKE_THREAD_LIBS_INIT} ${IMPLAY_MPV_CORE_LIB} ${MPV_LIBRARIES} ${LIBROMFS_LIBRARY})

if(WIN32)
  configure_file(${PROJECT_SOURCE_DIR}/resources/win32/app.rc.in ${PROJECT_BINARY_DIR}/app.rc @ONLY)
  list(APPEND SOURCE_FILES ${PROJECT_BINARY_DIR}/app.rc)
endif()

add_executable(${PROJECT_NAME} WIN32 ${SOURCE_FILES})
if(WIN32)
  # ntdll: Zig's standard library calls the native API directly
  target_link_libraries(${PROJECT_NAME} PRIVATE opengl32 ntdll)
  set_target_properties(${PROJECT_NAME} PROPERTIES LINK_FLAGS "/ENTRY:mainCRTStartup")
endif()
target_include_directories(${PROJECT_NAME} PRIVATE ${INCLUDE_DIRS})
target_link_directories(${PROJECT_NAME} PRIVATE ${MPV_LIBRARY_DIRS})
target_link_libraries(${PROJECT_NAME} PRIVATE ${LINK_LIBS})
target_compile_definitions(${PROJECT_NAME} PRIVATE
  APP_VERSION="${PROJECT_VERSION}"
)
set_property(TARGET ${PROJECT_NAME} PROPERTY SLINT_EMBED_RESOURCES embed-files)
slint_target_sources(${PROJECT_NAME} ui/app-window.slint)
if(WIN32)
  # A rebuilt DLL can leave its import library unchanged, so the executable may
  # not relink. Refresh the runtime files on every build rather than only on link.
  add_custom_target(implay_runtime ALL
    COMMAND ${CMAKE_COMMAND} -E copy_if_different $<TARGET_RUNTIME_DLLS:${PROJECT_NAME}> $<TARGET_FILE_DIR:${PROJECT_NAME}>
    DEPENDS ${PROJECT_NAME}
    COMMAND_EXPAND_LISTS
    VERBATIM)
endif()
add_dependencies(${PROJECT_NAME} implay_mpv_core)
if(USE_MPV_WIN_BUILD)
  add_dependencies(${PROJECT_NAME} mpv_dev)
endif()

if(CREATE_PACKAGE)
  include(CreateCpackPackage)
  prepare_package()
  create_package()
else()
  include(GNUInstallDirs)
  install(TARGETS ${PROJECT_NAME} RUNTIME DESTINATION ${CMAKE_INSTALL_BINDIR})
  if(UNIX AND NOT APPLE)
    install(FILES ${PROJECT_SOURCE_DIR}/resources/linux/implay.desktop DESTINATION ${CMAKE_INSTALL_DATAROOTDIR}/applications)
    install(FILES ${PROJECT_SOURCE_DIR}/resources/icon.png DESTINATION ${CMAKE_INSTALL_DATAROOTDIR}/pixmaps RENAME implay.png)
  endif()
endif()
