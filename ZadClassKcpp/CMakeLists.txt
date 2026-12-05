# =============================================================================
#  CMakeLists.txt - konfiguracja budowania projektu ZadClassKcpp
#  Autor: Wiktor Markiewicz
#
#  Uzycie (Windows + MinGW):
#     cmake -S . -B build -G "MinGW Makefiles"
#     cmake --build build
#     build\ProgramZadan.exe
#
#  Uzycie (Linux / WSL):
#     cmake -S . -B build
#     cmake --build build
#     ./build/ProgramZadan
# =============================================================================

# 1. Minimalna wersja CMake potrzebna do przetworzenia tego pliku
cmake_minimum_required(VERSION 3.16)

# 2. Nazwa projektu, wersja i jezyk programowania (CXX = C++)
project(ZadClassKcpp
    VERSION 1.0
    DESCRIPTION "Zadania z kursu C++ - program z menu"
    LANGUAGES CXX
)

# 3. Standard jezyka C++ (odpowiednik -std=c++17 z Makefile)
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

# 4. Domyslny tryb budowania: Debug (mozna zmienic: -DCMAKE_BUILD_TYPE=Release)
if(NOT CMAKE_BUILD_TYPE)
    set(CMAKE_BUILD_TYPE Debug CACHE STRING "Typ budowania" FORCE)
endif()
message(STATUS "Typ budowania: ${CMAKE_BUILD_TYPE}")

# 5. Lista plikow zrodlowych programu
#    (kazdy nowy plik .cc trzeba dopisac tutaj)
set(ZRODLA
    main.cc
    src/Zad2_1.cc
    src/Zad2_2.cc
    src/Zad3_1.cc
    src/Zad3_5.cc
    src/Zad4_2.cc
    src/Zad4_7.cc
    src/Zad4_9.cc
    src/Zad4_12.cc
    src/Zad5_3.cc
    src/Zad5_6.cc
)

# 6. Cel budowania: plik wykonywalny ProgramZadan zbudowany z powyzszych zrodel
add_executable(ProgramZadan ${ZRODLA})

# 7. Katalog z plikami naglowkowymi (odpowiednik -I./include z Makefile)
target_include_directories(ProgramZadan PRIVATE ${CMAKE_CURRENT_SOURCE_DIR}/include)

# 8. Ostrzezenia kompilatora (odpowiednik -Wall -Wextra z Makefile)
if(MSVC)
    target_compile_options(ProgramZadan PRIVATE /W4)
else()
    target_compile_options(ProgramZadan PRIVATE -Wall -Wextra)
endif()