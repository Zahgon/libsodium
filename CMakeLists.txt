cmake_minimum_required(VERSION 3.20)

project(libsodium
        VERSION 1.0.20
        DESCRIPTION "A modern and easy-to-use crypto library"
        LANGUAGES C ASM)

include(GNUInstallDirs)
include(CheckCSourceCompiles)
include(CTest)

# The ABI the upstream Autotools build installs. libtool version-info 28:0:2
# maps to libsodium.so.26.2.0 with SONAME libsodium.so.26.
set(SODIUM_LIBRARY_VERSION_MAJOR 26)
set(SODIUM_LIBRARY_VERSION_MINOR 2)
set(SODIUM_LIBRARY_VERSION_PATCH 0)
set(SODIUM_SOVERSION 26)

option(BUILD_SHARED_LIBS "Build the shared libsodium library" ON)
option(SODIUM_BUILD_TESTS "Build the upstream test suite" ON)

set(CMAKE_C_STANDARD 99)
set(CMAKE_C_STANDARD_REQUIRED ON)
set(CMAKE_ASM_FLAGS "${CMAKE_ASM_FLAGS} -Wa,--noexecstack")

if(NOT CMAKE_BUILD_TYPE AND NOT CMAKE_CONFIGURATION_TYPES)
  set(CMAKE_BUILD_TYPE Release CACHE STRING "Build type" FORCE)
endif()

# ---------------------------------------------------------------------------
# Feature probes. They only compile and link nothing, so they run unchanged
# under a cross toolchain.
# ---------------------------------------------------------------------------
check_c_source_compiles("
int main(void) {
#ifdef __SIZEOF_INT128__
  unsigned __int128 x = 0;
  return (int) (x >> 64);
#else
#error no __int128
#endif
}" HAVE_TI_MODE)

if(CMAKE_SYSTEM_PROCESSOR MATCHES "^(x86_64|AMD64|amd64)$")
  set(SODIUM_X86_64 1)
elseif(CMAKE_SYSTEM_PROCESSOR MATCHES "^(aarch64|arm64|ARM64)$")
  set(SODIUM_AARCH64 1)
endif()

# ---------------------------------------------------------------------------
# Generated headers
# ---------------------------------------------------------------------------
set(SODIUM_LIBRARY_MINIMAL_DEF "")
set(VERSION "${PROJECT_VERSION}")
set(generated_include "${CMAKE_CURRENT_BINARY_DIR}/include")
configure_file(
  "${CMAKE_CURRENT_SOURCE_DIR}/src/libsodium/include/sodium/version.h.in"
  "${generated_include}/sodium/version.h"
  @ONLY)

# ---------------------------------------------------------------------------
# Compile definitions: the same feature set configure.ac decides on Linux.
# ---------------------------------------------------------------------------
add_library(sodium_config INTERFACE)
target_include_directories(sodium_config INTERFACE
  "${CMAKE_CURRENT_SOURCE_DIR}/src/libsodium/include"
  "${CMAKE_CURRENT_SOURCE_DIR}/src/libsodium/include/sodium"
  "${generated_include}"
  "${generated_include}/sodium")
target_compile_definitions(sodium_config INTERFACE
  CONFIGURED=1
  HAVE_ATOMIC_OPS=1
  HAVE_C11_MEMORY_FENCES=1
  HAVE_GCC_MEMORY_FENCES=1
  HAVE_INLINE_ASM=1
  HAVE_INTTYPES_H=1
  HAVE_STDINT_H=1
  HAVE_WEAK_SYMBOLS=1
  HAVE_PTHREAD=1
  HAVE_CLOCK_GETTIME=1
  HAVE_GETPID=1
  HAVE_MADVISE=1
  HAVE_MLOCK=1
  HAVE_MMAP=1
  HAVE_MPROTECT=1
  HAVE_NANOSLEEP=1
  HAVE_POSIX_MEMALIGN=1
  HAVE_RAISE=1
  HAVE_SYSCONF=1
  HAVE_SYS_MMAN_H=1
  HAVE_SYS_PARAM_H=1
  HAVE_SYS_RANDOM_H=1
  HAVE_CATCHABLE_ABRT=1
  HAVE_CATCHABLE_SEGV=1
  ASM_HIDE_SYMBOL=.hidden
  TLS=_Thread_local
  _GNU_SOURCE=1)
if(HAVE_TI_MODE)
  target_compile_definitions(sodium_config INTERFACE HAVE_TI_MODE=1)
endif()
if(CMAKE_C_BYTE_ORDER STREQUAL "LITTLE_ENDIAN")
  target_compile_definitions(sodium_config INTERFACE NATIVE_LITTLE_ENDIAN=1)
else()
  target_compile_definitions(sodium_config INTERFACE NATIVE_BIG_ENDIAN=1)
endif()

if(SODIUM_X86_64)
  target_compile_definitions(sodium_config INTERFACE
    HAVE_AMD64_ASM=1
    HAVE_AVX_ASM=1
    HAVE_CPUID=1
    HAVE_MMINTRIN_H=1
    HAVE_EMMINTRIN_H=1
    HAVE_PMMINTRIN_H=1
    HAVE_TMMINTRIN_H=1
    HAVE_SMMINTRIN_H=1
    HAVE_AVXINTRIN_H=1
    HAVE_AVX2INTRIN_H=1
    HAVE_AVX512FINTRIN_H=1
    HAVE_WMMINTRIN_H=1
    HAVE_RDRAND=1
    HAVE_CET_H=1)
elseif(SODIUM_AARCH64)
  target_compile_definitions(sodium_config INTERFACE HAVE_ARMCRYPTO=1)
endif()

# ---------------------------------------------------------------------------
# The library. Every C source under src/libsodium is compiled, exactly as the
# upstream build.zig does: implementations coexist and are selected at run
# time. The x86-64 assembly is added only on x86-64.
# ---------------------------------------------------------------------------
file(GLOB_RECURSE sodium_c_sources CONFIGURE_DEPENDS
  "${CMAKE_CURRENT_SOURCE_DIR}/src/libsodium/*.c")
if(SODIUM_X86_64)
  file(GLOB_RECURSE sodium_asm_sources CONFIGURE_DEPENDS
    "${CMAKE_CURRENT_SOURCE_DIR}/src/libsodium/*.S")
else()
  set(sodium_asm_sources "")
endif()

set(sodium_sources ${sodium_c_sources} ${sodium_asm_sources})

add_library(sodium_objects OBJECT ${sodium_sources})
target_link_libraries(sodium_objects PRIVATE sodium_config)
set_target_properties(sodium_objects PROPERTIES
  C_VISIBILITY_PRESET hidden
  POSITION_INDEPENDENT_CODE ON)
target_compile_options(sodium_objects PRIVATE
  -fno-strict-aliasing
  -fno-strict-overflow
  -fwrapv
  -flax-vector-conversions)

add_library(sodium SHARED $<TARGET_OBJECTS:sodium_objects>)
add_library(sodium_static STATIC $<TARGET_OBJECTS:sodium_objects>)
add_library(sodium::sodium ALIAS sodium)
target_include_directories(sodium PUBLIC
  "${CMAKE_CURRENT_SOURCE_DIR}/src/libsodium/include"
  "${generated_include}")
target_include_directories(sodium_static PUBLIC
  "${CMAKE_CURRENT_SOURCE_DIR}/src/libsodium/include"
  "${generated_include}")
set_target_properties(sodium PROPERTIES
  OUTPUT_NAME sodium
  VERSION "${SODIUM_LIBRARY_VERSION_MAJOR}.${SODIUM_LIBRARY_VERSION_MINOR}.${SODIUM_LIBRARY_VERSION_PATCH}"
  SOVERSION "${SODIUM_SOVERSION}")
set_target_properties(sodium_static PROPERTIES OUTPUT_NAME sodium)

# ---------------------------------------------------------------------------
# Installation: the same headers, library names and pkg-config file.
# ---------------------------------------------------------------------------
install(TARGETS sodium sodium_static
  LIBRARY DESTINATION "${CMAKE_INSTALL_LIBDIR}"
  ARCHIVE DESTINATION "${CMAKE_INSTALL_LIBDIR}"
  RUNTIME DESTINATION "${CMAKE_INSTALL_BINDIR}")
file(GLOB sodium_public_headers CONFIGURE_DEPENDS
  "${CMAKE_CURRENT_SOURCE_DIR}/src/libsodium/include/sodium/*.h")
install(FILES "${CMAKE_CURRENT_SOURCE_DIR}/src/libsodium/include/sodium.h"
  DESTINATION "${CMAKE_INSTALL_INCLUDEDIR}")
install(FILES ${sodium_public_headers} "${generated_include}/sodium/version.h"
  DESTINATION "${CMAKE_INSTALL_INCLUDEDIR}/sodium")

set(prefix "${CMAKE_INSTALL_PREFIX}")
set(exec_prefix "\${prefix}")
set(libdir "\${prefix}/${CMAKE_INSTALL_LIBDIR}")
set(includedir "\${prefix}/${CMAKE_INSTALL_INCLUDEDIR}")
set(PACKAGE_NAME libsodium)
set(PACKAGE_VERSION "${PROJECT_VERSION}")
if(UNIX AND NOT APPLE)
  set(PKGCONFIG_LIBS_PRIVATE "-lpthread -pthread")
else()
  set(PKGCONFIG_LIBS_PRIVATE "")
endif()
configure_file(
  "${CMAKE_CURRENT_SOURCE_DIR}/libsodium.pc.in"
  "${CMAKE_CURRENT_BINARY_DIR}/libsodium.pc"
  @ONLY)
install(FILES "${CMAKE_CURRENT_BINARY_DIR}/libsodium.pc"
  DESTINATION "${CMAKE_INSTALL_LIBDIR}/pkgconfig")

# ---------------------------------------------------------------------------
# The upstream test suite, one executable per test/default/*.c, as run.sh runs
# them: from test/default so the .exp data files are found.
# ---------------------------------------------------------------------------
if(SODIUM_BUILD_TESTS AND BUILD_TESTING)
  file(GLOB sodium_test_sources CONFIGURE_DEPENDS
    "${CMAKE_CURRENT_SOURCE_DIR}/test/default/*.c")
  foreach(test_source IN LISTS sodium_test_sources)
    get_filename_component(test_name "${test_source}" NAME_WE)
    add_executable(${test_name} "${test_source}")
    target_link_libraries(${test_name} PRIVATE sodium_static sodium_config)
    target_include_directories(${test_name} PRIVATE
      "${CMAKE_CURRENT_SOURCE_DIR}/test/default"
      "${CMAKE_CURRENT_SOURCE_DIR}/test/quirks")
    add_test(NAME ${test_name}
      COMMAND ${test_name}
      WORKING_DIRECTORY "${CMAKE_CURRENT_SOURCE_DIR}/test/default")
  endforeach()
endif()
