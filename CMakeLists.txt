cmake_minimum_required(VERSION 3.5)

project(easy-stun VERSION 0.1.8 LANGUAGES C)

option(EASY_STUN_BUILD_EXECUTABLE "Build the easy-stun command-line tool" ON)

set(EASY_STUN_CORE_SOURCES
    src/es_msg.c
    src/es_node.c
    src/es_node_local.c
    src/es_node_local_cr.c
    src/es_node_local_loop.c
    src/es_node_remote.c
    src/es_params.c)

set(EASY_STUN_PUBLIC_HEADERS
    src/es_bool.h
    src/es_msg.h
    src/es_node.h
    src/es_params.h
    src/es_status.h
    src/stun.h)

set(OPENSSL_USE_STATIC_LIBS TRUE)
find_package(OpenSSL REQUIRED)

# Core library — links into other projects via target_link_libraries(... easy-stun::core).
# STATIC by default; pass -DBUILD_SHARED_LIBS=ON to get a shared object.
add_library(easy-stun-core ${EASY_STUN_CORE_SOURCES})
add_library(easy-stun::core ALIAS easy-stun-core)

target_include_directories(easy-stun-core
    PUBLIC
        $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/src>
        $<INSTALL_INTERFACE:include/easy-stun>)

target_compile_definitions(easy-stun-core PRIVATE -DDBG_LEVEL=4)

# OpenSSL is used inside es_msg.c (HMAC); expose it as PUBLIC so consumers
# linking the static lib pick up the dependency automatically.
target_link_libraries(easy-stun-core PUBLIC OpenSSL::Crypto OpenSSL::SSL)

set_target_properties(easy-stun-core PROPERTIES
    POSITION_INDEPENDENT_CODE ON
    OUTPUT_NAME easy-stun-core
    PUBLIC_HEADER "${EASY_STUN_PUBLIC_HEADERS}")

if(EASY_STUN_BUILD_EXECUTABLE)
    add_executable(easy-stun src/main.c)
    target_compile_definitions(easy-stun PRIVATE -DDBG_LEVEL=4)
    target_link_libraries(easy-stun PRIVATE easy-stun::core)
    install(TARGETS easy-stun
            RUNTIME DESTINATION bin
            COMPONENT applications)
endif()

include(GNUInstallDirs)
install(TARGETS easy-stun-core
        EXPORT easy-stun-targets
        ARCHIVE DESTINATION ${CMAKE_INSTALL_LIBDIR}
        LIBRARY DESTINATION ${CMAKE_INSTALL_LIBDIR}
        PUBLIC_HEADER DESTINATION ${CMAKE_INSTALL_INCLUDEDIR}/easy-stun)

install(EXPORT easy-stun-targets
        FILE easy-stun-targets.cmake
        NAMESPACE easy-stun::
        DESTINATION ${CMAKE_INSTALL_LIBDIR}/cmake/easy-stun)
