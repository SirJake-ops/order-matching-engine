cmake_minimum_required(VERSION 3.28)
project(TradingExchangeEngine)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

enable_testing()

option(ENABLE_COVERAGE "Build with coverage instrumentation" OFF)

if (ENABLE_COVERAGE)
    add_compile_options(--coverage)
    add_link_options(--coverage)
endif ()

find_program(GCOVR_EXECUTABLE gcovr)

find_package(Boost 1.75 CONFIG REQUIRED)

set(PROJECT_INCLUDE_DIR ${CMAKE_CURRENT_SOURCE_DIR}/include)

add_library(project_includes INTERFACE)
target_include_directories(project_includes INTERFACE ${PROJECT_INCLUDE_DIR})

add_library(pricing src/pricing/MarketPrice.cpp)
target_link_libraries(pricing PUBLIC project_includes)

add_library(events src/events/event_bus.cpp)
target_link_libraries(events PUBLIC project_includes Boost::headers)

add_library(simulation src/simulation/MarketSimulator.cpp)
target_link_libraries(simulation PUBLIC project_includes pricing events)

add_library(
        orderbook src/orderbook/OrderBookManager.cpp src/orderbook/OrderBook.cpp)
target_link_libraries(orderbook PUBLIC project_includes pricing)

add_library(transport src/transport/MarketDataStore.cpp
        src/transport/server.cpp)
target_link_libraries(transport PUBLIC project_includes pricing Boost::headers)
if (WIN32)
    # Boost.Asio needs Winsock. MSVC links it via #pragma comment; MinGW does not.
    target_link_libraries(transport PUBLIC ws2_32 mswsock)
    target_compile_definitions(transport PUBLIC _WIN32_WINNT=0x0A00)
endif ()

add_executable(market_data_service apps/market_data_service/main.cpp)
target_include_directories(market_data_service PRIVATE ${PROJECT_INCLUDE_DIR})
target_link_libraries(market_data_service PRIVATE project_includes simulation orderbook
        transport events)

add_subdirectory(test)

if (GCOVR_EXECUTABLE)
    add_custom_target(
            coverage
            COMMAND ${CMAKE_CTEST_COMMAND} --output-on-failure
            COMMAND
            ${GCOVR_EXECUTABLE} --root ${CMAKE_SOURCE_DIR} --object-directory
            ${CMAKE_BINARY_DIR} --filter ${CMAKE_SOURCE_DIR}/src --exclude
            ${CMAKE_SOURCE_DIR}/test/.* --exclude ${CMAKE_BINARY_DIR}/.* --exclude
            ${CMAKE_SOURCE_DIR}/CMakeFiles/.* --exclude ${CMAKE_SOURCE_DIR}/_deps/.*
            --exclude-directories ${CMAKE_SOURCE_DIR}/CMakeFiles --exclude-directories
            ${CMAKE_SOURCE_DIR}/_deps --html --html-details --output
            ${CMAKE_BINARY_DIR}/coverage.html ${CMAKE_BINARY_DIR}
            WORKING_DIRECTORY ${CMAKE_BINARY_DIR}
            COMMENT "Running tests and generating filtered coverage report"
            VERBATIM)
else ()
    add_custom_target(
            coverage
            COMMAND
            ${CMAKE_COMMAND} -E echo
            "gcovr was not found. Install gcovr to generate filtered coverage reports."
            COMMAND ${CMAKE_COMMAND} -E false
            VERBATIM)
endif ()
