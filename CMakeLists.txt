cmake_minimum_required(VERSION 3.22)

project(
	PayloadInterpreter
	VERSION 1.0.0
	LANGUAGES CXX
)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

if("${PROJECT_SOURCE_DIR}" STREQUAL "${PROJECT_BINARY_DIR}")
	message(FATAL_ERROR "in-source builds are not allowed")
endif()

macro(set_from_environment VARIABLE)
	if(NOT DEFINED ${VARIABLE} AND DEFINED ENV{${VARIABLE}})
		set(${VARIABLE} $ENV{${VARIABLE}})
	endif()
endmacro()

set(PIE_COMMONLIB_ROOT "" CACHE PATH "CommonLibSSE-NG source checkout (optional, for Skyrim 1.7.x)")

set_from_environment(CompiledPluginsPath)
if(NOT DEFINED CompiledPluginsPath AND NOT PIE_COMMONLIB_ROOT)
	message(FATAL_ERROR "CompiledPluginsPath is not set")
endif()

option(COPY_OUTPUT "Copy the output of build operations to the game directory" ON)
if(PIE_COMMONLIB_ROOT)
	set(COPY_OUTPUT OFF CACHE BOOL "" FORCE)
endif()
option(ENABLE_SKYRIM_SE "Enable support for Skyrim SE in the dynamic runtime feature." ON)
option(ENABLE_SKYRIM_AE "Enable support for Skyrim AE in the dynamic runtime feature." ON)
option(ENABLE_SKYRIM_VR "Enable support for Skyrim VR in the dynamic runtime feature." OFF)
set(BUILD_TESTS OFF)

list(APPEND CMAKE_MODULE_PATH "${PROJECT_SOURCE_DIR}/cmake")

add_subdirectory(src)
if(NOT PIE_COMMONLIB_ROOT)
	include(cmake/packaging.cmake)
endif()
