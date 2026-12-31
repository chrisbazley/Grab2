cmake_minimum_required(VERSION 3.14)
project(Grab2 C)

option(USE_OPTIONAL "Enable the _Optional qualifier" OFF)
option(USE_FORTIFY "Enable Fortify memory-allocation checking" OFF)
option(ENABLE_CLANG_TIDY "Run clang-tidy during compilation" OFF)
option(WARNINGS_AS_ERRORS "Treat compiler warnings as errors" OFF)

include(FetchContent)

FetchContent_Declare(CBOS GIT_REPOSITORY https://github.com/chrisbazley/CBOSLib.git GIT_TAG bdd7ac0edbdfb3dde7d3e7ae543a71f6b8081abb)
FetchContent_Declare(CB GIT_REPOSITORY https://github.com/chrisbazley/CBLibrary.git GIT_TAG 99f6b8cb7e01814e14180c342c1ba47754464557)
FetchContent_Declare(OptionalAcornC GIT_REPOSITORY https://github.com/chrisbazley/OptionalAcornC.git GIT_TAG e74d4fcd3af38bdeda762efe6ee79a824c3add61)

FetchContent_MakeAvailable(CBOS CB OptionalAcornC)
if(USE_OPTIONAL)
    FetchContent_Declare(CBUtil GIT_REPOSITORY https://github.com/chrisbazley/CBUtilLib.git GIT_TAG main)
    FetchContent_MakeAvailable(CBUtil)

    include(CheckCSourceCompiles)
    check_c_source_compiles("_Optional int *p; int main(void) { return p != 0; }"
        HAVE_C_OPTIONAL_QUALIFIER)
    if(NOT HAVE_C_OPTIONAL_QUALIFIER)
        message(FATAL_ERROR "USE_OPTIONAL requires compiler support for _Optional")
    endif()

    add_compile_definitions(USE_OPTIONAL)

    if(CMAKE_GENERATOR STREQUAL "Xcode")
        set(CMAKE_XCODE_ATTRIBUTE_RUN_CLANG_STATIC_ANALYZER "YES")
        set(CMAKE_XCODE_ATTRIBUTE_CLANG_ANALYZER_OTHER_FLAGS
            "-analyzer-checker optionality,core -analyzer-max-loop 32")
    endif()
endif()

if(USE_FORTIFY)
    FetchContent_Declare(Fortify
        GIT_REPOSITORY https://github.com/chrisbazley/Fortify.git
        GIT_TAG main
    )

    FetchContent_MakeAvailable(Fortify)
    link_libraries(Fortify)
endif()

set(CMAKE_C_STANDARD 99)
set(CMAKE_XCODE_ATTRIBUTE_RUN_CLANG_STATIC_ANALYZER "YES")

if(MSVC)
    # MSVC equivalent of -Wall -Wextra is /W4
    add_compile_options(/W4 /wd4200 /wd4996 /wd4130 /wd4100 /wd4702)
else()
    # For GCC and Clang
    add_compile_options(-Wall -Wextra -Wsign-compare -Wno-unused-parameter -pedantic)
endif()

if(WARNINGS_AS_ERRORS AND CMAKE_SOURCE_DIR STREQUAL PROJECT_SOURCE_DIR)
    if(MSVC)
        add_compile_options(/WX)
    else()
        add_compile_options(-Werror)
        if(USE_OPTIONAL)
            add_compile_options(-Werror=null-to-nonoptional)
        endif()
    endif()
endif()

if(ENABLE_CLANG_TIDY AND CMAKE_SOURCE_DIR STREQUAL PROJECT_SOURCE_DIR)
    if(NOT CMAKE_C_COMPILER_ID MATCHES "Clang|AppleClang")
        message(FATAL_ERROR "ENABLE_CLANG_TIDY requires Clang")
    endif()

    find_program(CLANG_TIDY_EXE
        NAMES clang-tidy
        HINTS "/opt/homebrew/opt/llvm/bin"
    )

    if(NOT CLANG_TIDY_EXE)
        message(FATAL_ERROR
            "ENABLE_CLANG_TIDY is ON, but clang-tidy was not found")
    endif()

    # 1. Base Clang-Tidy call configuration
    set(CLANG_TIDY_ARGS "${CLANG_TIDY_EXE};-checks=-*,clang-analyzer-*,-clang-analyzer-security.insecureAPI.*;--warnings-as-errors=clang-analyzer-*")

    # 2. On Apple machines, append the current platform SDK directory path
    if(APPLE)
        execute_process(COMMAND xcrun --show-sdk-path OUTPUT_VARIABLE MAC_SDK_PATH OUTPUT_STRIP_TRAILING_WHITESPACE)
        list(APPEND CLANG_TIDY_ARGS "--extra-arg=-isysroot" "--extra-arg=${MAC_SDK_PATH}")
    endif()

    # 3. Apply the modified list to CMake
    set(CMAKE_C_CLANG_TIDY "${CLANG_TIDY_ARGS}")
    message(STATUS "Clang-Tidy Static Analyzer enabled automatically.")
endif()

string(TOUPPER "${CMAKE_SYSTEM_NAME}" SYSTEM_NAME_UPPER)

if(SYSTEM_NAME_UPPER STREQUAL "RISCOS")
  # RISC OS: The only platform where it links and runs
  add_executable(Grab2App Grab2.c)
else()
  # Other platforms: Compile only (no linking) to catch errors
  add_library(Grab2App OBJECT Grab2.c)
endif()

target_link_libraries(Grab2App PRIVATE
    CB
    CBOS
    OptionalAcornC
)

target_compile_definitions(Grab2App PRIVATE
    $<$<CONFIG:Debug>:DEBUG_OUTPUT>
)
