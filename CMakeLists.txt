cmake_minimum_required(VERSION 3.10)
project(onnxruntime_vendor)

if(CMAKE_COMPILER_IS_GNUCXX OR CMAKE_CXX_COMPILER_ID MATCHES "Clang")
  add_compile_options(-Wall -Wextra -Wpedantic)
endif()

find_package(ament_cmake REQUIRED)

# Prefer a system-provided ONNX Runtime over the vendored binary.
find_package(onnxruntime QUIET)
if(onnxruntime_FOUND)
  ament_export_dependencies(onnxruntime)
  ament_package()
  return()
endif()

# Handle the case in which ONNX Runtime should not be vendored, for example in
# conda-forge/robostack where a recent enough onnxruntime package is available
# in the distribution and there is no need to vendor it.
# We use the AMENT_VENDOR_POLICY option proposed in
# https://github.com/ament/ament_cmake/pull/592 and that will be introduced at
# some point in ament_vendor for this purpose.
if(DEFINED AMENT_VENDOR_POLICY AND (AMENT_VENDOR_POLICY STREQUAL "NEVER_VENDOR" OR AMENT_VENDOR_POLICY STREQUAL "NEVER_VENDOR_IGNORE_SATISFIED_CHECK"))
  ament_export_dependencies(onnxruntime)
  ament_package()
  return()
endif()

include(FetchContent)

# 1.24.4 matches the version pinned by pixi (conda-forge). Newer builds require GLIBCXX_3.4.34 (GCC 15 libstdc++).
set(ORT_VERSION "1.24.4")
# aarch64 (Jetson) CUDA: no official GPU tarball exists and the PyPI onnxruntime-gpu wheel is built
# for server-class ARM (sbsa) without kernels for Jetson Orin (sm_87), so the libraries and headers
# are taken from the conda-forge CUDA 13 package instead.

# Detect system and architecture for appropriate asset selection (ROS 2 distro platforms)
if(CMAKE_SYSTEM_NAME STREQUAL "Linux")
  if(CMAKE_SYSTEM_PROCESSOR MATCHES "aarch64|ARM64")
    set(ORT_USE_AARCH64_CONDA TRUE)
    set(ORT_ASSET_URL "https://conda.anaconda.org/conda-forge/linux-aarch64/onnxruntime-cpp-${ORT_VERSION}-hc1962f5_200_cuda130.conda")
    set(ORT_ASSET_SHA256 "74b9ed50c493f3890ff05970f5f14ef92aa497a42d3b2a808112a4b31117c25a")
  elseif(CMAKE_SYSTEM_PROCESSOR MATCHES "x86_64|AMD64")
    set(ORT_ASSET_URL "https://github.com/microsoft/onnxruntime/releases/download/v${ORT_VERSION}/onnxruntime-linux-x64-gpu_cuda13-${ORT_VERSION}.tgz")
    set(ORT_ASSET_SHA256 "fdc6eb18317b4eaeda8b3b86595e5da7e853f72bac67ccac9b04ffc20c9f7fe0")
  else()
    message(FATAL_ERROR "Unsupported Linux architecture: ${CMAKE_SYSTEM_PROCESSOR}")
  endif()
elseif(CMAKE_SYSTEM_NAME STREQUAL "Darwin")
  message(FATAL_ERROR "onnxruntime_vendor: macOS (Darwin) is not supported.")
elseif(CMAKE_SYSTEM_NAME STREQUAL "Windows")
  message(FATAL_ERROR "onnxruntime_vendor: Windows is not supported.")
else()
  message(FATAL_ERROR "Unsupported operating system: ${CMAKE_SYSTEM_NAME}")
endif()

if(CMAKE_VERSION VERSION_GREATER_EQUAL "3.24")
  set(_onnxruntime_timestamp DOWNLOAD_EXTRACT_TIMESTAMP TRUE)
endif()

message(STATUS "Downloading ONNX Runtime prebuilt binary: ${ORT_ASSET_URL}")

FetchContent_Declare(
  onnxruntime_binary
  URL "${ORT_ASSET_URL}"
  URL_HASH SHA256=${ORT_ASSET_SHA256}
  ${_onnxruntime_timestamp}
)
FetchContent_MakeAvailable(onnxruntime_binary)

# Copy to a stable, version-named directory so cmake_install.cmake does not
# reference FetchContent _deps/ path (e.g. for Debian packaging).
set(ONNXRUNTIME_ROOT_DIR "${CMAKE_BINARY_DIR}/onnxruntime_prebuilt_${ORT_VERSION}")
if(NOT EXISTS "${ONNXRUNTIME_ROOT_DIR}")
  if(ORT_USE_AARCH64_CONDA)
    # A .conda file is a zip holding a zstd-compressed tarball with the actual package
    file(GLOB _ort_conda_pkg "${onnxruntime_binary_SOURCE_DIR}/pkg-*.tar.zst")
    set(_ort_conda_dir "${CMAKE_BINARY_DIR}/onnxruntime_conda")
    file(ARCHIVE_EXTRACT INPUT "${_ort_conda_pkg}" DESTINATION "${_ort_conda_dir}")
    file(COPY "${_ort_conda_dir}/include" DESTINATION "${ONNXRUNTIME_ROOT_DIR}")
    file(COPY
      "${_ort_conda_dir}/lib/libonnxruntime.so.${ORT_VERSION}"
      "${_ort_conda_dir}/lib/libonnxruntime_providers_cuda.so"
      "${_ort_conda_dir}/lib/libonnxruntime_providers_shared.so"
      DESTINATION "${ONNXRUNTIME_ROOT_DIR}/lib")
    # Consumers link against libonnxruntime.so and the loader needs the SONAME libonnxruntime.so.1.
    file(CREATE_LINK "libonnxruntime.so.${ORT_VERSION}"
      "${ONNXRUNTIME_ROOT_DIR}/lib/libonnxruntime.so.1" SYMBOLIC)
    file(CREATE_LINK "libonnxruntime.so.${ORT_VERSION}"
      "${ONNXRUNTIME_ROOT_DIR}/lib/libonnxruntime.so" SYMBOLIC)
    file(REMOVE_RECURSE "${_ort_conda_dir}")
  else()
    file(COPY "${onnxruntime_binary_SOURCE_DIR}/" DESTINATION "${ONNXRUNTIME_ROOT_DIR}")
  endif()
endif()

install(DIRECTORY "${ONNXRUNTIME_ROOT_DIR}/include/"
  DESTINATION opt/${PROJECT_NAME}/include
)

install(DIRECTORY "${ONNXRUNTIME_ROOT_DIR}/lib/"
  DESTINATION opt/${PROJECT_NAME}/lib
  USE_SOURCE_PERMISSIONS
  FILES_MATCHING
  PATTERN "*"
)

ament_export_include_directories(opt/${PROJECT_NAME}/include)

# Install environment hook to set LD_LIBRARY_PATH so that libonnxruntime.so and
# the dlopen'd libonnxruntime_providers_shared.so are found at runtime.
ament_environment_hooks("${CMAKE_CURRENT_SOURCE_DIR}/env-hooks/${PROJECT_NAME}.dsv")

ament_package(
  CONFIG_EXTRAS_POST "onnxruntime_vendor-extras.cmake"
)
