cmake_minimum_required(VERSION 3.10)
project(ncps C)

# Gather all .c files
file(GLOB SRC_FILES "${CMAKE_CURRENT_SOURCE_DIR}/*.c")

# Create executable
add_executable(ncps ${SRC_FILES})

# Windows-specific: use WinSock and enable WINBUILD path
if (WIN32)
  target_compile_definitions(ncps PRIVATE WINBUILD _WIN32_WINNT=0x0A00)
  target_link_libraries(ncps PRIVATE ws2_32 mswsock)
endif()

# Threads (pthreads on Linux/macOS; harmless on Windows)
find_package(Threads REQUIRED)
target_link_libraries(ncps PRIVATE Threads::Threads)

# Default to Release build if not specified
if (NOT CMAKE_BUILD_TYPE)
  set(CMAKE_BUILD_TYPE Release CACHE STRING "Build type" FORCE)
endif()

# Optimize Release builds without breaking cross-compiles
if (CMAKE_BUILD_TYPE STREQUAL "Release")
  if (CMAKE_C_COMPILER_ID MATCHES "GNU|Clang")
    include(CheckCCompilerFlag)

    # If targeting ARM64/aarch64, avoid -march=native (not supported by many cross toolchains)
    if (CMAKE_SYSTEM_PROCESSOR MATCHES "^(aarch64|arm64)$")
      # Safe defaults for ARM64 cross-compile
      target_compile_options(ncps PRIVATE -O3 -pipe)
      # If you want to pin a baseline ISA, uncomment:
      # target_compile_options(ncps PRIVATE -O3 -pipe -march=armv8-a)
    else()
      # On non-ARM, prefer -march=native only if supported
      check_c_compiler_flag("-march=native" COMPILER_SUPPORTS_MARCH_NATIVE)
      if (COMPILER_SUPPORTS_MARCH_NATIVE)
        target_compile_options(ncps PRIVATE -O3 -pipe -march=native)
      else()
        target_compile_options(ncps PRIVATE -O3 -pipe)
      endif()
    endif()
  endif()
endif()

# Install target
install(TARGETS ncps RUNTIME DESTINATION bin)
