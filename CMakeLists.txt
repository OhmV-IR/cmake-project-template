cmake_minimum_required(VERSION 4.0)

project(MyProject LANGUAGES C CXX)

if(WIN32)
    set(WINNT_VERSION "0x0A00")
    add_compile_definitions(_WIN32_WINNT=${WINNT_VERSION} WINVER=${WINNT_VERSION})
endif()
