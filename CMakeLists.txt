cmake_minimum_required(VERSION 3.22)

#
# This file is generated only once,
# and is not re-generated if converter is called multiple times.
#
# User is free to modify the file as much as necessary
#

# Setup compiler settings
set(CMAKE_C_STANDARD 11)
set(CMAKE_C_STANDARD_REQUIRED ON)
set(CMAKE_C_EXTENSIONS ON)
# The engine is ISO C++20; compiler extensions are switched off.
set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

# Define the build type. The optimization flags of the build types are set in
# the toolchain file (cmake/gcc-arm-none-eabi.cmake): -O2 in Release.
if(NOT CMAKE_BUILD_TYPE)
    set(CMAKE_BUILD_TYPE "Release")
endif()

# Set the project name
set(CMAKE_PROJECT_NAME stm32f411-synth)

# Enable compile command to ease indexing with e.g. clangd
set(CMAKE_EXPORT_COMPILE_COMMANDS TRUE)

# Core project settings
project(${CMAKE_PROJECT_NAME})
message("Build type: " ${CMAKE_BUILD_TYPE})

# Enable CMake support for ASM, C and C++ languages
enable_language(C CXX ASM)

# Create an executable object type
add_executable(${CMAKE_PROJECT_NAME})

# Add STM32CubeMX generated sources
add_subdirectory(cmake/stm32cubemx)

# Link directories setup
target_link_directories(${CMAKE_PROJECT_NAME} PRIVATE
    # Add user defined library search paths
)

# The engine. By default the submodule; another checkout of it can be given
# with -DSYNTH_DIR=<path>.
set(SYNTH_DIR ${CMAKE_CURRENT_SOURCE_DIR}/synth CACHE PATH "Directory of the synth engine")

# TinyUSB, the src directory. By default the copy that comes with the Pico SDK
# 2.3.1; another one can be given with -DTINYUSB_DIR=<path>.
set(TINYUSB_DIR $ENV{HOME}/.pico-sdk/sdk/2.3.1/lib/tinyusb/src CACHE PATH "src directory of TinyUSB")

# Add sources to executable
target_sources(${CMAKE_PROJECT_NAME} PRIVATE
    Core/Src/main.cpp
    Core/Src/usb_descriptors.c
    # Synthesis engine (shared)
    ${SYNTH_DIR}/adsr.cpp
    ${SYNTH_DIR}/oscillator.cpp
    ${SYNTH_DIR}/voice.cpp
    # TinyUSB core
    ${TINYUSB_DIR}/tusb.c
    ${TINYUSB_DIR}/common/tusb_fifo.c
    ${TINYUSB_DIR}/device/usbd.c
    # MIDI class
    ${TINYUSB_DIR}/class/midi/midi_device.c
    # DWC2 backend for STM32F4 OTG FS
    ${TINYUSB_DIR}/portable/synopsys/dwc2/dcd_dwc2.c
    ${TINYUSB_DIR}/portable/synopsys/dwc2/dwc2_common.c
)

# Older versions of TinyUSB (e.g., the one of the Pico SDK 2.2.0) have the
# control transfers in a file of their own; in newer ones they are in usbd.c.
if(EXISTS ${TINYUSB_DIR}/device/usbd_control.c)
    target_sources(${CMAKE_PROJECT_NAME} PRIVATE ${TINYUSB_DIR}/device/usbd_control.c)
endif()

# Add include paths
target_include_directories(${CMAKE_PROJECT_NAME} PRIVATE
    Core/Inc
    ${SYNTH_DIR}
    ${TINYUSB_DIR}
    ${TINYUSB_DIR}/portable/synopsys/dwc2
)

# Add project symbols (macros)
target_compile_definitions(${CMAKE_PROJECT_NAME} PRIVATE
    CFG_TUSB_MCU=OPT_MCU_STM32F4
    SYNTH_N_VOICES=6
)

# Remove wrong libob.a library dependency when using cpp files
list(REMOVE_ITEM CMAKE_C_IMPLICIT_LINK_LIBRARIES ob)

# Add linked libraries
target_link_libraries(${CMAKE_PROJECT_NAME}
    stm32cubemx

    # Add user defined libraries
)
