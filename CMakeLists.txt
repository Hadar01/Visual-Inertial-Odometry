cmake_minimum_required(VERSION 3.16)
project(vio_system VERSION 1.0.0 LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

# ─── ARM NEON optimization flags ─────────────────────────────────────────────
if(CMAKE_SYSTEM_PROCESSOR MATCHES "aarch64|arm")
    add_compile_options(-march=armv8-a+simd -O2)
else()
    add_compile_options(-O2)
endif()

# ─── Required dependencies ───────────────────────────────────────────────────
find_package(Eigen3 3.3 REQUIRED NO_MODULE)
find_package(OpenCV 4.5 REQUIRED COMPONENTS core imgproc features2d video calib3d imgcodecs highgui)
find_package(Sophus REQUIRED)
find_package(GTSAM REQUIRED)
find_package(spdlog REQUIRED)

# MAVLink headers (header-only, specify path)
set(MAVLINK_INCLUDE_DIR "${CMAKE_SOURCE_DIR}/third_party/mavlink" CACHE PATH "MAVLink v2 headers")

# moodycamel ReaderWriterQueue (header-only)
set(READERWRITERQUEUE_INCLUDE_DIR "${CMAKE_SOURCE_DIR}/third_party/readerwriterqueue"
    CACHE PATH "moodycamel ReaderWriterQueue headers")

# ─── Optional: RKNN Runtime ─────────────────────────────────────────────────
option(VIO_ENABLE_RKNN "Enable RKNN NPU backend" OFF)
if(VIO_ENABLE_RKNN)
    find_library(RKNN_RUNTIME_LIB rknn_api HINTS /usr/lib /usr/local/lib)
    find_path(RKNN_INCLUDE_DIR rknn_api.h HINTS /usr/include /usr/local/include)
    if(RKNN_RUNTIME_LIB AND RKNN_INCLUDE_DIR)
        message(STATUS "RKNN Runtime found: ${RKNN_RUNTIME_LIB}")
    else()
        message(WARNING "RKNN Runtime not found — disabling RKNN backend")
        set(VIO_ENABLE_RKNN OFF)
    endif()
endif()

# ─── Optional: TensorFlow Lite ───────────────────────────────────────────────
option(VIO_ENABLE_TFLITE "Enable TFLite CPU fallback backend" OFF)
if(VIO_ENABLE_TFLITE)
    find_library(TFLITE_LIB tensorflowlite_c HINTS /usr/lib /usr/local/lib)
    find_path(TFLITE_INCLUDE_DIR tensorflow/lite/c/c_api.h HINTS /usr/include /usr/local/include)
    if(TFLITE_LIB AND TFLITE_INCLUDE_DIR)
        message(STATUS "TFLite found: ${TFLITE_LIB}")
    else()
        message(WARNING "TFLite not found — disabling TFLite backend")
        set(VIO_ENABLE_TFLITE OFF)
    endif()
endif()

# ─── Optional: ROS 2 ────────────────────────────────────────────────────────
option(VIO_ENABLE_ROS "Enable ROS 2 odometry publishing" OFF)
if(VIO_ENABLE_ROS)
    find_package(rclcpp QUIET)
    find_package(nav_msgs QUIET)
    if(rclcpp_FOUND AND nav_msgs_FOUND)
        message(STATUS "ROS 2 support enabled")
    else()
        message(WARNING "ROS 2 not found — disabling ROS support")
        set(VIO_ENABLE_ROS OFF)
    endif()
endif()

# ─── Header-only library target ─────────────────────────────────────────────
add_library(vio_core INTERFACE)

target_include_directories(vio_core INTERFACE
    ${CMAKE_SOURCE_DIR}/include
    ${MAVLINK_INCLUDE_DIR}
    ${READERWRITERQUEUE_INCLUDE_DIR}
)

target_link_libraries(vio_core INTERFACE
    Eigen3::Eigen
    ${OpenCV_LIBS}
    Sophus::Sophus
    gtsam
    spdlog::spdlog
    pthread
)

if(VIO_ENABLE_RKNN)
    target_compile_definitions(vio_core INTERFACE VIO_HAS_RKNN)
    target_include_directories(vio_core INTERFACE ${RKNN_INCLUDE_DIR})
    target_link_libraries(vio_core INTERFACE ${RKNN_RUNTIME_LIB})
endif()

if(VIO_ENABLE_TFLITE)
    target_compile_definitions(vio_core INTERFACE VIO_HAS_TFLITE)
    target_include_directories(vio_core INTERFACE ${TFLITE_INCLUDE_DIR})
    target_link_libraries(vio_core INTERFACE ${TFLITE_LIB})
endif()

if(VIO_ENABLE_ROS)
    target_compile_definitions(vio_core INTERFACE VIO_HAS_ROS)
    target_link_libraries(vio_core INTERFACE rclcpp::rclcpp ${nav_msgs_TARGETS})
endif()

# ─── Main executable ────────────────────────────────────────────────────────
add_executable(vio_node src/main.cpp)
target_link_libraries(vio_node PRIVATE vio_core)

# ─── EuRoC dataset player (PC testing, no hardware required) ────────────────
add_executable(vio_euroc_player src/euroc_player.cpp)
target_link_libraries(vio_euroc_player PRIVATE vio_core)

# ─── Unit tests (no hardware, no dataset required) ──────────────────────────
enable_testing()

add_executable(vio_tests src/tests.cpp)
target_link_libraries(vio_tests PRIVATE vio_core)

add_test(NAME vio_unit_tests COMMAND vio_tests)

# ─── Synthetic EuRoC dataset generator (offline testing) ────────────────────
add_executable(gen_synthetic_euroc tools/gen_synthetic_euroc.cpp)
target_include_directories(gen_synthetic_euroc PRIVATE ${CMAKE_SOURCE_DIR}/include)
target_link_libraries(gen_synthetic_euroc PRIVATE ${OpenCV_LIBS})
