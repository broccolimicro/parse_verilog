# This module is included by the Bok root build.
set(sources
    parse_verilog/assignment_statement.cpp
    parse_verilog/block_statement.cpp
    parse_verilog/continuous.cpp
    parse_verilog/declaration.cpp
    parse_verilog/expression.cpp
    parse_verilog/factory.cpp
    parse_verilog/if_statement.cpp
    parse_verilog/loop_statement.cpp
    parse_verilog/module.cpp
    parse_verilog/module_instance.cpp
    parse_verilog/number.cpp
    parse_verilog/trigger.cpp
)
add_library(bok_parse_verilog STATIC ${sources})
target_include_directories(bok_parse_verilog PUBLIC "${CMAKE_CURRENT_SOURCE_DIR}")
target_link_libraries(bok_parse_verilog PUBLIC bok_parse_expression bok_parse bok_common)

if(BUILD_TESTING)
    set(test_sources
        tests/test_parser.cpp
    )
    if(test_sources)
        add_executable(bok_parse_verilog_test ${test_sources})
        target_include_directories(bok_parse_verilog_test PRIVATE "${CMAKE_CURRENT_SOURCE_DIR}/tests")
        target_link_libraries(bok_parse_verilog_test PRIVATE bok_parse_verilog bok_parse_expression bok_parse bok_common GTest::gtest_main)
        add_test(NAME parse_verilog COMMAND bok_parse_verilog_test)
    endif()
endif()
