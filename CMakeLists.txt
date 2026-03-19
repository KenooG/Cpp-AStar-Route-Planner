cmake_minimum_required(VERSION 3.11.3)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

project(OSM_A_star_search)

# 1. Ścieżki nagłówków
include_directories(
    /usr/local/include/io2d
    /usr/include/cairo
    /usr/include/pixman-1
    /usr/include/freetype2
    /usr/include/libpng16
)

# 2. Ścieżki bibliotek binarnych
link_directories(/usr/local/lib)

# 3. Thirdparty
set(IO2D_WITHOUT_SAMPLES 1)
set(IO2D_WITHOUT_TESTS 1)
add_subdirectory(thirdparty/pugixml)
add_subdirectory(thirdparty/googletest)

# 4. Pliki źródłowe
file(GLOB project_SRCS src/*.cpp src/*.h)

# 5. Główny program - poprawione nazwy bibliotek io2d
add_executable(OSM_A_star_search ${project_SRCS})

target_link_libraries(OSM_A_star_search
    PRIVATE 
    io2d_cairo_xlib    # Konkretne nazwy plików .a
    io2d_cairo
    io2d_core
    pugixml
    cairo
    GraphicsMagick
)

if( ${CMAKE_SYSTEM_NAME} MATCHES "Linux" )
    target_link_libraries(OSM_A_star_search PRIVATE pthread X11)
endif()

# 6. Testy - tutaj też poprawiamy linkowanie
add_library(route_planner OBJECT src/route_planner.cpp src/model.cpp src/route_model.cpp)
target_include_directories(route_planner PRIVATE thirdparty/pugixml/src)

add_executable(test test/utest_rp_a_star_search.cpp) 
target_link_libraries(test 
    PRIVATE 
    gtest_main 
    route_planner 
    pugixml
    cairo
    io2d_cairo_xlib
    io2d_cairo
    io2d_core
)

add_test(NAME test COMMAND test)